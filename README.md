# 多 Agent 临床辅助决策系统

> ⚠️ **免责声明**：本项目是科研与教学演示原型，**不是医疗器械**，其输出不得用于真实临床诊断、治疗或处方决策。请勿直接输入真实患者身份信息（PHI）；如涉及 PHI，请先脱敏并遵守适用的隐私与合规法规。

基于 **LangGraph + FastAPI** 的多 Agent 临床决策支持原型。5 个协作 Agent 把自由文本病历依次转换为结构化患者信息、鉴别诊断、治疗方案、ICD-10/DRG 编码和合规审计结果，并通过 REST API 对外提供服务。

## 系统架构

```mermaid
flowchart LR
    API["POST /api/v1/clinical/analyze"] --> I["Intake Agent"]
    I --> D["Diagnosis Agent"]
    D -->|needs_more_info| I
    D --> T["Treatment Agent"]
    T --> C["Coding Agent"]
    C --> A["Audit Agent"]
```

- **编排**：LangGraph `StateGraph`，所有节点共享一个 Pydantic State（`ClinicalState`）。
- **Agent**：每个节点 = 系统提示词 + `ChatOpenAI` 调用 + JSON 解析，读取所需字段并写回结果字段。
- **服务层**：ICD-10 查询、药物相互作用、HIPAA/PHI 检测、GraphRAG、FHIR 转换等确定性逻辑（当前为内置演示数据）。
- **接口**：FastAPI 路由位于 `python/src/api/routes.py`。

### Agent 职责

| Agent | 读取 | 产出 | 职责 |
|------|------|------|------|
| Intake | `raw_input` | `patient_info` | 将病历叙述结构化为 `PatientInfo` |
| Diagnosis | `patient_info` | `diagnosis`、`needs_more_info` | 生成带证据与置信度的鉴别诊断 |
| Treatment | `patient_info`、`diagnosis` | `treatment_plan` | 生成治疗方案与药物交互提示 |
| Coding | `diagnosis`、`treatment_plan` | `coding_result` | 分配 ICD-10 编码与 DRG 分组 |
| Audit | 前序全部结果 | `audit_result` | PHI 扫描、脱敏标记与合规检查报告 |

## 技术栈

- **编排 / LLM**：LangGraph、LangChain Core、langchain-openai（默认模型 `gpt-4o-mini`）
- **API**：FastAPI + Uvicorn
- **数据模型**：Pydantic v2、pydantic-settings
- **日志**：structlog
- **测试**：pytest

## 项目结构

```text
.
├── .github/workflows/ci.yml    # CI：安装依赖并运行测试
├── LICENSE
├── README.md
└── python/
    ├── src/
    │   ├── agents/             # 5 个 Agent 节点
    │   ├── api/                # FastAPI 应用与路由
    │   ├── config/             # 环境变量配置
    │   ├── graph/              # LangGraph 状态与流水线编排
    │   ├── models/             # 领域模型（患者、诊断、治疗、审计）
    │   └── services/           # ICD-10、DDI、HIPAA、GraphRAG、FHIR 服务
    ├── tests/                  # 服务层单元测试
    ├── data/                   # 合成示例病例
    ├── .env.example
    ├── Dockerfile
    ├── docker-compose.yml
    └── requirements.txt
```

## 快速开始（本地）

要求 Python 3.11+。

```bash
git clone https://github.com/<你的用户名>/medical_multi_agent_system.git
cd medical_multi_agent_system/python

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
cp .env.example .env
# 编辑 .env，填入 OPENAI_API_KEY 等配置

uvicorn src.api.main:app --reload --port 8000
```

请从 `python/` 目录启动（`src` 为包根目录）。启动后访问：

- Swagger UI：<http://localhost:8000/docs>
- ReDoc：<http://localhost:8000/redoc>
- 健康检查：<http://localhost:8000/health>

## Docker 启动

```bash
cd python
cp .env.example .env
# 编辑 .env 填入 OPENAI_API_KEY

docker compose up --build
```

服务将监听 <http://localhost:8000>。

## 配置项

全部通过环境变量或 `python/.env` 配置，见 `python/.env.example`：

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `OPENAI_API_KEY` | OpenAI API Key | 空 |
| `OPENAI_MODEL` | 使用的模型 | `gpt-4o-mini` |
| `LOG_LEVEL` | 日志级别 | `INFO` |
| `APP_HOST` / `APP_PORT` | 应用监听地址 | `0.0.0.0` / `8000` |
| `POSTGRES_*` / `NEO4J_*` / `REDIS_*` / `FHIR_SERVER_URL` | 后续扩展预留 | 见 `.env.example` |

## API

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/v1/clinical/analyze` | 运行完整 5-Agent 流水线 |
| POST | `/api/v1/clinical/icd10/search` | 按文本搜索 ICD-10 编码 |
| GET | `/api/v1/clinical/icd10/{code}` | 查询指定 ICD-10 编码及 DRG |
| POST | `/api/v1/clinical/ddi/check` | 检查药物相互作用 |
| GET | `/health` | 健康检查 |

示例请求：

```bash
curl -X POST http://localhost:8000/api/v1/clinical/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "patient_description": "45-year-old male with fever and productive cough for 3 days. History of type 2 diabetes. Current medications: metformin 500mg BID. Allergies: penicillin.",
    "thread_id": "demo-001"
  }'
```

## 测试

```bash
cd python
python -m pytest tests/ -v
```

## 当前限制（Known Limitations）

- 属于研究原型，诊断/治疗/编码均由 LLM 直接生成，**未经过真实临床验证**。
- GraphRAG、药物相互作用、ICD-10 等服务已实现但尚未强制接入 Agent 决策链路，当前多为演示数据。
- 审计 Agent 的 PHI 检测基于启发式正则，不能替代真正的 HIPAA/隐私合规审查。
- Checkpoint 使用内存 `MemorySaver`，服务重启后状态丢失；`thread_id` 默认为 `"default"`，生产使用前应改为按病例/会话生成。
- 流水线中 `needs_more_info` 分支目前只是演示用途，尚未实现补充信息交互；生产使用需加入人类复核与状态持久化。
- 未实现认证、授权、速率限制与不可篡改审计存储。

## License

本项目采用 [MIT License](LICENSE)。
