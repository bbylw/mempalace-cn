<div align="center">

<img src="https://raw.githubusercontent.com/MemPalace/mempalace/main/assets/mempalace_logo.png" alt="MemPalace" width="240">

# MemPalace

本地优先的 AI 记忆。逐字存储、可插拔存储后端，LongMemEval 原始模式 R@5 96.6%——零 API 调用。

[![][version-shield]][release-link]
[![][python-shield]][python-link]
[![][license-shield]][license-link]
[![][discord-shield]][discord-link]

</div>

> [!IMPORTANT]
> **没有接自动保存钩子时，Claude Code 会话会在 30 天后过期。** [查看说明](https://github.com/MemPalace/mempalace/discussions/1388)
>
> 需要最短的恢复与设置路径？使用 [Claude Code retention setup checklist](https://mempalaceofficial.com/guide/claude-code-retention.html)。

---

## 它是什么

MemPalace 把对话历史按逐字文本保存，再用语义搜索取回。它不摘要、不提取、不改写。索引是有结构的——人与项目成为**翼（wings）**，主题成为**房间（rooms）**，原始内容放在**抽屉（drawers）**里——因此搜索可以限定范围，而不是在扁平语料上盲查。

检索层是可插拔的。当前默认后端是 ChromaDB；接口定义在 [`mempalace/backends/base.py`](https://github.com/MemPalace/mempalace/blob/main/mempalace/backends/base.py)，可以在不改动系统其他部分的情况下换入其他后端。

除非你主动开启，否则内容不会离开你的机器。

架构、概念与挖掘流程：[mempalaceofficial.com/concepts/the-palace](https://mempalaceofficial.com/concepts/the-palace.html)。

---

## 安装

### Agent 引导安装

先安装 MemPalace 的 skills，再让编码 Agent 完成设置。设置 skill 会检测系统、安装 Python 包、配置 MCP，并询问你要私有本地宫殿、共享大脑 hub，还是连接现有 hub 的客户端：

```bash
npx skills add MemPalace/mempalace
```

仓库提供三个 skills：`mempalace` 负责引导安装与日常操作，`mempalace-recall` 负责回答前检索，`mempalace-task` 负责 logstream 委派。安装 skill 本身不会安装 MemPalace CLI 或 MCP 服务器；设置 skill 会引导 Agent 完成这些系统改动，并验证连接。

引导设置期间，Agent 可以提议每周检查稳定版更新。该检查默认关闭；开启后只会访问 PyPI，且绝不会自动安装更新。缓存到的可用版本会出现在作用域化的 `mempalace_status` 字段中，分别对应正在服务的运行时，以及（存在本地代理时）代理的客户端运行时，让 Agent 在展示精确升级方案之前先说明版本并请求授权。设置过程会记录运行时来自 `uv tool`、`pipx` 还是 `pip`，因此升级方案不会给出错误的安装器命令。

### 直接安装 CLI

MemPalace 提供 CLI。请把它安装在隔离环境中，以避免 Debian/Ubuntu/Homebrew Python 上的 PEP 668 错误，并防止 `chromadb`、`numpy`、`grpcio` 等依赖与全局 site-packages 中的其他包冲突。

推荐使用 [`uv`](https://docs.astral.sh/uv/)——`uv tool install` 会把 `mempalace` CLI 放进隔离环境并加入 PATH：

```bash
uv tool install mempalace
mempalace init ~/projects/myapp
```

如果更喜欢 [`pipx`](https://pipx.pypa.io/)，用法相同：

```bash
pipx install mempalace
```

只有在已激活的 virtualenv 中、并且确实需要 `import mempalace` 时，才建议使用普通 `pip`：

```bash
python -m venv .venv && source .venv/bin/activate
pip install mempalace
```

### Android / Termux

原生 Termux 安装暂不支持：ChromaDB、ONNX Runtime 等编译依赖只发布 Linux wheel，不发布 Android wheel。Android ARM64 用户可以在隔离的 Debian PRoot 容器中运行常规 Linux 包。参见 [Termux 安装说明](https://github.com/MemPalace/mempalace/blob/main/website/guide/termux.md)中的测试配置和保留 argv 的启动器。

### Docker

也可以使用容器镜像运行 MCP 服务器或 CLI，无需本地 Python 工具链。镜像支持多架构（amd64 + arm64），在 Apple Silicon 上原生运行：

```bash
docker pull ghcr.io/mempalace/mempalace:latest
```

所有内容都持久化在 `/data` 下——宫殿、配置和缓存的嵌入模型——因此在那里挂载卷，并在多次运行之间复用：

```bash
# 通过 stdio 运行 MCP 服务器——注意 -i 参数（JSON-RPC 需要 stdin）
docker run -i --rm -v mempalace-data:/data ghcr.io/mempalace/mempalace

# 运行任意 CLI 命令。容器只能看到你挂载的内容，因此挂载要挖掘的目录——
# 只读即可，挖掘从不写入源目录。
docker run --rm -v mempalace-data:/data -v /path/to/project:/work:ro \
  ghcr.io/mempalace/mempalace mine /work
docker run --rm -v mempalace-data:/data ghcr.io/mempalace/mempalace search "why GraphQL"
```

第一条需要嵌入的命令会把模型下载到 `/data`（默认 `minilm` 约 80 MB，`embeddinggemma` 约 300 MB）。只要卷持久化，这就是一次性开销；但这也意味着第一次调用较慢且需要网络——在判断容器是否卡死之前值得先了解。

把它作为 stdio 服务器接入 MCP 客户端（例如 Claude Code）。挂载任何你希望服务器挖掘的内容——否则它无法访问你的 transcript：

```json
{
  "mcpServers": {
    "mempalace": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-v", "mempalace-data:/data",
        "-v", "/absolute/path/to/.claude/projects:/transcripts:ro",
        "ghcr.io/mempalace/mempalace"
      ]
    }
  }
}
```

这里要使用真实的绝对路径——`~` 和 `$HOME` 并非所有 MCP 客户端都会展开。此后的路径都是容器内路径：挖掘 `/transcripts`，而不是 `~/.claude/projects`。

**Linux 上的挂载权限。** 镜像以 uid 1000 运行，而 bind mount 会保留宿主机所有权，因此挂载目录必须对该 uid 可读——普通的 `0755` checkout 可以，`0700` 目录不行，失败时会表现为 `PermissionError: [Errno 13]`，而不是任何与 Docker 有关的提示。Docker Desktop 在 macOS 和 Windows 上会映射 uid，所以这个问题只影响 Linux。**不要**用 `--user` 绕过：镜像内的 `/data` 属于 uid 1000，其他 uid 根本无法写入宫殿。

也可以使用 `docker compose run --rm mcp`（参见 `docker-compose.yml`）；`deploy/docker-compose.server.yml` 用于启动团队服务器。如果想自己构建镜像而不是拉取——GPU 变体必须自行构建，它没有发布：

```bash
docker build -t mempalace .                                  # CPU
docker build --build-arg EXTRAS="extract,spellcheck" -t mempalace .
docker build -f Dockerfile.gpu -t mempalace:gpu .            # CUDA；运行时加 --gpus all
```

GPU 镜像仅支持 x86_64：`onnxruntime-gpu` 不发布 aarch64 Linux wheel，因此在 ARM 主机（包括 Apple Silicon）上执行最后一条构建会以依赖解析错误失败，而不是给出明显的提示。

注意：从克隆构建会使用你检出的分支；`develop` 是默认分支，如果你想要已发布版本，请拉取已发布的镜像。

## 存储后端

ChromaDB 是默认后端，无需配置。MemPalace 同时提供可插拔的后端契约，并在刻意不同的底层存储上验证，避免契约无意中被某个厂商绑定。所有非默认后端都是按需开启。

| 后端 | 模式 | 安装 | 命名空间 | 词法检索 | 配置方式 |
| ---- | ---- | ---- | :------: | :------: | -------- |
| `chroma` _（默认）_ | 本地（嵌入式） | 内置 | – | ✓ | – |
| `sqlite_exact` | 本地（精确 NumPy） | 内置 | – | ✓ | – |
| `rust_exact` | 本地（原生向量） | wheel / 编译 | – | ✓ | – |
| `milvus` | 本地（Lite）· 可选 Server | `mempalace[milvus]` | ✓ | ✓ | `MEMPALACE_MILVUS_URI` |
| `qdrant` | Server（REST） | 内置 | ✓ | ✓ | `MEMPALACE_QDRANT_URL` |
| `pgvector` | Server（Postgres） | `mempalace[pgvector]` | ✓ | ✓ | `MEMPALACE_PGVECTOR_DSN` |

通过 `--backend <name>`、`MEMPALACE_BACKEND=<name>` 或 `config.json` 中的 `"backend": "<name>"` 选择。`rust_exact` 在磁盘上使用与 `sqlite_exact` 完全相同的 `sqlite_exact.sqlite3` 文件，零数据迁移。单独分发的 wheel 和可执行文件参见[原生安装与向量 CLI 用法](https://github.com/MemPalace/mempalace/blob/main/crates/README.md)。

### 原生向量搜索

`rust_exact` 和独立的 `mempalace-native` CLI 使用原生 Rust 引擎扫描同一个 `sqlite_exact` 数据库。对于复杂过滤、请求返回嵌入，以及未安装原生扩展的安装，`rust_exact` 适配器会回退到 Python 后端；`mempalace-native` 可执行文件仅使用 Rust，没有 Python 回退。本版本未发布基准数字；可用 `mempalace-native bench --db <sqlite_exact.sqlite3>` 在自己的数据上测量。核心工作区、PyO3 绑定和原生 CLI 参见 [`crates/`](https://github.com/MemPalace/mempalace/tree/main/crates)。

## 快速开始

```bash
# 把内容挖掘进宫殿
mempalace mine ~/projects/myapp                    # 项目文件
mempalace mine ~/.claude/projects/ --mode convos   # Claude Code 会话（按项目用 --wing 限定范围）

# 搜索
mempalace search "why did we switch to GraphQL"

# 为新会话加载上下文
mempalace wake-up

# 评估宫殿组织得如何（只读，MCP 服务器运行时也安全）
mempalace audit
```

Claude Code、Gemini CLI、[Antigravity](https://mempalaceofficial.com/guide/antigravity.html)、兼容 MCP 的工具和本地模型，参见 [mempalaceofficial.com/guide/getting-started](https://mempalaceofficial.com/guide/getting-started.html)。

---

## 基准测试

下面的所有数字都可以用 [`benchmarks/BENCHMARKS.md`](https://github.com/MemPalace/mempalace/blob/main/benchmarks/BENCHMARKS.md) 中的命令从本仓库复现。完整的逐题结果文件提交在 `benchmarks/results_*` 下。

**LongMemEval——检索召回（R@5，500 题）：**

| 模式 | R@5 | 需要 LLM |
|---|---|---|
| 原始（语义搜索，无启发式，无 LLM） | **96.6%** | 不需要 |
| Hybrid v4，留出 450 题（在 50 题开发集上调参，训练时未见） | **98.4%** | 不需要 |
| Hybrid v4 + LLM 重排序（完整 500 题） | ≥99% | 任意可用模型 |

原始 96.6% 不需要 API 密钥、不需要云、任何阶段都不需要 LLM。混合流水线增加了关键词加权、时间邻近加权和偏好模式提取；留出的 98.4% 是更诚实的泛化数字。

重排序流水线使用 LLM 阅读器，从 top-20 检索到的会话中选出最佳候选。它适用于任何能力尚可的模型——我们已用 Claude Haiku、Claude Sonnet 和通过 Ollama Cloud 的 minimax-m2.7 复现（不依赖 Anthropic）。原始与重排序之间的差距与模型无关；我们不把“100%”作为标题数字，因为最后 0.6% 是通过检查特定错误答案达到的，而 `benchmarks/BENCHMARKS.md` 将其标记为应试。

**其他基准（完整结果见 [`benchmarks/BENCHMARKS.md`](https://github.com/MemPalace/mempalace/blob/main/benchmarks/BENCHMARKS.md)）：**

| 基准 | 指标 | 得分 | 说明 |
|---|---|---|---|
| LoCoMo（会话级，top-10，无重排） | R@10 | 60.3% | 1,986 题 |
| LoCoMo（hybrid v5，top-10，无重排） | R@10 | 88.9% | 同一题集 |
| ConvoMem（全类别，250 条） | 平均召回 | 92.9% | 每类 50 条 |
| MemBench（ACL 2025，8,500 条） | R@5 | 80.3% | 全类别 |

我们刻意不做与 Mem0、Mastra、Hindsight、Supermemory 或 Zep 的并排比较。这些项目在不同切分上发布不同指标，把检索召回和端到端问答准确率放在一起并不是诚实的比较。各项目发布的数字请参见其自己的研究页面。

**复现每一个结果：**

```bash
git clone https://github.com/MemPalace/mempalace.git
cd mempalace
uv sync --extra dev   # 或：pip install -e ".[dev]"
# 数据集下载命令见 benchmarks/README.md
uv run python benchmarks/longmemeval_bench.py /path/to/longmemeval_s_cleaned.json
```

---

## 知识图谱

MemPalace 包含带有效期窗口的时序实体关系图——添加、查询、失效、时间线——由本地 SQLite 支撑。用法和工具参考：[mempalaceofficial.com/concepts/knowledge-graph](https://mempalaceofficial.com/concepts/knowledge-graph.html)。

## MCP 服务器

47 个 MCP 工具覆盖宫殿读写、知识图谱操作、跨翼导航、抽屉管理、Agent 日记，以及 Agent 协作（logstream 事件 + artifact handoff）。安装方式和完整工具列表：[mempalaceofficial.com/reference/mcp-tools](https://mempalaceofficial.com/reference/mcp-tools.html)。

## Agent

每个专职 Agent 在宫殿里拥有自己的翼和日记。运行时通过 `mempalace_list_agents` 发现彼此——不会让你的系统提示膨胀：[mempalaceofficial.com/concepts/agents](https://mempalaceofficial.com/concepts/agents.html)。

## 自动保存钩子

**Claude Code、Codex CLI 和 Cursor IDE** 的自动保存钩子会周期性保存，并在上下文压缩之前保存：

- Claude Code + Codex：[mempalaceofficial.com/guide/hooks](https://mempalaceofficial.com/guide/hooks.html)
- Cursor IDE（增加会话开始时的召回，以及压缩前的 transcript 快照）：[mempalaceofficial.com/guide/cursor-hooks](https://mempalaceofficial.com/guide/cursor-hooks.html)

如果时间紧张，先看 [Claude Code retention setup checklist](https://mempalaceofficial.com/guide/claude-code-retention.html)：接好钩子、备份现有 JSONL transcript，再用 `mempalace mine ~/.claude/projects/ --mode convos` 回填。

如果希望在钩子产生的文件级分块之上实现逐条消息召回，定期运行 `mempalace sweep <transcript-dir>`——它会为每条用户/助手消息保存一个逐字抽屉，幂等且可续跑。

---

## 系统要求

- Python 3.10+
- 一个向量存储后端（默认 ChromaDB）
- 嵌入模型约 300 MB 磁盘空间。用 `mempalace init --embedding-model` 选择：`embeddinggemma`（embeddinggemma-300m，多语言，支持 100+ 种语言，推荐）或 `minilm`（all-MiniLM-L6-v2，仅英文，约 30 MB）。细节和迁移说明见 [`mempalace/embedding.py`](https://github.com/MemPalace/mempalace/blob/main/mempalace/embedding.py) 的 docstring。
- 可选——在服务器上计算嵌入而不是本地。在 `~/.mempalace/config.json` 中设置 `embedding_model: "openai-compat"`，并配合 `embedding_api_url` / `embedding_api_model`（如果服务器需要认证，再加 `embedding_api_key`），即可使用任何 OpenAI 兼容的 `/v1/embeddings` 端点——LM Studio、llama.cpp、vLLM、Ollama 的 OpenAI shim，或自托管服务器（例如更大的多语言或 GPU 服务的嵌入模型）。每个键都可以通过对应的 `MEMPALACE_EMBEDDING_API_*` 环境变量覆盖。当端点位于本机或局域网时，内容不会离开你的网络。切换过去需要执行 `mempalace repair rebuild-index`（向量空间不同）。

GPU 设置参见[模型/设备支持表](https://github.com/MemPalace/mempalace/blob/main/website/guide/configuration.md#embedding-models-and-devices)。在 Apple Silicon 上，MiniLM 和 EmbeddingGemma ONNX 预期使用 CPU：MiniLM 禁用了 CoreML，EmbeddingGemma 则将它排除在自动选择之外，以避免无效向量。实验性的 [EmbeddingGemma 2](https://github.com/MemPalace/mempalace/blob/main/docs/embeddinggemma2.md) 支持 PyTorch MPS，带健康检查和 CPU 回退。在现有宫殿上更换模型需要重新嵌入；只更换设备不需要。

核心基准路径不需要 API 密钥。

## 文档

- 入门：[mempalaceofficial.com/guide/getting-started](https://mempalaceofficial.com/guide/getting-started.html)
- CLI 参考：[mempalaceofficial.com/reference/cli](https://mempalaceofficial.com/reference/cli.html)
- Python API：[mempalaceofficial.com/reference/python-api](https://mempalaceofficial.com/reference/python-api.html)
- 完整基准方法：[benchmarks/BENCHMARKS.md](https://github.com/MemPalace/mempalace/blob/main/benchmarks/BENCHMARKS.md)
- 发布说明：[CHANGELOG.md](https://github.com/MemPalace/mempalace/blob/main/CHANGELOG.md)
- 更正与公开通知：[docs/HISTORY.md](https://github.com/MemPalace/mempalace/blob/main/docs/HISTORY.md)

## 贡献

欢迎 PR。参见 [CONTRIBUTING.md](https://github.com/MemPalace/mempalace/blob/main/CONTRIBUTING.md)。

## 许可证

MIT——参见 [LICENSE](https://github.com/MemPalace/mempalace/blob/main/LICENSE)。

<!-- Link Definitions -->
[version-shield]: https://img.shields.io/badge/version-3.12.0-4dc9f6?style=flat-square&labelColor=0a0e14
[release-link]: https://github.com/MemPalace/mempalace/releases
[python-shield]: https://img.shields.io/badge/python-3.10+-7dd8f8?style=flat-square&labelColor=0a0e14&logo=python&logoColor=7dd8f8
[python-link]: https://www.python.org/
[license-shield]: https://img.shields.io/badge/license-MIT-b0e8ff?style=flat-square&labelColor=0a0e14
[license-link]: https://github.com/MemPalace/mempalace/blob/main/LICENSE
[discord-shield]: https://img.shields.io/badge/discord-join-5865F2?style=flat-square&labelColor=0a0e14&logo=discord&logoColor=5865F2
[discord-link]: https://discord.com/invite/ycTQQCu6kn
