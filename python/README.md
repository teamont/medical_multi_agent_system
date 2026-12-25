# Python 版 — 多 Agent 临床辅助决策系统

> ⚠️ 研究与教学演示原型，非医疗器械，输出不得用于真实临床诊断或治疗决策。

基于 **LangGraph + FastAPI + GraphRAG + PostgreSQL** 构建（GraphRAG / PostgreSQL 等目前为预留扩展，详见根目录 [README](../README.md#当前限制known-limitations)）。

## 快速开始

请在 `python/` 目录下执行：

```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 配置环境变量
cp .env.example .env
# 编辑 .env 填入你的 OpenAI API Key

# 3. 启动服务
uvicorn src.api.main:app --reload --port 8000

# 4. 打开 Swagger 文档
# http://localhost:8000/docs
```

## Docker 启动

```bash
cp .env.example .env
# 编辑 .env 填入你的 OpenAI API Key
docker compose up -d --build
```

## API 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/v1/clinical/analyze` | 运行完整 5-Agent Pipeline |
| POST | `/api/v1/clinical/icd10/search` | 搜索 ICD-10 编码 |
| GET  | `/api/v1/clinical/icd10/{code}` | 查询特定 ICD-10 编码 |
| POST | `/api/v1/clinical/ddi/check` | 药物交互检查 |
| GET  | `/health` | 健康检查 |

## 运行测试

```bash
pytest tests/ -v
```
