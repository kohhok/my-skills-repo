1. 规范概述（适配宽泛问题回答）
   本规范以 PEP 8 为核心基准，结合 Google 风格指南与团队规模化开发需求，覆盖项目目录结构、命名、代码格式、语法最佳实践、注释、错误处理、工程化等全维度规则。核心目标是统一编码风格、提升可读性与可维护性，通过 black/flake8 等工具链 + CI/CD 强制落地，适配 Web 应用、数据分析、机器学习等各类 Python 项目。
   示例宽泛问题回答：
   问：Python 团队开发规范有哪些？
   答：Python 团队开发规范包含 11 大核心模块：1）前言（规范目的 / 适用范围等）；2）目录结构（通用骨架 + 不同项目扩展）；3）命名（变量 / 函数 / 类等语义化命名规则）；4）代码格式（缩进 / 行长度 / 空格等）；5）语法最佳实践（类型注解 / 条件判断 / 函数 / 类等）；6）注释（单行注释 / 文档字符串 / 特殊注释）；7）错误处理（异常捕获 / 边界检查 / 自定义异常）；8）性能优化（循环 / 内存 / IO）；9）工程化（依赖 / 配置 / 日志 / 测试）；10）工具链（black/flake8/CI 集成）；11）规范推广与维护。请问你想重点了解哪一模块的规则、示例或禁止项？
2. 核心章节规则 + 示例 + 禁止项（按 Keyword Map 分类）
   2.1 章节 1：前言 / 目的 / 适用范围 / 参考标准 / 规范原则
   规则
   ✅ 核心原则：可读性优先（代码写给人看）、团队内一致性、简洁不冗余、安全性、可维护性；
   ✅ 适用范围覆盖团队所有 Python 项目（Web / 数据分析 / 机器学习 / 工具库等）；
   ✅ 参考标准：PEP 8（编码）、PEP 257（文档字符串）、PEP 484（类型注解）、Google Python Style Guide。
   示例（无代码示例，场景示例）
   plaintext
# 合规场景
- 新入职成员按 PEP 8 学习编码风格，无需适配多套个人风格；
- 数据分析项目与 Web 项目共用一套目录结构规范，降低跨项目协作成本。
  禁止项
  ❌ 以 “个人习惯” 为由偏离团队统一规范；
  ❌ 仅参考非通用标准（如仅照搬某小众开源项目风格）；
  ❌ 忽略安全性（如硬编码密钥、无边界检查）。
  2.2 章节 2：目录结构 / 项目结构 /requirements/pyproject
  规则
  ✅ 项目根目录命名：小写 + 连字符（如 user-center/）；
  ✅ 核心代码放在 src/ 下，测试目录 tests/ 与 src/ 镜像；
  ✅ 依赖分层管理：requirements/base.txt（通用）、dev.txt（开发）、prod.txt（生产）；
  ✅ pyproject.toml 统一管理格式化 / 检查工具配置；
  ✅ 目录名：小写 + 下划线（snake_case）、≤15 字符、语义化，禁止与标准库重名。
  示例（项目目录结构）
  plaintext
  user-center/                  # 根目录（小写+连字符）
  ├── .gitignore                # 包含__pycache__、.env等
  ├── pyproject.toml            # black/flake8配置
  ├── requirements/
  │   ├── base.txt              # 基础依赖：fastapi、pymysql
  │   ├── dev.txt               # 开发依赖：pytest、black
  │   └── prod.txt              # 生产依赖：仅运行必需
  ├── src/
  │   └── user_core/            # 核心包（小写+下划线，不与标准库重名）
  │       ├── __init__.py
  │       ├── config/           # 配置模块
  │       └── api/              # FastAPI接口模块（Web项目扩展）
  ├── tests/                    # 与src镜像
  │   └── test_api/
  └── README.md
  禁止项
  ❌ 目录名用中文 / 空格 / 特殊字符（如 用户中心/、user center/）；
  ❌ 核心包命名与标准库冲突（如 os/、requests/）；
  ❌ 单一 requirements.txt 管理所有环境依赖；
  ❌ 核心代码直接放在根目录，不区分 src//tests/。
  2.3 章节 3：命名 / 变量 / 常量 / 函数 / 类 / 模块 / 文件名 / 私有 / 类型别名
  规则
  ✅ 普通变量 / 函数 / 模块：蛇形命名（snake_case）、语义化；
  ✅ 常量：全大写 + 下划线（如 MAX_RETRY_TIMES）；
  ✅ 类 / 异常：大驼峰（PascalCase），异常名以 Error 结尾；
  ✅ 私有成员：前置单下划线（_private_var）；
  ✅ 布尔变量：前缀 is_/has_/can_/should_；
  ✅ 类型别名：大驼峰 + Type 后缀（如 UserIdType = int）；
  ✅ 禁止拼音 / 无意义缩写（通用缩写 id/url 除外）。
  示例
  python
  运行
# 变量/常量
user_name: str = "张三"  # 普通变量（蛇形）
MAX_RETRY_TIMES = 3      # 常量（全大写+下划线）
is_vip: bool = True      # 布尔变量（is_前缀）
UserIdType = int         # 类型别名

# 函数/类
def get_user_info(user_id: UserIdType) -> dict:  # 函数（蛇形）
return {"id": user_id, "name": user_name}

class UserService:  # 类（大驼峰）
def __init__(self):
self._private_var = 0  # 私有成员（单下划线）

class DataValidationError(Exception):  # 异常（大驼峰+Error结尾）
pass
禁止项
❌ 变量：UserName = "张三"、loginstatus = True；
❌ 常量：maxRetryTimes = 3、Max_Retry = 3；
❌ 函数：GetUserInfo()、calculateTotal()；
❌ 类：user_service、DataValidation（异常无 Error 结尾）；
❌ 布尔变量：login_status = True、IsVip = True；
❌ 私有成员：__private_var（双下划线，除非需名称修饰）。
2.4 章节 4：缩进 / 行长度 / 空格 / 换行 / 空行 / 分号 / 行连接
规则
✅ 缩进：4 个空格，禁止 Tab；
✅ 行长度：≤88 字符，超长时二元运算符后换行，缩进 4 空格；
✅ 二元运算符两侧加 1 空格，函数参数默认值=两侧无空格；
✅ 括号内侧无空格，逗号后加 1 空格，字典冒号后加 1 空格；
✅ 函数 / 类多行参数：左括号后换行，右括号单独换行；
✅ 模块级：import 与代码空 1 行，函数 / 类之间空 2 行；
✅ 行连接优先用括号包裹，禁止反斜杠（除非特殊场景）；
✅ 禁止分号结束单行代码（非配置场景）。
示例
python
运行
# 缩进+行长度
def calculate_total(
num1: int,
num2: int,
num3: int
) -> int:  # 多行参数换行
total = num1 + num2 + num3 + num4 + num5 + num6 + num7 + num8 + num9 + num10  # 超长换行示例
return total

# 空格+括号
a = 1 + 2  # 二元运算符空格
def func(x=10, y=20):  # 默认值=无空格
pass

if (a > b):  # 括号内侧无空格
pass
obj = {"name": "张三", "age": 20}  # 字典冒号后空格

# 空行+行连接
import os
import sys

CONST_VAL = 100

def func1():
pass


def func2():
a = 1
b = 2

    c = a + b  # 逻辑块间空1行
    return c

# 行连接
total = (
num1 + num2 + num3
+ num4 + num5
)
禁止项
❌ 缩进用 Tab 或 2 个空格；
❌ 单行代码超 88 字符无换行；
❌ 运算符空格：a=1+2、b = - a、c = 3*(4+5)；
❌ 括号 / 逗号：if ( a > b ): 、arr = [1,2,3]、obj = {"name":"张三"}；
❌ 函数参数同行超长：def func(param1, param2, param3, param4, param5, param6):；
❌ 行连接用反斜杠：total = num1 + num2 + \ num3；
❌ 非配置场景用分号：a=1; b=2。
2.5 章节 5：类型注解 / 变量 / 字符串 / 数据结构 / 条件判断 / 循环 / 函数规范 / 类规范 / 导入规范
规则
基础规则
✅ 变量优先显式类型注解，禁止链式赋值（除非解包）；
✅ 字符串优先用 f-string，多行字符串用三引号；
✅ 数据结构：优先列表推导式 / 生成器，字典 / 列表用字面量初始化；
✅ 条件判断：判断 None 用is，多条件用in，嵌套≤3 层；
✅ 循环：优先 for 循环，带索引用enumerate()，多序列用zip()；
✅ 函数：单一职责（≤50 行），默认值禁用可变对象（用 None 初始化），返回值类型统一；
✅ 类：SOLID 原则，__init__仅赋值，私有属性用_前缀 +@property；
✅ 导入：标准库→第三方库→本地库（每组空 1 行），禁止通配符导入，优先绝对导入。
示例
python
运行
# 变量+字符串
user_id: int = 1001  # 类型注解
a, b, c = 1, 2, 3    # 解包允许
name = "张三"
info = f"姓名：{name}，年龄：20"  # f-string
long_str = """多行字符串"""

# 数据结构
nums = [1,2,3,4]
square_nums = [x**2 for x in nums if x%2==0]  # 列表推导式
user_dict = {"id":1, "name":"张三"}  # 字面量初始化
for k, v in user_dict.items():  # 遍历字典
print(f"{k}:{v}")

# 条件判断+循环
if a is None:  # 判断None用is
pass
valid_types = ["add", "edit"]
if type in valid_types:  # 多条件用in
pass

for idx, name in enumerate(names, start=1):  # 带索引遍历
print(f"{idx}:{name}")

# 函数规范
def add_items(items: list = None, new_item: any) -> list:
if items is None:
items = []  # 可变默认值处理
items.append(new_item)
return items

# 类规范
class User:
def __init__(self, user_id: int, name: str):
self._user_id = user_id  # 私有属性
self._name = name

    @property
    def user_id(self) -> int:  # 对外访问
        return self._user_id

# 导入规范
# 标准库
import os
import sys
from datetime import datetime

# 第三方库
import requests
import pandas as pd

# 本地库
from src.user_core.utils import date_utils
禁止项
❌ 变量：user_id, user_name = 1001, "张三"（无类型注解）、a = b = c = 0；
❌ 字符串：info = "姓名：%s" % name、long_str = "a"+"b"；
❌ 数据结构：user_dict = dict(id=1)、遍历字典用for k in user_dict: user_dict[k]；
❌ 条件判断：if a == None、if type == "add" or type == "edit"；
❌ 循环：手动计数索引、下标访问多序列；
❌ 函数：def func(lst=[]):（可变默认值）、返回混合类型；
❌ 类：__init__中执行复杂逻辑、多层继承（>3 层）；
❌ 导入：from utils import *、import os, sys、相对导入（大型项目）。
2.6 章节 6：注释 / Docstring / 文档字符串 / TODO/FIXME/NOTE
规则
✅ 注释：准确简洁、与代码同步更新，禁止无意义注释，统一用中文；
✅ 单行注释：# 注释内容，与代码间空 1 空格，优先单独一行；
✅ 文档字符串（Google 风格）：模块 / 类 / 函数必须包含功能描述、参数、返回值、异常（如有）；
✅ 特殊注释：# TODO: 待办、# FIXME: 修复Bug、# NOTE: 重要说明（格式统一）。
示例
python
运行
# 单行注释
# 计算用户总消费（含优惠券抵扣）
total_consume = calculate_consume(user_orders, coupons)

if is_vip:
# VIP用户额外赠送100积分
total_points += 100

# 函数文档字符串
def calculate_total_price(
price: float,
discount: float = 0.0
) -> float:
"""计算商品最终价格（含折扣）

    Args:
        price: 商品原价（元）
        discount: 折扣率（0-1，默认0）

    Returns:
        最终价格（保留2位小数）

    Raises:
        ValueError: 价格为负数时抛出

    Examples:
        >>> calculate_total_price(100, 0.1)
        90.0
    """
    if price < 0:
        raise ValueError("价格不合法")
    return round(price*(1-discount), 2)

# 特殊注释
# TODO: 实现分页逻辑
# FIXME: 修复空列表索引越界问题
# NOTE: 该接口返回格式需与后端一致
禁止项
❌ 无意义注释：# 定义变量a、total = 1 # 赋值；
❌ 行尾注释（非简短说明）：total = 1 # 计算总数；
❌ 文档字符串缺失核心信息（如无参数 / 返回值）；
❌ 特殊注释格式混乱：# todo 分页、# FixMe 修复bug。
2.7 章节 7：异常 / 错误处理 /try-except/ 边界检查 / 自定义异常
规则
✅ 异常捕获：禁止裸except，必须指定具体异常类型，捕获后必须处理（日志 / 抛错）；
✅ 优先使用try-except-else-finally结构；
✅ 边界检查：入参 / 返回值必须校验（空值 / 类型 / 范围），判断 None 用is None；
✅ 自定义异常：继承Exception，命名以Error结尾，包含错误码 + 描述。
示例
python
运行
# 异常捕获
import logging
logger = logging.getLogger(__name__)

def read_file(file_path: str) -> str:
try:
with open(file_path, "r", encoding="utf-8") as f:
content = f.read()
except FileNotFoundError:
logger.error(f"文件不存在：{file_path}")
raise  # 重新抛出
else:
logger.info("读取成功")
return content
finally:
pass

# 边界检查
def get_user_name(user: dict | None) -> str:
if user is None or not isinstance(user, dict):
return "未知用户"
return user.get("name", "未知用户")

# 自定义异常
class DatabaseError(Exception):
"""数据库异常"""
def __init__(self, code: int, message: str):
self.code = code
self.message = message
super().__init__(f"[{code}] {message}")

def query_db(sql: str):
try:
# 数据库操作
pass
except Exception as e:
raise DatabaseError(5001, f"查询失败：{str(e)}") from e
禁止项
❌ 裸except：try: ... except: pass；
❌ 捕获异常后空处理（隐藏错误）；
❌ 边界检查缺失：return user["name"]（user 可能为 None）；
❌ 自定义异常未继承Exception、无错误码。
2.8 章节 8：性能 / 资源 / 内存 / IO
规则
✅ 循环优化：避免循环内频繁 IO，优先列表推导式 / 生成器，大数据用yield；
✅ 内存管理：及时释放大对象，避免不必要中间变量，高频实例类用__slots__；
✅ IO 操作：文件用with语句，数据库用连接池，网络请求设超时。
示例
python
运行
# 循环优化
# 生成器（节省内存）
square_gen = (x**2 for x in range(1000000))

# 批量IO（避免循环内读写）
def batch_insert(db_conn, data_list: list):
sql = "INSERT INTO user (id, name) VALUES (%s, %s)"
db_conn.executemany(sql, data_list)  # 批量插入

# 内存管理
class User:
__slots__ = ["_user_id", "_name"]  # 减少内存占用
def __init__(self, user_id: int, name: str):
self._user_id = user_id
self._name = name

# IO操作
with open("data.txt", "r") as f:  # with自动关闭文件
content = f.read()

import requests
requests.get("https://api.example.com", timeout=5)  # 网络请求超时
禁止项
❌ 循环内频繁执行数据库 / 文件 / 网络操作；
❌ 大数据处理用列表（而非生成器）；
❌ 文件操作不用with语句（手动关闭易遗漏）；
❌ 网络请求不设超时（无限等待）。
2.9 章节 9：工程化 / 依赖管理 / 配置管理 / 日志 / 测试
规则
✅ 依赖管理：分层维护requirements/，生产环境锁定版本，优先pyproject.toml；
✅ 配置管理：禁止硬编码，优先级：环境变量 > 配置文件 > 默认值，敏感信息走环境变量；
✅ 日志：用logging模块（禁止 print），分级输出（DEBUG/INFO/ERROR），包含时间 / 模块 / 内容；
✅ 测试：用 pytest，核心代码覆盖率≥80%，用例命名：test_<函数>_<场景>。
示例
python
运行
# 配置管理
import os
import yaml

def load_config() -> dict:
with open("config.yaml", "r") as f:
config = yaml.safe_load(f)
# 环境变量覆盖配置
config["db_url"] = os.getenv("DB_URL", config["db_url"])
return config

# 日志配置
import logging
import sys

def setup_logging():
log_format = "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
logging.basicConfig(
level=logging.INFO,
format=log_format,
handlers=[logging.FileHandler("app.log"), logging.StreamHandler(sys.stdout)]
)

setup_logging()
logger = logging.getLogger(__name__)
logger.info("项目启动")
logger.error("数据库连接失败", exc_info=True)

# 测试用例（tests/test_user_service.py）
def test_get_user_info_negative_id():
# 测试场景：用户ID为负数
result = get_user_info(-1)
assert result is None
禁止项
❌ 依赖：单一requirements.txt、生产环境不锁定版本；
❌ 配置：硬编码密钥（db_password = "123456"）；
❌ 日志：生产环境用print输出、无分级；
❌ 测试：用 unittest（非 pytest）、核心代码无测试覆盖。
2.10 章节 10：工具链 /black/flake8/isort/pylint/CI/CD
规则
✅ 格式化：强制用 black，pyproject.toml设置行长度 88；
✅ 代码检查：flake8（语法 / PEP8）、pylint（质量 / 命名）、isort（导入排序）；
✅ CI/CD 集成：提交 / 合并代码时自动执行格式化 + 检查，不通过禁止合并。
示例
toml
# pyproject.toml 配置
[
build-system
]
requires = ["setuptools>=61.0"]
build-backend = "setuptools.build_meta"

[
tool.black
]
line-length = 88
target-version = ["py39"]
exclude = '''/(
\.git
| \.venv
| dist
)/'''

[
tool.isort
]
profile = "black"
line_length = 88
yaml
# GitHub Actions配置（.github/workflows/lint.yml）
name: Code Lint
on: [push, pull_request]

jobs:
lint:
runs-on: ubuntu-latest
steps:
- uses: actions/checkout@v4
- name: Set up Python
uses: actions/setup-python@v5
with:
python-version: "3.9"
- name: Install tools
run: pip install black flake8 pylint isort
- name: Format check
run: black --check src/ tests/
- name: Import sort check
run: isort --check src/ tests/
- name: Flake8 check
run: flake8 src/ tests/
禁止项
❌ 不使用格式化工具，人工调整代码格式；
❌ 跳过 CI/CD 检查，强行合并不符合规范的代码；
❌ 工具配置混乱（如 black 行长度与 flake8 不一致）。
2.11 章节 11：规范推广 / 维护 / 违规 / 附录 / 违规案例
规则
✅ 落地流程：培训→试点→推广→强制（CI/CD 管控）；
✅ 规范维护：每季度评审，同步更新文档，争议由评审小组投票；
✅ 违规处理：轻微（CI 提醒）、中度（评审指出）、严重（禁止合并）；
✅ 附录维护：违规案例、工具配置示例实时更新。
示例（违规案例对比表）
表格
规范点	违规代码	合规代码
变量命名	UserName = "张三"	user_name = "张三"
函数默认值	def func(lst=[]):	def func(lst=None):
异常捕获	except:	except FileNotFoundError:
字符串拼接	str = "a" + "b"	str = "ab"
导入方式	from utils import *	from src.utils import date_utils
禁止项
❌ 规范落地无流程（直接强制推广）；
❌ 规范更新后不同步文档 / 通知团队；
❌ 违规处理宽松（严重违规仍允许合并）。
3. 快速检索指南（Keyword Map 可视化）
   表格
   关键词 / 场景	对应章节	核心内容
   目的 / 适用范围 / 规范原则	1	可读性优先、团队一致性、安全性
   项目结构 /requirements	2	src/tests 目录、依赖分层、pyproject 配置
   变量 / 函数 / 类 / 文件名命名	3	snake_case/PascalCase、语义化、布尔前缀
   缩进 / 行长度 / 空格 / 换行	4	4 空格缩进、88 字符行长度、空格规则
   类型注解 / 函数 / 类 / 导入	5	类型注解、函数单一职责、绝对导入
   Docstring/TODO/ 注释	6	Google 风格文档字符串、特殊注释格式
   try-except / 自定义异常	7	禁止裸 except、边界检查、异常继承
   循环 / 内存 / IO 优化	8	生成器、with 语句、连接池
   依赖 / 配置 / 日志 / 测试	9	分层依赖、环境变量配置、pytest 测试
   black/flake8/CI	10	自动格式化、CI 集成检查
   规范推广 / 违规处理	11	落地流程、违规分级处理
4. 响应模板使用示例（实际用户问题）
   问题：Python 函数参数默认值怎么设置才符合规范？
   回答：
   规则：
   ✅ 函数默认值禁止使用可变对象（列表 / 字典等），需用None替代后在内部初始化；
   ✅ 参数默认值=两侧无空格；
   ✅ 必须为参数添加类型注解（复杂项目）。
   示例：
   python
   运行
   from typing import Optional, List

def add_items(items: Optional[List[int]] = None, new_item: int) -> List[int]:
# 可变默认值处理
if items is None:
items = []
items.append(new_item)
return items
禁止项：
❌ 使用可变对象作为默认值：def add_items(items: list = [], new_item: int):；
❌ 默认值=两侧加空格：def func(x = 10):；
❌ 无类型注解：def add_items(items=None, new_item):。
5. 维护说明
   核心规范维护：所有规范性内容统一更新至 references/python_code_standards.md，SKILL.md 仅维护路由 / 模板规则；
   章节稳定性：保持 11 个核心章节标题不变，确保 Keyword Map 检索准确；
   扩展规则：新增规范内容时，优先扩展对应章节，若新增章节需同步更新 Keyword Map；
   工具配置更新：Python 版本 / 工具（如 black）升级后，同步更新 pyproject.toml 示例；
   违规案例补充：收集团队实际违规案例，定期更新附录对比表。