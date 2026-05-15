# 🐾 PetAI - 智能宠物护理助手

基于 LLM + RAG + HyDE + 多级检索 + Agent 工作流的智能宠物健康咨询与护理建议系统。

## ✨ 功能特性

- 🤖 **AI 智能对话** — 专业宠物健康顾问，支持多轮对话，结构化回复
- 🔍 **三级 RAG 检索** — HyDE 假设文档生成 + 向量检索 + BM25 关键词检索 + RRF 融合 + BGE 重排序
- 🏥 **健康自检 Agent** — LangGraph 工作流驱动的症状分析（5节点流水线）
- 📚 **知识库管理** — 预置 9 篇宠物护理知识文档，支持 CRUD
- 📝 **内容生成** — AI 驱动的宠物科普文章生成
- 🔐 **JWT 认证** — 完整的注册/登录/Token刷新/登出体系
- 📡 **SSE 流式响应** — 打字机效果的消息流推送
- ⚡ **多 LLM 支持** — 通义千问 / DeepSeek / OpenAI 三选一热切换

## 🛠️ 技术栈

| 类别 | 技术 | 版本 |
|------|------|------|
| Web框架 | FastAPI (async) | 0.104+ |
| ASGI服务器 | Uvicorn[standard] | 0.24+ |
| AI Gateway | OpenAI SDK (兼容多Provider) | 1.6+ |
| RAG框架 | LangChain | 0.1+ |
| Agent框架 | LangGraph | 0.0.29+ |
| Embedding | BGE-M3 (多语言) | - |
| Reranker | BGE-Reranker-v2-M3 | - |
| 认证 | python-jose + passlib | - |
| 数据验证 | Pydantic v2 | 2.5+ |
| 前端 | Streamlit | 1.30+ |
| 数据库 | SQLAlchemy 2.0 (async) + SQLite/PostgreSQL | - |
| 缓存 | Redis / Memory Fallback | - |

## 🏗️ 系统架构

```
┌─────────────────────────────────────────────────────────┐
│                    PetAI 系统架构                         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐     │
│  │ Streamlit │  │ FastAPI  │  │   AI 能力层       │     │
│  │  前端     │──│  后端    │──│                   │     │
│  │          │  │          │  │ LLM Gateway       │     │
│  │ - AI对话  │  │ - REST API│  │ RAG Pipeline      │     │
│  │ - 健康自检│  │ - JWT认证 │  │ Health Agent      │     │
│  │ - 知识库  │  │ - 限流    │  │ Content Gen       │     │
│  └──────────┘  └──────────┘  └──────────────────┘     │
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │                RAG 管线 (三级检索)                  │  │
│  │                                                   │  │
│  │  Query → HyDE → [Vector + BM25] → RRF → Rerank   │  │
│  │                                                   │  │
│  │  第一级: 召回 → 第二级: 精排 → 第三级: 融合        │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

## 🚀 快速开始

### 前提条件
- Python 3.10+
- (可选) PostgreSQL 15+ 与 Redis 7+

### 1. 克隆项目
```bash
cd PetAI
```

### 2. 配置环境变量
```bash
cp .env.example .env
# 编辑 .env，填入你的 API Key
```

### 3. 安装依赖
```bash
pip install -r requirements.txt
```

### 4. 初始化知识库
```bash
python scripts/init_knowledge_base.py
```

### 5. 启动后端
```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

访问 http://localhost:8000/docs 查看 Swagger API 文档。

### 6. 启动前端（可选）
```bash
streamlit run frontend/app.py
```

## 📡 API 接口文档

### 认证模块
```bash
# 注册
curl -X POST http://localhost:8000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"demo","email":"demo@test.com","password":"Demo1234"}'

# 登录
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"demo","password":"Demo1234"}'
```

### AI 对话
```bash
# 同步对话
curl -X POST http://localhost:8000/api/v1/chat/completion \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"message":"我的猫最近呕吐怎么办？","options":{"use_rag":true,"search_mode":"hybrid"}}'

# 流式对话
curl -N http://localhost:8000/api/v1/chat/stream?message=猫咪呕吐怎么办 \
  -H "Authorization: Bearer <TOKEN>"
```

### 健康自检
```bash
curl -X POST http://localhost:8000/api/v1/health/check-symptoms \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"pet_info":{"type":"cat","name":"咪咪"},"symptoms":[{"symptom":"vomiting","severity":"moderate","duration":"2 days"}]}'
```

### 知识库
```bash
# 上传文档
curl -X POST http://localhost:8000/api/v1/knowledge/documents \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"title":"测试文档","content":"猫咪需要高质量蛋白质..."}'

# 获取统计
curl http://localhost:8000/api/v1/knowledge/stats \
  -H "Authorization: Bearer <TOKEN>"
```

## 🤖 AI 能力说明

### RAG 检索架构
1. **HyDE** — LLM 生成假设性回答文档，缩小 Query-Document 语义鸿沟
2. **Vector Search** — BGE-M3 Embedding + 余弦相似度检索 (Top-10)
3. **BM25 Keyword** — jieba 分词 + PostgreSQL tsvector 全文检索 (Top-10)
4. **RRF Fusion** — 倒数排名融合：`score = Σ 1/(60 + rank_i)`
5. **BGE Reranker** — Cross-Encoder 重排序，输出最终 Top-3~5

### Prompt 策略
- **System Prompt** — 专业宠物顾问人设，结构化回答
- **Few-shot Examples** — 3 对高质量问答示例
- **HyDE Template** — 200-400字假设性文档生成
- **Summarize Template** — 对话历史摘要压缩

### 模型对比
| 模型 | 推荐场景 | 优势 |
|------|---------|------|
| qwen-plus | 默认 | 免费额度，中文优秀 |
| qwen-max | 复杂推理 | 强推理能力 |
| deepseek-chat | 高性价比 | 价格低，能力均衡 |
| gpt-3.5-turbo | 国际场景 | 生态成熟 |

## 📊 性能指标

| 指标 | 目标值 |
|------|--------|
| 端到端延迟 | < 2s (同步), < 3s (RAG) |
| RAG 检索延迟 | < 500ms |
| 并发 QPS | > 10 |
| 知识库 Recall@5 | > 0.8 |

## 🧪 运行测试

```bash
# 运行所有测试
pytest tests/ -v

# 运行特定模块测试
pytest tests/test_auth_api.py -v
pytest tests/test_rag_pipeline.py -v
pytest tests/test_health_agent.py -v

# 覆盖率报告
pytest tests/ --cov=app --cov-report=html
```

## 📁 项目结构

```
PetAI/
├── app/
│   ├── main.py              # FastAPI 入口
│   ├── config.py             # 配置管理
│   ├── models/               # SQLAlchemy 模型
│   ├── schemas/              # Pydantic v2 Schema
│   ├── services/             # 核心服务层
│   │   ├── llm_service.py    # LLM 统一网关
│   │   ├── rag_pipeline.py   # RAG 检索管线
│   │   ├── chat_service.py   # AI 对话逻辑
│   │   ├── health_agent/     # 健康自检 Agent
│   │   ├── knowledge_service.py
│   │   ├── content_service.py
│   │   └── auth_service.py
│   ├── api/v1/               # REST API 路由
│   ├── core/                 # 基础设施
│   └── utils/                # 工具函数
├── prompts/                  # Prompt 模板
├── knowledge_base/           # 预置知识库 (9篇)
├── frontend/                 # Streamlit 前端
├── tests/                    # 测试
├── scripts/                  # 运维脚本
└── README.md
```

## 🔄 部署指南 (Docker)

```bash
# 构建镜像
docker build -t petai:latest .

# 运行
docker run -p 8000:8000 --env-file .env petai:latest
```

## 📝 Roadmap

- [x] JWT 认证系统
- [x] AI 对话 (同步 + 流式)
- [x] RAG 三级检索管线
- [x] HyDE 假设文档生成
- [x] Health Check Agent
- [x] 知识库管理
- [x] Streamlit 前端
- [ ] PostgreSQL + PGVector 完整集成
- [ ] Redis 限流与缓存
- [ ] 会话持久化
- [ ] 用户仪表盘
- [ ] Docker Compose 一键部署

## 📄 License

MIT
