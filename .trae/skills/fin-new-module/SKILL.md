---
name: "fin-new-module"
description: "Scaffolds a new business test module (api/db/step/flow/testcase/data yaml + marker) per this repo's five-layer isomorphic conventions. Invoke when user adds a new business or API test module."
---

# fin-new-module 新增业务模块脚手架

为本仓库新增一个业务测试模块（如"结算"、"账单"、"对账"）时，严格按以下五层同构约定生成代码。参照标准实现：`order` 模块。

## 前置确认

生成前必须先向用户确认（缺一项就问）：

1. **模块英文名**（snake_case，用于目录/文件/变量名，如 `settlement`）
2. **模块中文名**（用于 marker 描述、日志、断言消息）
3. **接口清单**：每个接口的 URL、HTTP 方法、请求体样例、业务语义
4. **业务链路顺序**：接口之间是否有生命周期先后依赖（决定 Flow 阶段划分）
5. **落库表**：需要校验哪些表、哪些状态字段（无则 DB 层可省略）

## 生成清单（按顺序）

| # | 路径 | 说明 |
|---|------|------|
| 1 | `api/{module}/{module}_api.py` | 薄封装，仅 HTTP 调用 |
| 2 | `db/biz/{module}_db.py` | 仅落库校验时创建 |
| 3 | `steps/{module}/{module}_step.py` | 原子步骤 = API 调用 + code 断言 |
| 4 | `flows/{module}/{module}_flow.py` | 链路编排、幂等推进、DB 断言 |
| 5 | `testcases/{module}/test_{module}.py` | 每用例 3 行 |
| 6 | `data/{env_name}/{module}/*.yaml` | 请求体模板，按环境隔离（先建 `data/test/`） |
| 7 | `pytest.ini` | `markers` 段追加 `{stage}: {中文说明}` |

## 命名约定

- 类名 PascalCase：`{Module}Api` / `{Module}DB` / `{Module}Step` / `{Module}Flow`
- 方法名 snake_case，Flow 阶段方法名与 marker 名、yaml 文件名保持一致（如 `submit()` ↔ `@pytest.mark.submit` ↔ `submit.yaml`）
- Python 3.12+ 语法（`dict | None`）

## 各层模板

### 1. API 层（禁止断言、禁止读配置）

```python
from api.base_api import BaseApi


class {Module}Api(BaseApi):
    def {action}(self, req_body: dict) -> dict:
        """
        {接口中文说明}接口
        注意：与 {other_action} 共用同一 URL 时，通过请求体区分业务语义
        :param req_body: 请求体字典
        :return: 接口原始响应dict
        """
        return self.http.post("{url}", json=req_body)
```

### 2. DB 层（禁止在 Flow 里裸写 SQL，查询方法统一放这里）

```python
from db.base_db import BaseDB


class {Module}DB(BaseDB):
    def query_by_xxx(self, xxx: str) -> dict | None:
        """
        根据{业务键}查询单条{模块}记录
        :return: 记录字典，无数据返回None
        """
        sql = """
            SELECT *
            FROM {table} WHERE {col} = %s
        """
        return self.db.query_one(sql, args=[xxx])
```

### 3. Step 层（禁止读 yaml；每个方法固定"调 API + 断言 code"）

```python
from api.{module}.{module}_api import {Module}Api
from utils.assert_util import equal


class {Module}Step:
    def __init__(self, {module}_api: {Module}Api):
        """
        {模块中文名}原子步骤
        :param {module}_api: {Module}Api实例
        """
        self.{module}_api = {module}_api

    def {action}(self, req_body: dict) -> dict:
        """
        原子步骤：{动作中文}
        内置硬性断言，失败终止流程
        """
        resp = self.{module}_api.{action}(req_body)
        equal(resp["code"], 200, "{动作中文}：业务code不等于200")
        return resp
```

### 4. Flow 层（核心模式：幂等推进 + 深拷贝模板 + 动态注入 + DB 断言）

```python
import copy
import logging
from typing import Optional

from api.{module}.{module}_api import {Module}Api
from db.biz.{module}_db import {Module}DB
from steps.{module}.{module}_step import {Module}Step
from utils.assert_util import equal, is_not_empty
from utils.common_util import get_project_root
from utils.generator_util import generate_bl_no, generate_unique_id
from utils.yaml_util import read_yaml


class {Module}Flow:
    """{模块中文名}链路编排器，按阶段顺序推进生命周期。

    每个阶段方法自动执行其前置阶段（幂等：已执行过则直接返回），
    用例可按需调用任意阶段，无需手写前置链路。
    """

    def __init__(self, api_factory, db_factory, env_config: dict):
        """
        :param api_factory: pytest fixture，提供 {Module}Api 实例
        :param db_factory: pytest fixture，提供 {Module}DB 实例
        :param env_config: pytest fixture，包含 env_name 等环境信息
        """
        self.{module}_api: {Module}Api = api_factory.get_api({Module}Api)
        self.{module}_db: {Module}DB = db_factory.get_db({Module}DB)
        self.{module}_step = {Module}Step(self.{module}_api)
        self.env_name: str = env_config.get("env_name", "test")

        # 链路状态：随阶段推进逐步填充，供后续阶段与用例复用
        self.xxx_no: Optional[str] = None
        self.xxx_id: Optional[int] = None

        # 阶段执行标记（幂等控制），每阶段一个
        self._{stage1}_done = False
        self._{stage2}_done = False

    # ---------- 数据加载辅助 ----------
    def _load_yaml(self, filename: str) -> dict:
        """读取当前环境 yaml 数据，必须深拷贝返回，防止模板被污染"""
        data_path = get_project_root() / f"data/{self.env_name}/{module}/{filename}"
        return copy.deepcopy(read_yaml(data_path))

    # ---------- 阶段1 ----------
    def {stage1}(self) -> dict:
        """{阶段1中文}。已执行过则跳过。"""
        if self._{stage1}_done:
            return {}

        body = self._load_yaml("{stage1}.yaml")
        # 动态字段注入：模板中置 null 的字段在此生成或查库回填
        if body["xxx_no"] is None:
            body["xxx_no"] = generate_bl_no(prefix="smoke")
        self.xxx_no = body["xxx_no"]

        resp = self.{module}_step.{action1}(body)

        record = self.{module}_db.query_by_xxx(self.xxx_no)
        is_not_empty(record, f"数据库未查询到：{self.xxx_no}")
        self.xxx_id = record["xxx_id"]
        equal(record["status"], 1, "{阶段1中文}：状态不一致")
        logging.info("{阶段1中文}成功")

        self._{stage1}_done = True
        return resp

    # ---------- 阶段2（首行必须调用前置阶段） ----------
    def {stage2}(self) -> dict:
        """{阶段2中文}，自动执行前置。已执行过则跳过。"""
        self.{stage1}()
        if self._{stage2}_done:
            return {}

        logging.info("{阶段1中文}完成，开始{阶段2中文}")
        body = self._load_yaml("{stage2}.yaml")
        body["xxx_id"] = self.xxx_id   # 查库回填的前置状态注入模板

        resp = self.{module}_step.{action2}(body)

        record = self.{module}_db.query_by_xxx(self.xxx_no)
        equal(record["status"], 2, "{阶段2中文}：状态不一致")
        logging.info("{阶段2中文}成功")

        self._{stage2}_done = True
        return resp
```

要点：
- 阶段方法结构固定：**调前置 → 幂等检查 → 读 yaml 深拷贝 → 注入动态字段 → 调 Step → DB 断言 → 置 done 标记**
- 唯一单号用 `utils/generator_util` 的生成器（`generate_bl_no` / `generate_unique_id`），不够用就按同样风格在 generator_util 里新增，不要在 Flow 里手写拼接
- 请求/响应不要在 Flow 里打印日志，HttpClient 已全量记录（Authorization 自动脱敏）

### 5. Test 层（每用例 3 行：建 Flow、调一个阶段方法）

```python
import pytest

from flows.{module}.{module}_flow import {Module}Flow


@pytest.mark.{stage1}
def test_{stage1}(api_factory, db_factory, env_config):
    """{阶段1中文}"""
    flow = {Module}Flow(api_factory, db_factory, env_config)
    flow.{stage1}()


@pytest.mark.{stage2}
def test_{stage2}(api_factory, db_factory, env_config):
    """{阶段1中文} → {阶段2中文}"""
    flow = {Module}Flow(api_factory, db_factory, env_config)
    flow.{stage2}()
```

- fixture 固定签名 `(api_factory, db_factory, env_config)`（env_config 仅 Flow 需要时可省）
- docstring 用 `→` 描述该用例覆盖的完整链路

### 6. 数据 YAML 约定

- 路径：`data/{env_name}/{module}/{stage}.yaml`，内容 = 该接口的完整请求体模板
- **动态字段置 `null` 并写注释**说明生成方式，参照写法：

```yaml
xxx_no: # 不配置时，由 flows 中调用 utils/generator_util 动态生成；配置时长度不可超过32位
xxx_id: '' # 无需配置，由 Flow 查库回填
```

- 不要把非 test 环境的真实数据写入仓库；`data/test/` 下的模板也要脱敏（用测试主体）

### 7. pytest.ini marker 注册

```ini
markers =
    {stage1}: {阶段1中文}
    {stage2}: {阶段2中文}
```

追加到现有 `markers` 段末尾，保持缩进 4 空格。

## 验证步骤（生成后必须执行）

1. `pytest --collect-only testcases/{module}/` —— 确认用例可收集、无导入错误
2. `pytest -m {stage1}` —— 跑通首个阶段；失败时按日志定位（控制台实时日志已开）
3. 确认报告生成：`report/report.html`

## 禁止事项

- **不要改 `conftest.py`**：fixtures（env_config/api_factory/db_factory/login_token/auto_login/db_factory）全部 session 级全局复用，新模块无需注册任何 fixture
- 不要破坏分层：API 层禁止断言；Step 层禁止读 yaml；Flow 层禁止直接 import requests/http_client；TestCase 层禁止写业务逻辑
- 不要新建平行的工具类：断言用 `utils/assert_util`、yaml 用 `utils/yaml_util`、生成器用 `utils/generator_util`，遵循仓库"唯一实现约定"
- 不要提交真实环境配置（`env_test.yaml`）与真实账号数据
