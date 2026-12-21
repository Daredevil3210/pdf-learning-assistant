# 智能文档问答助手

基于 **HelloAgents、RAG 和 Memory** 的本地 PDF 学习助手。上传技术资料、论文或课程文档后，可以检索相关知识、向文档提问、记录学习笔记，并回顾历史学习内容。

[运行效果](#运行效果) · [系统架构](#系统架构) · [环境安装](#环境安装) · [模型与数据库配置](#模型与数据库配置) · [启动与使用](#启动与使用) · [常见问题](#常见问题)

## 运行效果

以下为项目实际启动后的 Gradio 网页截图，使用独立测试会话拍摄。

### 1. 开始使用与 PDF 上传

![智能文档问答助手首页](docs/screenshots/01-start.png)

### 2. 智能问答、学习笔记与统计

| 智能问答 | 学习笔记 |
| --- | --- |
| ![智能问答页面](docs/screenshots/02-qa.png) | ![学习笔记页面](docs/screenshots/03-notes.png) |
| 输入问题，基于已加载的文档检索并生成回答。 | 写入学习心得、重要概念和知识总结。 |

**学习统计与报告**

![学习统计和报告页面](docs/screenshots/04-stats.png)

## 核心功能

| 功能 | 实现方式 |
| --- | --- |
| PDF 文档入库 | MarkItDown 解析文档，按段落和 Token 分块，Embedding 后建立 Qdrant 索引 |
| 智能问答 | RAGTool 支持基础检索、MQE 多查询扩展、HyDE 假设性文档嵌入 |
| 学习记忆 | MemoryTool 记录当前任务、问题、学习事件和知识笔记 |
| 学习回顾 | 根据关键词搜索历史记忆，辅助复习 |
| 学习统计 | 统计会话时长、文档加载数、提问数、笔记数 |
| 学习报告 | 汇总学习统计、记忆摘要和 RAG 状态并保存 JSON |
| Web 界面 | Gradio 提供 PDF 上传、问答、笔记与学习统计页面 |

## 系统架构

```mermaid
flowchart LR
    A[PDF 文档] --> B[MarkItDown 解析]
    B --> C[文本分块]
    C --> D[Embedding]
    D --> Q[(Qdrant)]
    U[用户问题] --> M[MQE / HyDE]
    M --> Q
    Q --> R[相关文本片段]
    R --> L[LLM 生成答案]
    U --> L
    L --> UI[Gradio 展示]
    U --> MEM[MemoryTool]
    UI --> MEM
    MEM --> W[工作记忆]
    MEM --> S[(SQLite)]
    MEM --> Q
    MEM --> N[(Neo4j)]
    MEM --> REPORT[学习报告]
```

- **RAG** 将用户问题与文档中的相关知识关联，召回文本片段后构建问答上下文。
- **Memory** 保存学习经历与概念知识，支持历史查询、学习回顾和报告。
- **LLM** 用于查询扩展、假设性文档生成和最终回答。
- **Embedding** 将文本转换成向量，可由本地 Ollama 提供，与回答使用的 LLM 分开配置。

## 项目结构

```text
pdf-learning-assistant/
├─ app.py                    # PDFLearningAssistant 与 Gradio 应用
├─ requirements.txt          # Python 依赖与兼容版本
├─ docs/
│  └─ screenshots/           # 实际运行界面截图
├─ .gitignore                 # 本地配置和数据忽略规则
├─ README.md
└─ LICENSE                    # CC BY-NC-SA 4.0
```

运行时会生成知识库、记忆数据库和学习报告，这些内容保存在本机。

## 环境安装

### 1. 准备软件

以下为 Windows 本地环境的配置方案。数据库也可使用已部署的兼容服务。

| 软件或服务 | 推荐配置 | 用途 |
| --- | --- | --- |
| Git | 已安装 | 克隆项目 |
| Python | 3.13 | 运行应用 |
| HelloAgents | 0.2.9 | MemoryTool、RAGTool 与模型接口 |
| Gradio | 4.44.1 | Web 界面 |
| Qdrant | 1.15.5 | 文档与记忆的向量检索 |
| Neo4j Community | 5.26.35 | 语义记忆知识图谱 |
| Java | JDK 17 或 21 | Neo4j 5.26 所需运行环境 |
| Ollama | 本地安装 | 文本嵌入模型 |
| DeepSeek API | 有效 API Key | 高级检索和问答生成 |

### 2. 克隆项目并安装依赖

打开 PowerShell。

```powershell
git clone https://github.com/Daredevil3210/pdf-learning-assistant.git
Set-Location pdf-learning-assistant

py -3.13 -m venv .venv
& ./.venv/Scripts/python.exe -m pip install --upgrade pip
& ./.venv/Scripts/python.exe -m pip install -r requirements.txt
& ./.venv/Scripts/python.exe -m pip check
```

若已安装 uv，也可使用以下命令创建并安装项目环境。

```powershell
uv venv --python 3.13 .venv
uv pip install --python ./.venv/Scripts/python.exe -r requirements.txt
uv pip check --python ./.venv/Scripts/python.exe
```

`requirements.txt` 固定了经过兼容性验证的 Gradio、Pydantic、FastAPI、Starlette 等版本。建议使用独立虚拟环境，避免与其他项目发生依赖冲突。

### 3. 安装 NLP 模型（建议）

语义记忆使用 spaCy 提取实体和关系。安装中、英文模型，以便处理不同语言的文档与笔记。

```powershell
& ./.venv/Scripts/python.exe -m spacy download zh_core_web_sm
& ./.venv/Scripts/python.exe -m spacy download en_core_web_sm
```

## 模型与数据库配置

### 第一步：启动 Qdrant

**Windows 原生方式**

1. 从 [Qdrant v1.15.5 Release](https://github.com/qdrant/qdrant/releases/tag/v1.15.5) 下载 Windows x64 压缩包并解压。
2. 在解压目录中打开 PowerShell，执行：

```powershell
$env:QDRANT__SERVICE__HOST = '127.0.0.1'
./qdrant.exe
```

保持该窗口运行，打开 [Qdrant Dashboard](http://127.0.0.1:6333/dashboard) 检查服务。

**Docker 方式（已安装 Docker Desktop 时）**

```powershell
docker run -d --name pdf-assistant-qdrant -p 127.0.0.1:6333:6333 -p 127.0.0.1:6334:6334 -v pdf_assistant_qdrant:/qdrant/storage qdrant/qdrant:v1.15.5
```

下次启动已有容器使用 `docker start pdf-assistant-qdrant`。数据保存在命名卷内。

参考 [Qdrant 官方本地部署文档](https://qdrant.tech/documentation/quick_start/)。

### 第二步：启动 Neo4j

**Windows 原生方式**

1. 安装 JDK 17 或 21，并从 [Neo4j 部署中心](https://neo4j.com/deployment-center/) 下载 Neo4j Community 5.26 系列。
2. 确保 `JAVA_HOME` 指向对应的 JDK。尤其注意系统的 `java -version` 和 `JAVA_HOME` 下的 Java 版本可能不同。
3. 在解压后的 Neo4j 目录中打开 PowerShell。

```powershell
# 如果 JAVA_HOME 指向旧版 Java，请替换为实际安装的 JDK 目录
$env:JAVA_HOME = '替换为实际 JDK 17 或 21 的安装目录'
& "$env:JAVA_HOME/bin/java.exe" -version

# 仅在首次初始化全新数据库时运行，替换为自己的密码
./bin/neo4j-admin.bat dbms set-initial-password 'replace-with-your-own-password'

# 前台启动 Neo4j
./bin/neo4j.bat console
```

已有 Neo4j 数据库时，沿用它的现有用户名和密码，直接启动即可。默认 Bolt 端口为 7687，浏览器管理页为 [http://127.0.0.1:7474](http://127.0.0.1:7474)。

**Docker 方式（已安装 Docker Desktop 时）**

```powershell
docker run -d --name pdf-assistant-neo4j -p 127.0.0.1:7474:7474 -p 127.0.0.1:7687:7687 -e 'NEO4J_AUTH=neo4j/replace-with-your-own-password' -v pdf_assistant_neo4j:/data neo4j:5.26.35-community
```

运行前将密码占位符替换为自行设置的强密码。下次可使用 `docker start pdf-assistant-neo4j`。

参考 [Neo4j Windows 安装](https://neo4j.com/docs/operations-manual/current/installation/windows/) 和 [Docker 安装](https://neo4j.com/docs/operations-manual/current/docker/introduction/)。

### 第三步：配置 Ollama 嵌入模型

从 [Ollama 官网](https://ollama.com/download) 安装 Ollama 并启动服务。

```powershell
ollama pull qwen3-embedding:0.6b
ollama list
```

如果 Ollama 后台服务尚未运行，在另一个终端启动 `ollama serve`。默认 OpenAI 兼容接口地址为 `http://127.0.0.1:11434/v1`。

本项目使用 Qwen3-Embedding 0.6B 的默认 1024 维嵌入。可用以下命令确认服务正常以及实际输出维度。

```powershell
$payload = @{
    model = 'qwen3-embedding:0.6b'
    input = 'RAG learning demo'
} | ConvertTo-Json
$embedding = Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:11434/v1/embeddings' -ContentType 'application/json' -Body $payload
$embedding.data[0].embedding.Count
```

参考 [Qwen3-Embedding 模型](https://ollama.com/library/qwen3-embedding:0.6b) 和 [Ollama 嵌入接口文档](https://docs.ollama.com/api/openai-embeddings)。

### 第四步：配置 LLM 和环境变量

在 [DeepSeek 开放平台](https://platform.deepseek.com/) 获取 API Key。DeepSeek 提供 OpenAI 兼容接口，参见 [API 官方文档](https://api-docs.deepseek.com/)。

在项目根目录自行创建 `.env` 文件：

```powershell
notepad .env
```

复制下方配置，替换密钥、数据库密码和实际使用的模型名称。所有凭据均由本机自行填写。

```dotenv
# 回答生成与高级查询
LLM_MODEL_ID=deepseek-flash
LLM_BASE_URL=https://api.deepseek.com
LLM_API_KEY=your-api-key
LLM_TIMEOUT=120

# Qdrant 向量存储
QDRANT_URL=http://127.0.0.1:6333
QDRANT_COLLECTION=hello_agents_vectors
QDRANT_VECTOR_SIZE=1024

# Neo4j 图数据库
NEO4J_URI=bolt://127.0.0.1:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your-neo4j-password
NEO4J_DATABASE=neo4j

# Ollama 文本嵌入
EMBED_MODEL_TYPE=dashscope
EMBED_MODEL_NAME=qwen3-embedding:0.6b
EMBED_BASE_URL=http://127.0.0.1:11434/v1
EMBED_API_KEY=ollama
```

| 配置项 | 说明 |
| --- | --- |
| LLM_MODEL_ID | 用于扩展查询和答复的模型名称，请以服务提供商支持的模型为准 |
| LLM_BASE_URL / LLM_API_KEY | OpenAI 兼容 API 地址与访问密钥 |
| QDRANT_URL / QDRANT_COLLECTION | 向量服务地址及记忆集合名称，RAGTool 使用自己的 RAG 集合 |
| QDRANT_VECTOR_SIZE | 与 Embedding 输出保持一致，使用上述模型时为 1024 |
| NEO4J_URI / NEO4J_USERNAME / NEO4J_PASSWORD | Neo4j Bolt 地址、用户名和密码 |
| EMBED_MODEL_TYPE | HelloAgents 0.2.9 中的 REST 嵌入适配器使用 `dashscope` 标识 |
| EMBED_MODEL_NAME / EMBED_BASE_URL | 实际嵌入模型及 Ollama OpenAI 兼容接口 |
| EMBED_API_KEY | Ollama 本地服务可使用占位值；云服务需要对应的真实凭据 |

如果 Qdrant 开启了 API Key 认证，请在本地再设置 `QDRANT_API_KEY`。Embedding 模型或维度变化时，请使用匹配的新集合或按需重新索引文档。

也可使用 Ollama 的本地对话模型，将 LLM 地址改为 `http://127.0.0.1:11434/v1`，LLM_API_KEY 设为 `ollama`，LLM_MODEL_ID 填写已下载的对话模型名。嵌入模型配置保留独立设置。

### 第五步：启动前检查服务

```powershell
Test-NetConnection 127.0.0.1 -Port 6333
Test-NetConnection 127.0.0.1 -Port 7687
Test-NetConnection 127.0.0.1 -Port 11434
```

当上述服务的 `TcpTestSucceeded` 为 `True` 后，再进行助手初始化。

## 启动与使用

### 1. 启动网页

确认当前目录为项目根目录。

```powershell
& ./.venv/Scripts/python.exe -X utf8 app.py
```

终端会显示本地网页地址。打开 [http://127.0.0.1:7860](http://127.0.0.1:7860)。

如果端口 7860 已被占用：

```powershell
$env:GRADIO_SERVER_PORT = '7861'
& ./.venv/Scripts/python.exe -X utf8 app.py
```

此时打开 [http://127.0.0.1:7861](http://127.0.0.1:7861)。

### 2. 完成首次学习

1. 在“开始使用”页面输入一个用户 ID，点击 **初始化助手**，等待模型与数据库连接完成。
2. 上传具有可提取文本的 PDF，点击 **加载文档**，等待完成入库。
3. 切换到 **智能问答**，输入与文档内容相关的问题，例如“Transformer 架构有哪些核心组件？”。
4. 在 **学习笔记** 记录概念与心得，例如在相关概念栏填入 attention。
5. 在问答框输入“回顾一下关于注意力机制的学习”，系统将按照关键词走记忆查询分支。
6. 在 **学习统计** 点击刷新统计或生成报告。报告以 `learning_report_*.json` 文件形式保存在本机。

停止 Web 应用请在对应运行窗口按 Ctrl+C。单独运行的数据库和模型服务可继续供其他项目使用。

## 常见问题

| 问题 | 排查方式 |
| --- | --- |
| `TypeError: argument of type 'bool' is not iterable` | 旧版 Gradio Client 与新版 Pydantic 的 JSON Schema 兼容问题，重新按 requirements.txt 安装。 |
| `TypeError: unhashable type: 'dict'` | Starlette 1.x 模板接口与旧版 Gradio 不兼容，使用 requirements.txt 固定的 FastAPI 与 Starlette 版本。 |
| `When localhost is not accessible` | 先查看此前的服务端异常，再确认端口与代理对本机地址的设置；无需开启公开分享。 |
| Neo4j 无法启动或报 Java 类版本错误 | 使用 JDK 17 或 21，并检查 JAVA_HOME 是否仍指向 Java 8 等旧版本。 |
| 初始化失败或数据库连接失败 | 检查 Qdrant、Neo4j、Ollama 端口，并核对 .env 中的地址、认证和密码。 |
| 向量维度不匹配 | 检查嵌入接口输出维度及已有 Qdrant 集合配置，必要时使用新集合重新建立索引。 |
| PDF 加载后无法获得相关答案 | 确认文档包含可提取文本，扫描版 PDF 通常还需要 OCR；检查 API 和向量检索日志。 |
| LLM 返回认证错误或超时 | 检查模型名、Base URL、API Key 和服务连通性，按需调整 LLM_TIMEOUT。 |

## 验证与数据隐私

当前已验证 Python 语法、模块导入、Gradio 页面启动和 API 信息接口。截图使用独立的本地测试会话，展示四个功能页面。另使用临时 Qdrant、Neo4j 和 Ollama 验证了助手初始化。PDF 入库后的真实问答效果仍需结合数据库、文档质量和模型配置验证。

默认只监听回环地址，面向个人本地学习使用。当前界面使用单个助手实例，多人部署需额外实现登录与会话隔离。API 调用可能产生费用，交给云端模型的内容应适合对应服务处理。

`.env`、API 密钥、数据库密码、知识库、上传的 PDF、记忆数据库及学习报告请保存在本机。`.gitignore` 已排除上述配置与常见运行产物。

## 来源与许可

本项目基于 Datawhale [《Hello Agents》第 8 章 8.4 智能文档问答助手](https://github.com/datawhalechina/hello-agents/blob/main/code/chapter8/11_Q%26A_Assistant.py)，保留其 PDFLearningAssistant 和 Gradio 示例，调整默认监听地址并补充独立项目配置、启动说明和界面截图。

原课程采用 CC BY-NC-SA 4.0 国际许可，本学习项目沿用同一许可。详见 [LICENSE](LICENSE) 和 [上游仓库](https://github.com/datawhalechina/hello-agents)。
