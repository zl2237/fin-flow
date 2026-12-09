# Fin Flow

> 面向金融业务系统的 API 自动化测试框架 · pytest 驱动 · 多环境 · 数据库校验 · 链路编排

[![Python](https://img.shields.io/badge/Python-3.12+-blue.svg)](https://www.python.org/)
[![pytest](https://img.shields.io/badge/pytest-9.0.3-green.svg)](https://pytest.org/)
[![License](https://img.shields.io/badge/license-MIT-orange.svg)](LICENSE)

金融业务接口链路长、状态流转复杂、强依赖落库校验。本框架把「登录鉴权 → 接口调用 → 业务编排 → 数据校验」
串联成一套骨架，让用例代码只关心业务本身。

本仓库只有命令行版的 pytest 框架。可视化 Web 测试平台（FastAPI + Vue3）是另一个仓库 `fin-api-test`；
两边各自维护一份 HTTP 客户端、数据库客户端等基础代码，互不引用。

## Features

- **分层架构** — `Test → Flow → Step → API → HTTP/DB`，职责清晰
- **链路编排** — `OrderFlow` 封装完整业务链路，用例 3 行代码跑通全流程
- **多环境** — `config/env_*.yaml` 切换 test / pre / prod
- **Token 自动刷新** — 401 自动重登并刷新全局 Authorization
- **数据库校验** — 直接 MySQL 查询，校验落库状态
- **YAML 数据驱动** — 请求模板与测试数据分离

## Quick Start

```bash
# 1. 装依赖
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 2. 配置（两份模板都要复制成真实文件，真实文件已 gitignore）
cp config/env_demo.yaml config/env_test.yaml                         # base_url、mysql
cp data/test/auth/auth_data.example.yaml data/test/auth/auth_data.yaml   # 登录账号

# 3. 跑
python run.py              # 跑全部用例 1 轮
python run.py fee_add      # 只跑 fee_add 用例
python run.py fee_add 5    # 只跑 fee_add 用例 5 轮
pytest -m create           # 按 marker 过滤
pytest --collect-only -q   # 只收集用例，不发请求
```

环境由环境变量 `TEST_ENV` 决定（默认 `test`）：读 `config/env_{TEST_ENV}.yaml`，
登录账号按其中的 `env_name` 读 `data/{env_name}/auth/auth_data.yaml`。

`python run.py` 每一轮生成一份报告 `report/report_round{轮次}_{时间}.html` 和一份日志 `logs/run_round{轮次}_{时间}.log`；
直接用 `pytest` 跑时报告是 `report/report.html`。

## 五层约定

```
Test Cases (testcases/)      用例编排、断言、marker
     ↓
Order Flow (flows/)          链路编排、阶段幂等、DB 断言
     ↓
Business Steps (steps/)      原子步骤（API 调用 + code 断言）
     ↓
API Layer (api/)             HTTP 请求封装
     ↓
HTTP Client | MySQL Client   401 自动重登 | 落库校验
```

| 层 | 目录 | 做什么 | 不做什么 |
|---|---|---|---|
| Test | `testcases/` | 每个用例 3 行：建 Flow、调一个阶段方法 | 不写业务步骤 |
| Flow | `flows/` | 链路编排、阶段幂等推进、DB 断言 | 不裸写 SQL |
| Step | `steps/` | 每个方法固定「调 API + 断言 code」 | 不读 yaml |
| API | `api/` | HTTP 请求封装 | 不断言、不读配置 |
| 基础 | `utils/`、`db/` | HTTP 客户端、业务库客户端、对象工厂 | — |

`conftest.py` 里的 fixture（`env_config`、`api_factory`、`db_factory`、`login_token`、`auto_login`）都是 session 级、
全局复用，新模块不需要注册任何 fixture。新增业务模块的脚手架和各层模板见
[`.trae/skills/fin-new-module/SKILL.md`](.trae/skills/fin-new-module/SKILL.md)。新的 marker 要在 `pytest.ini` 里注册，
并加进 `run.py` 的 `_VALID_MARKERS`（`python run.py <marker>` 靠它校验）。

## Example

```python
# api/order/order_api.py
from api.base_api import BaseApi

class OrderApi(BaseApi):
    def create_order(self, body: dict):
        return self.http.post("/api/order/orderEntrust/orderAdd", json=body)
```

```python
# testcases/order/test_order.py
@pytest.mark.fee_add
def test_fee_add(api_factory, db_factory, env_config):
    """创建→分发→暂存→提交→生成子订单→录入费用"""
    flow = OrderFlow(api_factory, db_factory, env_config)
    flow.fee_add()   # 自动执行前置链路，幂等控制
```

## 数据 YAML

请求模板与测试数据放在 `data/{env_name}/` 下，Flow 层深拷贝模板后按需改字段。
仓库里现有的数据文件（`data/test/order/*.yaml`）是早期的业务示例，很久没有跟着系统更新，用之前先核对字段。

## 目录结构

```
fin-flow/
├── run.py               # 入口：按 marker / 轮次循环执行
├── pytest.ini           # marker 注册、报告参数
├── conftest.py          # session 级 fixture：环境配置、API / DB 工厂、登录
├── api/                 # API 层
├── steps/               # Step 层
├── flows/               # Flow 层
├── testcases/           # Test 层
├── data/                # 请求模板与测试数据（yaml）
├── config/              # 环境配置（env_demo.yaml 是模板）
├── db/                  # 业务库客户端与按域封装的查询
└── utils/               # HTTP 客户端、工厂、断言、日志等基础代码
```

## Tech Stack

[pytest](https://pytest.org/) 9.0 · [requests](https://docs.python-requests.org/) 2.33 ·
[PyMySQL](https://pymysql.readthedocs.io/) 1.1 · [PyYAML](https://pyyaml.org/) 6 ·
[pytest-html](https://pytest-html.readthedocs.io/) 4

## License

[MIT](LICENSE)
