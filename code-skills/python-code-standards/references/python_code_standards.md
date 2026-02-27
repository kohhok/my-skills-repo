# Python Team Coding Standards (Reference)

Source: `doc/dev_python代码规范.md` (copied on 2026-02-26)

## Table of Contents
- 1. 前言
- 2. 项目目录结构规范
- 3. 命名规范
- 4. 代码格式规范
- 5. 语法与最佳实践
- 6. 注释规范
- 7. 错误处理规范
- 8. 性能与资源优化
- 9. 工程化规范
- 10. 规范落地工具链
- 11. 规范推广与维护
- 11. 附录
- 补充资料：宽泛问题回答与快速检索
- 补充资料：响应模板示例
- 补充资料：维护说明

---

## 1. 前言

### 1.1 规范目的
- 统一团队 Python 编码风格，降低跨成员协作的理解成本
- 提升代码可读性、可维护性和可复用性，减少潜在 Bug
- 建立标准化的工程化流程，适配团队规模化开发与长期维护
- 符合 Python 社区通用规范（PEP 8），降低新人学习成本

### 1.2 适用范围
- Web 应用（Django/FastAPI/Flask）
- 数据分析 / 机器学习项目
- 通用工具库 / 脚本
- 后端服务 / 中间件

### 1.3 参考标准
- PEP 8、PEP 257
- Google Python Style Guide、Black 默认规范
- PEP 484（Type Hints）

### 1.4 规范原则
- 可读性优先
- 一致性
- 简洁不冗余
- 安全性
- 可维护性

## 2. 项目目录结构规范

### 2.1 通用目录结构（基础模板）

```
project-name/
├── .gitignore
├── pyproject.toml
├── requirements/
│   ├── base.txt
│   ├── dev.txt
│   └── prod.txt
├── src/
│   ├── project_core/
│   │   ├── __init__.py
│   │   ├── config/
│   │   │   ├── __init__.py
│   │   │   ├── settings.py
│   │   │   └── env.py
│   │   ├── utils/
│   │   │   ├── __init__.py
│   │   │   ├── date_utils.py
│   │   │   └── validate_utils.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   └── user_model.py
│   │   └── services/
│   │       ├── __init__.py
│   │       └── user_service.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   └── test_services/
│       └── test_user_service.py
├── docs/
├── scripts/
│   ├── deploy.sh
│   └── init_db.py
└── README.md
```

### 2.2 不同类型项目扩展

| 项目类型 | 扩展目录 / 文件 | 说明 |
| --- | --- | --- |
| Web（FastAPI） | src/project_core/api/ | 接口路由模块 |
| Web（Django） | src/project_core/urls.py、views.py | Django 标准模块 |
| 数据分析 | src/project_core/data/ | 数据输入 / 输出模块 |
| 机器学习 | src/project_core/models/ml/ | 模型训练 / 推理模块 |

### 2.3 目录命名规则
- 目录名：小写 + 下划线（snake_case）
- 禁止中文、特殊字符（除 -/_）、空格、过长名称（<= 15 字符）
- 核心包名避免与标准库 / 第三方库重名

## 3. 命名规范

### 3.1 命名风格对照表

| 元素类型 | 命名风格 | 示例 | 错误示例 |
| --- | --- | --- | --- |
| 普通变量 | snake_case | user_name | username、UserName |
| 常量 | 全大写 + 下划线 | MAX_RETRY_TIMES | maxRetryTimes、Max_Retry |
| 函数 / 方法 | snake_case | get_user_info() | GetUserInfo()、calculateTotal() |
| 类 / 异常 | PascalCase | User、DataValidationError | user、order_service |
| 模块 / 包 | 小写 + 下划线 | date_utils.py | DateUtils.py、userService |
| 文件名 | snake_case | user_model.py | UserModel.py、dataProcessor.py |
| 私有成员 | 前置单下划线 | _private_method() | __private、privateVar |
| 类型别名 | PascalCase + Type | UserIdType = int | user_id_type、UserDict |

### 3.2 特殊命名规则
- 布尔变量使用 is_/has_/can_/should_
- 临时变量仅允许 i/j/k 或 tmp
- 禁止与关键字冲突（必要时加后缀）

## 4. 代码格式规范

### 4.1 缩进
- 统一使用 4 个空格
- 禁止 Tab

```python
# 正确
def add(a, b):
    sum_val = a + b
    return sum_val

# 错误（2个空格或Tab）
def add(a, b):
  sum_val = a + b
  return sum_val
```

### 4.2 行长度
- 单行 <= 88 字符（Black 默认）
- 特殊场景可放宽至 120

```python
# 正确
result = calculate_data(
    param1,
    param2,
    param3,
    param4
)

# 错误（单行过长）
result = calculate_data(param1, param2, param3, param4, param5, param6, param7, param8)
```

### 4.3 空格使用规则

#### 4.3.1 运算符两侧
- 二元运算符两侧加空格
- 一元运算符无空格

```python
# 正确
a = 1 + 2
b = -a
c = 3 * (4 + 5)

def func(x=10, y=20):
    return x * y

# 错误
a=1+2
b = - a
c = 3*(4+5)

def func(x = 10, y = 20):
    return x*y
```

#### 4.3.2 括号 / 逗号周围
- 括号内侧无空格
- 逗号后加空格
- 字典冒号后加空格

```python
# 正确
if (a > b):
    pass

arr = [1, 2, 3, 4]
obj = {"name": "张三", "age": 20}

# 错误
if ( a > b ):
    pass

arr = [1,2,3,4]
obj = {"name":"张三", "age" :20}
```

### 4.4 换行与空行

#### 4.4.1 换行规则
- 结构语句后必须换行
- 多行参数，左括号后换行，右括号单独换行

```python
# 正确
def long_function_name(
    param1,
    param2,
    param3
):
    return param1 + param2 + param3

if a > 0:
    print(a)
else:
    print(0)

# 错误
def long_function_name(param1, param2, param3): return param1 + param2 + param3
if a > 0: print(a)
```

#### 4.4.2 空行规则
- import 与代码之间空 1 行
- 函数 / 类之间空 2 行
- 逻辑块之间空 1 行

### 4.5 分号与行连接
- 禁止使用分号结束单行代码
- 行连接优先用括号，避免反斜杠

```python
# 正确
total = (
    num1 + num2 + num3
    + num4 + num5
)

# 错误
total = num1 + num2 + num3 + \
    num4 + num5
a = 1; b = 2; c = 3
```

## 5. 语法与最佳实践

### 5.1 变量与数据类型
- 变量优先显式类型注解
- 禁止链式赋值（除解包）

```python
# 正确
user_id: int = 1001
user_name: str = "张三"
a, b, c = 1, 2, 3

# 错误
user_id, user_name = 1001, "张三"
a = b = c = 0
```

- 字符串优先 f-string
- 多行字符串用三引号

```python
# 正确
name = "张三"
age = 20
info = f"姓名：{name}，年龄：{age}"

long_str = """
这是一段多行字符串
无需使用+拼接
"""
```

- 数据结构优先推导式/生成器

```python
nums = [1, 2, 3, 4]
square_nums = [x**2 for x in nums if x % 2 == 0]
user_dict = {"id": 1, "name": "张三"}
for k, v in user_dict.items():
    print(f"{k}: {v}")
```

### 5.2 条件判断与循环
- 判断 None 使用 is
- 多条件判断优先使用 in
- 循环优先使用 for + enumerate/zip

```python
if a is None:
    pass

valid_types = ["add", "edit", "delete"]
if type in valid_types:
    pass
```

### 5.3 函数规范
- 单一职责、行数 <= 50
- 默认参数禁止可变对象
- 参数/返回值必须类型注解

```python
def add_items(items: list | None, new_item: object) -> list:
    if items is None:
        items = []
    items.append(new_item)
    return items
```

### 5.4 类规范
- 单一职责
- __init__ 仅做属性赋值
- 私有属性用 _ 前缀

### 5.5 导入规范
- 标准库 -> 第三方 -> 本地库
- 禁止通配符导入

```
python
import os
import sys

import requests

from src.project_core.utils import date_utils
```

## 6. 注释规范

### 6.1 基本原则
- 注释需准确简洁
- 与代码同步更新
- 仅对复杂逻辑注释
- 注释语言统一中文（如需要可双语）

### 6.2 单行注释
- `# 注释内容`
- 优先单独一行

### 6.3 文档字符串（Docstring）
- Google 风格
- 包含功能描述、参数、返回值、异常、示例

### 6.4 特殊注释
- TODO / FIXME / NOTE

## 7. 错误处理规范

### 7.1 异常捕获
- 禁止裸 except
- 必须处理异常
- 优先 try-except-else-finally

### 7.2 边界检查
- 入参/返回值必须校验
- None 判断优先 is None

### 7.3 自定义异常
- 统一异常体系
- 异常名以 Error 结尾

## 8. 性能与资源优化
- 避免循环内频繁 IO
- 大数据使用生成器
- 及时释放大对象
- 连接池/超时

## 9. 工程化规范

### 9.1 依赖管理
- requirements 分层
- 生产依赖锁定
- 优先 pyproject.toml

### 9.2 配置管理
- 禁止硬编码配置
- 环境变量优先级最高

### 9.3 日志规范
- 使用 logging
- 分级输出

### 9.4 测试规范
- pytest 优先
- 覆盖率 >= 80%

## 10. 规范落地工具链

### 10.1 代码格式化
- black (line-length 88)

### 10.2 代码检查
- flake8 / pylint / isort

### 10.3 CI/CD 集成
- 在 CI 中校验 black/isort/flake8/pylint

## 11. 规范推广与维护
- 培训 -> 试点 -> 推广 -> 强制
- 季度评审
- 违规分级处理

## 11. 附录

### 11.1 常用工具配置示例
(见原文 pyproject.toml 示例)

### 11.2 违规案例对比表
- 变量命名
- 函数默认值
- 异常捕获
- 字符串拼接
- 导入方式

---

# 补充资料：宽泛问题回答与快速检索

## 规范概述（适配宽泛问题回答）
本规范以 PEP 8 为核心基准，结合 Google 风格指南与团队规模化开发需求，覆盖项目目录结构、命名、代码格式、语法最佳实践、注释、错误处理、工程化等全维度规则。核心目标是统一编码风格、提升可读性与可维护性，通过 black/flake8 等工具链 + CI/CD 强制落地，适配 Web 应用、数据分析、机器学习等各类 Python 项目。

**示例宽泛问题回答**
问：Python 团队开发规范有哪些？
答：Python 团队开发规范包含 11 大核心模块：1）前言（规范目的 / 适用范围等）；2）目录结构（通用骨架 + 不同项目扩展）；3）命名（变量 / 函数 / 类等语义化命名规则）；4）代码格式（缩进 / 行长度 / 空格等）；5）语法最佳实践（类型注解 / 条件判断 / 函数 / 类等）；6）注释（单行注释 / 文档字符串 / 特殊注释）；7）错误处理（异常捕获 / 边界检查 / 自定义异常）；8）性能优化（循环 / 内存 / IO）；9）工程化（依赖 / 配置 / 日志 / 测试）；10）工具链（black/flake8/CI 集成）；11）规范推广与维护。请问你想重点了解哪一模块的规则、示例或禁止项？

## 快速检索指南（Keyword Map 可视化）

| 关键词 / 场景 | 对应章节 | 核心内容 |
| --- | --- | --- |
| 目的 / 适用范围 / 规范原则 | 1 | 可读性优先、团队一致性、安全性 |
| 项目结构 / requirements | 2 | src/tests 目录、依赖分层、pyproject 配置 |
| 变量 / 函数 / 类 / 文件名命名 | 3 | snake_case/PascalCase、语义化、布尔前缀 |
| 缩进 / 行长度 / 空格 / 换行 | 4 | 4 空格缩进、88 字符行长度、空格规则 |
| 类型注解 / 函数 / 类 / 导入 | 5 | 类型注解、函数单一职责、绝对导入 |
| Docstring/TODO/ 注释 | 6 | Google 风格文档字符串、特殊注释格式 |
| try-except / 自定义异常 | 7 | 禁止裸 except、边界检查、异常继承 |
| 循环 / 内存 / IO 优化 | 8 | 生成器、with 语句、连接池 |
| 依赖 / 配置 / 日志 / 测试 | 9 | 分层依赖、环境变量配置、pytest 测试 |
| black/flake8/CI | 10 | 自动格式化、CI 集成检查 |
| 规范推广 / 违规处理 | 11 | 落地流程、违规分级处理 |

# 补充资料：响应模板示例

问题：Python 函数参数默认值怎么设置才符合规范？
回答：
规则：
- ✅ 函数默认值禁止使用可变对象（列表 / 字典等），需用 None 替代后在内部初始化
- ✅ 参数默认值=两侧无空格
- ✅ 必须为参数添加类型注解（复杂项目）

示例：
```
python
from typing import Optional, List

def add_items(items: Optional[List[int]] = None, new_item: int) -> List[int]:
    if items is None:
        items = []
    items.append(new_item)
    return items
```

禁止项：
- ❌ 使用可变对象作为默认值：`def add_items(items: list = [], new_item: int):`
- ❌ 默认值=两侧加空格：`def func(x = 10):`
- ❌ 无类型注解：`def add_items(items=None, new_item):`

# 补充资料：维护说明

- 核心规范维护：所有规范性内容统一更新至 `references/python_code_standards.md`，`SKILL.md` 仅维护路由 / 模板规则。
- 章节稳定性：保持 11 个核心章节标题不变，确保 Keyword Map 检索准确。
- 扩展规则：新增规范内容时，优先扩展对应章节，若新增章节需同步更新 Keyword Map。
- 工具配置更新：Python 版本 / 工具（如 black）升级后，同步更新 pyproject.toml 示例。
- 违规案例补充：收集团队实际违规案例，定期更新附录对比表。

# 规范更新记录

| 日期 | 版本 | 变更内容 | 负责人 |
| --- | --- | --- | --- |
| 2026-02-26 | 1.0.0 | 初版整理与落地 | TODO |

# 团队定制项（简版）

- TODO: 补充项目级约束（Python 版本、运行环境、容器化要求）
- TODO: 补充框架专项规范（Django/FastAPI/Flask）
- TODO: 补充数据/ML 规范（数据版本、实验追踪、模型管理）

---

# 示例问答（简版）

## 示例1：Python 命名规范怎么写？

**规则**
- **变量/函数/文件名**使用 snake_case
- **类/异常**使用 PascalCase
- **常量**全大写+下划线

**示例**
```python
MAX_RETRY_TIMES = 3

class UserService:
    def get_user_info(self, user_id: int) -> dict:
        return {"id": user_id}
```

**禁止项**
- 小驼峰/大驼峰混用在变量或函数名中
- 使用拼音或无意义缩写

## 示例2：函数默认参数有什么要求？

**规则**
- 默认参数**禁止使用可变对象**
- 使用 `None` 作为哨兵值并在函数内初始化

**示例**
```
python
def add_items(items: list | None, new_item: object) -> list:
    if items is None:
        items = []
    items.append(new_item)
    return items
```

**禁止项**
- `def add_items(items=[]):` 这类可变默认值

## 示例3：异常捕获有哪些规范？

**规则**
- **禁止裸 except**，必须指定具体异常
- 捕获后必须处理（日志/提示/回滚）

**示例**
```
python
import logging

logger = logging.getLogger(__name__)

def read_file(path: str) -> str:
    try:
        with open(path, "r", encoding="utf-8") as f:
            return f.read()
    except FileNotFoundError:
        logger.error("file not found: %s", path)
        raise
```

**禁止项**
- 空 except 块或吞掉异常
