# 五问 full 级审计 — ai-agent-studio（2026-12-04）

规模：`find app eval tests -name '*.py' | xargs wc -l | tail -1` → **1103 total**。
环境卡点（先声明，后文反复用到）：本机 `python3 -c "import chromadb"` 直接抛
`google.protobuf.runtime_version.VersionError: … gencode 6.33.5 runtime 5.29.6`，
因此**任何端到端 RAG/Agent 路径都无法在本机跑**；`bench_rag_wiring.py`、`app.main`、`app.api.routes` 均不可运行。
可跑的部分：`eval/run_cases.py`（含 `--selftest`）、pytest（2 红 1 跳）、纯字符串/数值函数（分块器、哈希编码器）。

现状基线（原样输出）：

```
$ python3 -m pytest -q
FAILED tests/test_agents.py::test_rag - google.protobuf.runtime_version.Versi...
FAILED tests/test_agents.py::test_hash_embedding_is_deterministic_and_normalised
2 failed, 1 skipped, 1 warning in 1.21s

$ python3 eval/run_cases.py
12/20 cases passed
失败归因（按 axis）：
  agents.routing: 2 条 —— ORC-01, ORC-02
  rag.chunking: 3 条 —— CHK-01, CHK-02, CHK-03
  rag.embedding: 3 条 —— EMB-01, EMB-02, EMB-03

$ python3 eval/run_cases.py --selftest      # 期望它变红
[FAIL] CFG-01 config: 2048
11/20 cases passed
SELFTEST: 期望变红；若上面仍全绿则这套题无效
rc=0        # 设计如此：run_cases.py:152 `return 0 if passed < len(rows) else 3`
```

---

## 1. 性能 ×100 —— 不采纳（实测 5.6 倍；100 倍在纯 Python 下物理不可达）

**可测部分基线**（`/tmp/fq/bench_studio_front.py`，知识库 5 文档 → 11 chunks）：

```
files=5 chunks=11 chunk=0.85ms embed=5.43ms total=6.28ms
100 chunks x 500 chars: 66.9 ms -> 1493.9 chunks/s
```

**瓶颈定位（path:line）**：`app/rag/vector_store.py:29-32` ——
`for i in range(len(padded) - 2): gram = padded[i:i+3]; int(hashlib.md5(gram.encode()).hexdigest(), 16) % DEFAULT_DIM`
每个字符位置一次切片 + 一次 md5（实测 1.3 µs/次），500 字符 chunk = 500 次解释器级迭代。
`app/rag/loader.py:39-62` 的分块器**已测量为线性**（n=200→3200 段落：0.1/0.2/0.4/0.7/2.1 ms），不是瓶颈，无需优化。

**候选实测**（同一 100×500 字符负载，`/tmp/fq/bench_studio_opt.py`、`/tmp/fq/bench_studio_np.py`）：

| 方案 | 实测 | 行为是否变 |
|---|---|---|
| 三元组→槽位 dict 缓存（每次仍必跑 md5 一次） | 90.6ms → 16.1ms = **5.6×** | 向量逐位相同（`cache identical vectors: True`） |
| 换 `zlib.crc32` | 22.0ms = **4.1×** | 向量不同（非语义编码器，仅冒烟路径） |
| numpy `sliding_window_view` + 算术哈希 | 9.38ms = **7.9×** | 向量不同 + 新增依赖 |

**为什么 100× 不可达**：100 倍要求 0.9ms 跑完 100×500 字符 = 9µs/chunk；而仅 500 次 Python 级循环（无任何哈希）就已 ≥90µs/chunk。要跨过这一步只能把循环搬进 C（numpy 全向量化 7.9× 后剩余开销是 `.tolist()`/bincount 固定成本），仍然到不了 100×。
**结论**：采纳「缓存槽位」这一个 5.6× 改动，不采纳 100× 目标；端到端延迟的真实大头是 LLM 网络调用（**未测量**：无 API key）。

---

## 2. 删掉一半代码保留功能 —— 不采纳（可删 178 行 = 16.1%，到不了一半）

`wc -l` 原样输出：

```
   1103 total                      # app+eval+tests
     67 app/tools/base.py
     49 app/rag/store.py
     62 app/rag/loader.py
    128 app/rag/vector_store.py
     51 app/rag/document_loader.py
```

- **死代码 67 行**：`app/tools/base.py` 的 `AgentTools`/`WebTools` 全仓 0 引用（`grep -rn "AgentTools\|WebTools" --include=*.py .` 只命中 `app/tools/base.py:9,47` 两个定义处）。
- **重复实现 111 行**：两套并行的 RAG —— `store.py`(49)+`loader.py`(62) 是线上路径，`vector_store.py`(128)+`document_loader.py`(51) 是测试/基准路径（见第 3 节 K4）。删掉其中一套 = 111 行。
- 67 + 111 = **178 行 = 16.1%**。
- 要到 50%（551 行）只能删 agents/api/eval —— 属删功能，题面禁。
- **附加理由**：「功能没少」的判据本身不成立——pytest 现状 `2 failed, 1 skipped`（环境原因），没有可靠绿基线，任何删减都无法被证明安全。

---

## 3. 找出潜在边界条件与逻辑漏洞 —— 采纳（6 条真问题 + 1 类已查无命中）

枚举方法：输入域（分块器/编码器/ID）→ 并发与主键 → 失败注入（依赖缺失）→ 资源上限 → 权限（Agent 工具）→ 计时口径。

### K1 分块器重复吐出已 flush 的段落（真 bug）
`app/rag/loader.py:51-59`：长段落分支 `chunks.append(current)` 之后**没有把 `current` 置空**，下一段会被拼回这个已经输出的段落里。
复现（`/tmp/fq/bench_studio.py`，输入 `"A"*40 + "\n\n" + "B"*700 + "\n\n" + "C"*40`）：

```
  chunk0: len=40 head='AAAAAAAAAAAA'
  chunk1: len=600 head='BBBBBBBBBBBB'
  chunk2: len=180 head='BBBBBBBBBBBB'
  chunk3: len=82 head='AAAAAAAAAAAA'      # A40 + "\n\n" + C40，A 段被索引两次
```

后果：同一段文本进库两次 → 检索结果重复、占 top_k 名额。修法一行：`chunks.append(current); current = ""`。
**未当场修**：`loader.py:4` 依赖 `app.rag.store` → chromadb 在本机 import 即崩（K5），改完无法跑测试证明，故只报不改。

### K2 主键不是内容哈希，跨进程不确定（真 bug）
`app/rag/vector_store.py:98`：`ids = [str(hash(t)) for t in texts]` —— 读了 `PYTHONHASHSEED`。
实测：`PYTHONHASHSEED=0 → -1183256102670995025`，`PYTHONHASHSEED=1 → 1721467810672300647`（同一字符串相同文本）。
后果：同一段文字在两个进程里入库得到不同 id → 重复文档而不是覆盖；无法复现。`store.py:20` 的 `md5(text)[:12]` 是同一缺陷的弱版（48 位空间）。

### K3 主键撞车：`file.stem` 不含后缀（真 bug）
`app/rag/loader.py:24`：`ids = [f"{file.stem}_chunk{i}" ...]`。
实测：`Path("a.md").stem == Path("a.py").stem == "a"` → 两文件产生同一批 id `['a_chunk0','a_chunk1']`。`load_directory` 允许 `.md/.py/.txt/.json/.html` 同目录并存（`:20`），后入库的覆盖先入库的。

### K4 测试测的不是线上路径（架构级真问题）
- 线上：`app/main.py:24`、`app/api/routes.py:6-7`、`agents/researcher.py:4`、`agents/writer.py:7` → `rag.loader` + `rag.store`；
- 测试/基准：`tests/test_agents.py:36-37`、`bench_rag_wiring.py:22-23` → `rag.document_loader` + `rag.vector_store`。
两套行为不同：分块 600/80 vs 500/50、ID 方案 md5 vs `hash()`、编码器可注入 vs 不可注入。
→ 绿测试不覆盖发版路径；K1 就在线上路径里，而测试路径没有这个 bug。

### K5 层间无依赖隔离 + 无锁（环境实证，8 条用例被拖红）
`python3 -c "import chromadb"` → VersionError（gencode 6.33.5 / runtime 5.29.6）。`importlib.metadata.requires('chromadb')` **不含 protobuf 声明**；本机 protobuf 5.29.6 被 `ortools`/`googleapis-common-protos`（需 ≥6.33）等别的包钉住 —— 是机器级冲突，但项目的后果是实测的：
8/20 eval 用例（EMB-01..03、CHK-01..03、ORC-01/02）与 pytest 2 例在**任何项目代码执行前**就红。
其中 ORC-01/ORC-02 是 agents.routing —— 只因 import 链碰到 `app.agents` → `app.rag.loader` → chromadb 就失败，说明层间没有隔离。`requirements.txt` 12 项无 lock/constraints。

### K6 「index_seconds」是结构性 0（计时口径缺陷）
`bench_rag_wiring.py:37-40`：`t_idx0 = perf_counter()` 与 `t_idx = perf_counter() - t_idx0` 之间没有任何工作 → 已提交的 `results/bench-hash.json` 里 `"index_seconds": 0.0` 不是测量结果（索引耗时发生在 `load_directory` 内部，被算进 `load_seconds`）。

### K7 Agent 工具无路径约束（真漏洞，设计如此，不修）
`app/tools/file_tools.py:8-19` `read_file(filepath)` 与 `:45-51` `save_file(filepath, content)` 直接用 `Path(filepath)`，无根目录校验。被 prompt injection 的 Agent 可读 `~/.ssh/*`、可写任意路径。属功能设计变更（需要 sandbox 根 + allowlist），不在本轮修。

**已查无命中**：并发共享可变状态 —— `grep` 全仓无 `global`/线程/锁，除 chroma client 外无共享写；资源上限 —— `read_file` 截 5000 字符（`file_tools.py:15-17`）、`list_directory` 截 100 项（`:41`），均有界。

---

## 4. 假设无限时间重审方案 —— 采纳（最贵的决定：为了「测试不下载模型」复制了一整套 RAG）

**今天重做**：单一 `RAGStore` 接口（`chunk / embed / upsert / query`），生产与测试**共用同一实现**，编码器只作为构造参数注入；id = `sha256(text)[:16]`；`requirements` 带 constraints，CI 只跑这一条路径 + `eval/run_cases.py`。

**当前最贵的一个决定**：为了「让测试不依赖 ~80MB 模型下载」新写了 `vector_store.py` + `document_loader.py`（179 行），而不是把 `_hash_embedding` 做成 `loader` 的注入点。代价：测试与线上跑不同代码（K4）→ K1 藏在线上路径里没被测到，K5 让 8 条用例红在无关层。
**迁移成本**：删 111 行、改 4 处 import、给 `DocumentLoader` 加一个 `embedding_fn` 参数；**回滚点**：单个 commit（`git revert` 即可）。
**只是更优雅、不做**：把 agents 全链路改 async。
**与第 1/2 条交叉**：第 2 条要删的就是这一套重复；第 1 条的 5.6× 若分散在两套实现里要改两遍 —— 合并后只落一次。

---

## 5. 以顶级工程师标准打磨 —— 采纳 4 条（每条带判据）

| # | 现状证据 | 改法 | 验证方式 |
|---|---|---|---|
| a | `tests/test_agents.py:3-5` 自述 "smoke scripts, not unit tests: they print and return None … cannot fail on a wrong answer"；`test_rag` 无断言 | 把 print 换成 assert（`count>0`、`len(results)>0`、`distance` 单调） | 注入 `count=0` 必须红 |
| b | 最强门 `eval/run_cases.py`（20 条 + 能变红的 `--selftest`，实测把 CFG-01 打红）**没接进 CI**：`grep -rn "run_cases\|eval/" .github/workflows/*.yml` 无命中 | `ci.yml` 加 `make eval`（Makefile:9-12 已经写好三步；Makefile:2 自称『证据来源: ci.yml』，但 `grep -n eval .github/workflows/ci.yml` 0 命中 → 该出处是假的） | PR 上三步都执行 |
| c | `requirements.txt` 无 lock；本机 protobuf 5.29.6 与 chromadb gencode 6.33.5 冲突 → 8 用例红 | 加 `constraints.txt` 钉 `protobuf>=6`，CI 用 `-c constraints.txt` 安装 | 新 venv 安装后 `import chromadb` 成功 |
| d | `app/tools/base.py` 67 行 0 引用 | 删除 | `grep -rn AgentTools\|WebTools` → 0 且 pytest 结果不变 |

---

## 待办 / 未做

1. **未测量**：端到端 RAG 延迟与检索质量、Agent 端到端（chromadb 不可用 + 无 `DEEPSEEK_API_KEY`）。
2. K1/K2/K3 未修：K1 需能 import `loader` 才能用测试证明（本机 chromadb 崩），K2/K3 会改变已有库内容。
3. 第 1 条的 5.6× 缓存改动未落地（需先有 K4 的合并，否则要改两处）。
4. 第 5 节 b/c/d 未改（审计为主）。
5. eval 里 8 条环境红未做任何「让它绿」的口径调整（按题面约束 2，禁改判据）。
