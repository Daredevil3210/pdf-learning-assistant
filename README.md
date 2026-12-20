# 智能文档问答助手

基于 HelloAgents 的本地 PDF 学习助手，结合检索增强生成（RAG）和智能体记忆系统，支持文档问答、笔记记录和学习回顾。

## 功能

| 功能 | 实现 |
| --- | --- |
| PDF 文档入库 | MarkItDown 解析、文本分块、Embedding 与 Qdrant 索引 |
| 智能问答 | RAGTool 检索相关内容，支持 MQE 多查询扩展和 HyDE 假设性文档嵌入 |
| 学习记忆 | MemoryTool 记录学习事件、问题和笔记 |
| 学习回顾 | 根据关键词检索历史记忆 |
| 学习统计 | 查看会话时长、文档数、提问数与笔记数，生成 JSON 报告 |
| Web 界面 | Gradio 提供上传、问答、笔记和统计页面 |

## 系统结构

```mermaid
flowchart TD
    UI[Gradio] --> A[PDFLearningAssistant]
    A --> R[RAGTool]
    A --> M[MemoryTool]
    R --> P[MarkItDown 与分块]
    P --> E[Embedding]
    E --> Q[Qdrant]
    R --> L[DeepSeek 或兼容 LLM]
    M --> W[工作记忆]
    M --> Q
    M --> N[Neo4j]
    M --> S[SQLite]
```

## 环境准备

- Python 3.13（Windows）
- Qdrant 向量数据库和 Neo4j 图数据库，启动后配置服务地址
- Ollama 的 Qwen3-Embedding 0.6B 模型，输出 1024 维向量
- DeepSeek API 或其他 OpenAI 兼容的 LLM 服务

从项目目录打开 PowerShell，创建独立虚拟环境。

```powershell
py -3.13 -m venv .venv
& ./.venv/Scripts/python.exe -m pip install -r requirements.txt
```

如需安装用于语义记忆的中文和英文 NLP 模型：

```powershell
& ./.venv/Scripts/python.exe -m spacy download zh_core_web_sm
& ./.venv/Scripts/python.exe -m spacy download en_core_web_sm
```

使用 Ollama 时，先确保它已运行，再下载嵌入模型。

```powershell
ollama pull qwen3-embedding:0.6b
```

## 配置

在项目根目录自行创建 `.env`，按你的实际环境填写。以下地址和名称为本地配置示例，密钥与密码位置使用占位符。

```dotenv
LLM_MODEL_ID=your-deepseek-model
LLM_BASE_URL=https://api.deepseek.com
LLM_API_KEY=your-api-key

QDRANT_URL=http://127.0.0.1:6333
QDRANT_VECTOR_SIZE=1024
NEO4J_URI=bolt://127.0.0.1:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your-neo4j-password

EMBED_MODEL_TYPE=dashscope
EMBED_MODEL_NAME=qwen3-embedding:0.6b
EMBED_BASE_URL=http://127.0.0.1:11434/v1
EMBED_API_KEY=ollama
```

HelloAgents 0.2.9 的统一嵌入器在此配置中通过 OpenAI 兼容服务访问 Ollama。Qdrant 启用认证时，再设置 `QDRANT_API_KEY`。向量集合维度应与嵌入模型一致。

## 启动

```powershell
& ./.venv/Scripts/python.exe -X utf8 app.py
```

默认访问 [http://127.0.0.1:7860](http://127.0.0.1:7860)，依次初始化助手、上传 PDF、加载文档，然后在智能问答页面提问。也可以添加学习笔记，或在学习统计页面生成报告。

如果 7860 端口已被占用，可以在启动前设置 PowerShell 环境变量 `$env:GRADIO_SERVER_PORT='7861'`，再访问对应端口。

Gradio 默认仅监听回环地址，适合单机学习使用。当前界面使用单个助手实例。若需要多人在线使用，应增加登录与会话隔离。调用云端 LLM 前，请确认上传文档和提问内容适合交给对应服务处理。

## 依赖兼容性

`requirements.txt` 固定了 Gradio、Pydantic、FastAPI、Starlette 等已验证版本，避免旧版 Gradio 的 JSON Schema 与网页模板接口兼容性问题。当前已验证语法、导入、Gradio 页面启动及 API 信息接口。数据库连接、PDF 全量入库和真实 LLM 问答仍需在各自环境中进行端到端测试。

## 文件隐私

请在本机保存 API 密钥、数据库密码、PDF 原件、知识库、记忆库和生成的学习报告。Git 忽略规则覆盖上述本地配置及常见运行产物。

## 来源与许可

本项目基于 Datawhale [《Hello Agents》第 8 章 8.4 智能文档问答助手](https://github.com/datawhalechina/hello-agents/blob/main/code/chapter8/11_Q%26A_Assistant.py)，保留其 PDFLearningAssistant 和 Gradio 示例，调整默认监听地址并补充独立项目运行配置。

原课程采用 CC BY-NC-SA 4.0 国际许可，本学习项目沿用同一许可。详见 [LICENSE](LICENSE) 和 [上游仓库](https://github.com/datawhalechina/hello-agents)。
