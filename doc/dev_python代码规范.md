Python 代码统一规范
1. 前言
   1.1 规范目的
   统一团队 Python 编码风格，降低跨成员协作的理解成本；
   提升代码可读性、可维护性和可复用性，减少潜在 Bug；
   建立标准化的工程化流程，适配团队规模化开发与长期维护；
   符合 Python 社区通用规范（PEP 8），降低新人学习成本。
   1.2 适用范围
   本规范适用于团队所有 Python 项目，包括但不限于：
   Web 应用（Django/FastAPI/Flask）；
   数据分析 / 机器学习项目；
   通用工具库 / 脚本；
   后端服务 / 中间件。
   1.3 参考标准
   核心基准：PEP 8（Python 官方编码规范）、PEP 257（文档字符串规范）；
   补充参考：Google Python Style Guide、Black 格式化工具默认规范；
   类型注解：PEP 484（Type Hints）。
   1.4 规范原则
   可读性优先：遵循「Python 之禅」（import this），代码是写给人看的，其次才是给机器执行；
   一致性：团队内所有项目严格遵循本规范，避免「个人风格」；
   简洁不冗余：避免过度封装、无意义注释、重复代码；
   安全性：防范注入、权限越界、内存泄漏等风险；
   可维护性：低耦合、模块化，便于后续迭代和问题定位。
2. 项目目录结构规范
   2.1 通用目录结构（基础模板）
   所有项目遵循统一的目录骨架，可根据类型扩展：
   plaintext
   project-name/                  # 项目根目录（小写+连字符，符合Linux命名习惯）
   ├── .gitignore                  # Git忽略规则（包含__pycache__、.env、*.pyc等）
   ├── pyproject.toml              # 项目配置（格式化/检查工具、依赖管理）
   ├── requirements/               # 依赖分层管理（替代单一requirements.txt）
   │   ├── base.txt                # 基础依赖（所有环境共用）
   │   ├── dev.txt                 # 开发环境依赖（pytest、black、flake8等）
   │   └── prod.txt                # 生产环境依赖（精简版，无开发工具）
   ├── src/                        # 源代码目录（核心业务逻辑，避免根目录混乱）
   │   ├── project_core/           # 项目核心包（小写+下划线）
   │   │   ├── __init__.py         # 包初始化文件（可声明导出接口、版本等）
   │   │   ├── config/             # 配置模块
   │   │   │   ├── __init__.py
   │   │   │   ├── settings.py     # 通用配置
   │   │   │   └── env.py          # 环境变量解析
   │   │   ├── utils/              # 通用工具模块
   │   │   │   ├── __init__.py
   │   │   │   ├── date_utils.py   # 日期工具
   │   │   │   └── validate_utils.py # 校验工具
   │   │   ├── models/             # 数据模型/ORM模型
   │   │   │   ├── __init__.py
   │   │   │   └── user_model.py
   │   │   └── services/           # 业务服务层
   │   │       ├── __init__.py
   │   │       └── user_service.py
   ├── tests/                      # 测试目录（与src目录结构镜像）
   │   ├── __init__.py
   │   ├── conftest.py             # 测试夹具（pytest配置）
   │   └── test_services/
   │       └── test_user_service.py
   ├── docs/                       # 文档目录（接口文档、设计文档、规范文档）
   ├── scripts/                    # 脚本目录（部署、数据迁移、初始化脚本）
   │   ├── deploy.sh
   │   └── init_db.py
   └── README.md                   # 项目说明（环境搭建、启动方式、核心功能）
   2.2 不同类型项目扩展
   表格
   项目类型	扩展目录 / 文件	说明
   Web（FastAPI）	src/project_core/api/	接口路由模块
   Web（Django）	src/project_core/urls.py、views.py	Django 标准模块
   数据分析	src/project_core/data/	数据输入 / 输出模块
   机器学习	src/project_core/models/ml/	模型训练 / 推理模块
   2.3 目录命名规则
   目录名：小写 + 下划线（snake_case），简短语义化；
   禁止：中文、特殊字符（除 -/_）、空格、过长名称（≤15 字符）；
   核心包名：避免与 Python 标准库 / 第三方库重名（如避免命名为 os/requests）。
3. 命名规范
   严格遵循 PEP 8，所有命名必须语义化，避免拼音、无意义缩写（通用缩写如 id/url/json 除外）。
   3.1 命名风格对照表
   表格
   元素类型	命名风格	示例	错误示例
   普通变量	蛇形命名（snake_case）	user_name、total_price	username（无下划线）、UserName（大驼峰）
   常量	全大写 + 下划线	MAX_RETRY_TIMES、API_BASE_URL	maxRetryTimes（小驼峰）、Max_Retry（混合）
   函数 / 方法	蛇形命名（snake_case）	get_user_info()、calculate_total()	GetUserInfo()（大驼峰）、calculateTotal()（小驼峰）
   类 / 异常	大驼峰（PascalCase）	User、OrderService、DataValidationError	user（小写）、order_service（蛇形）
   模块 / 包	小写 + 下划线（简短）	date_utils.py、user_service	DateUtils.py（大驼峰）、userService（小驼峰）
   文件名	蛇形命名（snake_case）	user_model.py、data_processor.py	UserModel.py（大驼峰）、dataProcessor.py（小驼峰）
   私有成员	前置单下划线（_）	_private_method()、_private_var	__private（双下划线，除非需名称修饰）、privateVar（小驼峰）
   类型别名	大驼峰 +Type后缀	UserIdType = int、UserDictType = Dict[str, str]	user_id_type（蛇形）、UserDict（无后缀）
   3.2 特殊命名规则
   布尔变量：前缀用 is_/has_/can_/should_，体现语义；
   正确：is_login、has_permission、can_edit；
   错误：login_status（无语义前缀）、IsLogin（大小写混乱）；
   临时变量：仅允许在循环 / 简短逻辑中使用 i/j/k（索引）、tmp（临时值）；
   避免关键字冲突：禁止使用 def/class/import 等 Python 关键字作为命名，可加后缀（如 def_）。
4. 代码格式规范
   4.1 缩进
   统一使用 4 个空格 缩进（PEP 8 标准），禁止使用 Tab；
   编辑器配置：将 Tab 自动转为 4 个空格，关闭「混合缩进」。
   python
   运行
# 正确
def add(a, b):
sum_val = a + b
return sum_val

# 错误（Tab缩进或2个空格）
def add(a, b):
sum_val = a + b  # 2个空格
return sum_val
4.2 行长度
单行代码不超过 88 个字符（Black 工具默认值，适配现代宽屏，比 PEP 8 的 79 更实用）；
超过长度时换行，遵循「二元运算符后换行」原则，换行后缩进 4 个空格；
特殊场景（如 URL、长字符串）可放宽至 120 字符，优先使用括号包裹换行。
python
运行
# 正确
result = calculate_data(
param1,
param2,
param3,
param4
)

total = num1 + num2 + num3 + num4 + num5 + num6 + num7 + num8 + num9 + num10

# 错误（单行过长，无换行）
result = calculate_data(param1, param2, param3, param4, param5, param6, param7, param8, param9, param10)
4.3 空格使用规则
4.3.1 运算符两侧
二元运算符（+/-/*/=/==/>= 等）两侧加 1 个空格；
一元运算符（-/~/not）、赋值运算符（=）在函数参数默认值中，两侧无空格；
python
运行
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
4.3.2 括号 / 逗号周围
括号（()/[]/{}）内侧无空格，外侧根据场景加空格；
逗号后加 1 个空格，前无空格；
字典冒号后加 1 个空格，前无空格。
python
运行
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
4.4 换行与空行
4.4.1 换行规则
左大括号 {/(/[ 不单独换行，右大括号 }/)/] 单独换行（简短结构可同行）；
if/for/while/def/class 语句后必须换行，执行体缩进；
函数 / 类的多行参数，左括号后换行，参数缩进 4 个空格，右括号单独换行。
python
运行
# 正确
def long_function_name(
param1,
param2,
param3
):
# 函数体
return param1 + param2 + param3

if a > 0:
print(a)
else:
print(0)

# 错误
def long_function_name(param1, param2, param3): return param1 + param2 + param3
if a > 0: print(a)
4.4.2 空行规则
模块级：import 与代码之间空 1 行，函数 / 类之间空 2 行；
函数内：逻辑块之间空 1 行，避免连续空行；
类内：方法之间空 1 行，类属性与方法之间空 1 行。
python
运行
# 正确
import os
import sys

CONST_VAL = 100

def func1():
pass


def func2():
# 逻辑块1
a = 1
b = 2

    # 逻辑块2
    c = a + b
    return c

class MyClass:
class_var = 0

    def __init__(self):
        self.instance_var = 1

    def method1(self):
        pass
4.5 分号与行连接
禁止使用分号结束单行代码（除非一行多个简短语句，且仅允许在脚本头部配置中使用）；
行连接优先使用括号 () 包裹，避免反斜杠 \。
python
运行
# 正确
total = (
num1 + num2 + num3
+ num4 + num5
)

# 错误
total = num1 + num2 + num3 + \
num4 + num5
a = 1; b = 2; c = 3  # 非配置场景禁止
5. 语法与最佳实践
   5.1 变量与数据类型
   变量声明：
   优先使用显式类型注解（PEP 484），提升可读性；
   禁止一次性声明多个变量（除非是解包）；
   python
   运行
# 正确
user_id: int = 1001
user_name: str = "张三"
a, b, c = 1, 2, 3  # 解包允许

# 错误
user_id, user_name = 1001, "张三"  # 无类型注解
a = b = c = 0  # 链式赋值
字符串：
优先使用 f-string（Python 3.6+），替代%/str.format()；
多行字符串使用三引号 """，避免拼接 +；
python
运行
# 正确
name = "张三"
age = 20
info = f"姓名：{name}，年龄：{age}"

long_str = """
这是一段多行字符串
无需使用+拼接
"""

# 错误
info = "姓名：%s，年龄：%d" % (name, age)
long_str = "这是一段多行字符串" + "无需使用+拼接"
数据结构：
优先使用列表推导式 / 生成器表达式，替代显式循环；
字典 / 列表初始化优先使用字面量 {}/[]，禁止使用 dict()/list()（除非需传参数）；
遍历字典优先使用 items()/keys()/values()，避免下标；
python
运行
# 正确
nums = [1, 2, 3, 4]
square_nums = [x**2 for x in nums if x % 2 == 0]  # 列表推导式
square_gen = (x**2 for x in nums)  # 生成器（节省内存）

user_dict = {"id": 1, "name": "张三"}
for k, v in user_dict.items():
print(f"{k}: {v}")

# 错误
square_nums = []
for x in nums:
if x % 2 == 0:
square_nums.append(x**2)

user_dict = dict(id=1, name="张三")
for k in user_dict:
print(f"{k}: {user_dict[k]}")
5.2 条件判断与循环
条件判断：
优先使用 === 等价的 is（判断身份）/==（判断值），禁止隐式类型转换；
多条件判断优先使用 in，避免多层 or/and；
嵌套不超过 3 层，超过则拆分函数；
python
运行
# 正确
if a is None:  # 判断None用is
pass

valid_types = ["add", "edit", "delete"]
if type in valid_types:
pass

# 错误
if a == None:
pass

if type == "add" or type == "edit" or type == "delete":
pass
循环：
优先使用 for 循环，避免 while True（除非需无限循环）；
遍历带索引优先使用 enumerate()，替代手动计数；
遍历多序列优先使用 zip()，避免下标访问；
python
运行
# 正确
names = ["张三", "李四", "王五"]
for idx, name in enumerate(names, start=1):  # start指定起始索引
print(f"{idx}: {name}")

keys = ["a", "b", "c"]
values = [1, 2, 3]
for k, v in zip(keys, values):
print(f"{k}: {v}")

# 错误
idx = 0
for name in names:
print(f"{idx + 1}: {name}")
idx += 1
5.3 函数规范
基本要求：
函数单一职责：一个函数仅完成一个功能，行数不超过 50 行；
参数：默认值禁止使用可变对象（[]/{}），改用 None 后内部初始化；
返回值：优先返回单一类型，多返回值用元组解包，避免返回混合类型；
python
运行
# 正确
def add_items(items: list = None, new_item: Any) -> list:
if items is None:
items = []  # 避免可变默认值导致的坑
items.append(new_item)
return items

# 错误
def add_items(items: list = [], new_item: Any) -> list:
items.append(new_item)
return items
类型注解：
必须为函数参数、返回值添加类型注解（简单脚本可放宽）；
复杂类型使用 typing 模块（Python 3.9+ 可直接用内置类型）；
python
运行
# 正确（Python 3.9+）
from typing import Optional

def get_user_by_id(user_id: int) -> Optional[dict[str, str]]:
"""根据ID获取用户信息"""
if user_id == 1001:
return {"id": "1001", "name": "张三"}
return None

# 错误
def get_user_by_id(user_id):
if user_id == 1001:
return {"id": "1001", "name": "张三"}
return "不存在"  # 返回混合类型
5.4 类规范
基本要求：
遵循 SOLID 原则，类职责单一，避免「万能类」；
初始化方法 __init__ 简洁，仅做属性赋值，避免复杂逻辑；
属性封装：私有属性用 _ 前缀，对外提供 @property 访问；
python
运行
# 正确
class User:
def __init__(self, user_id: int, name: str):
self._user_id = user_id  # 私有属性
self._name = name

    @property
    def user_id(self) -> int:
        return self._user_id

    @property
    def name(self) -> str:
        return self._name

    def get_full_info(self) -> str:
        return f"ID：{self._user_id}，姓名：{self._name}"

# 错误
class User:
def __init__(self, user_id: int, name: str):
self.user_id = user_id
self.name = name
# __init__ 中执行复杂逻辑
self._fetch_user_data()  # 应移到外部方法
继承：
避免多层继承（不超过 3 层），优先使用组合替代继承；
自定义异常必须继承 BaseException（优先继承 Exception）；
python
运行
# 正确
class DataValidationError(Exception):
"""数据校验异常"""
def __init__(self, message: str):
self.message = message
super().__init__(self.message)

# 错误
class DataValidationError:  # 未继承Exception
pass
5.5 导入规范
导入顺序：
标准库 → 第三方库 → 本地库（项目内部模块）；
每组导入之间空 1 行，组内按字母序排列；
导入方式：
禁止通配符导入（from xxx import *）；
导入模块优先使用绝对导入，避免相对导入（大型项目）；
单行导入一个模块 / 对象，避免多行合并；
python
运行
# 正确
# 标准库
import os
import sys
from datetime import datetime

# 第三方库
import requests
import pandas as pd

# 本地库
from src.project_core.utils import date_utils
from src.project_core.models import User

# 错误
from src.project_core.utils import *
import os, sys, requests  # 多行合并
from .utils import date_utils  # 相对导入（大型项目禁止）
6. 注释规范
   6.1 基本原则
   注释需准确、简洁，与代码同步更新（代码修改时必须更新注释）；
   避免过度注释：通过语义化命名让代码自解释，仅对复杂逻辑注释；
   禁止无意义注释（如 # 定义变量a）；
   注释语言：统一使用中文（团队有外籍成员可双语）。
   6.2 单行注释
   格式：# 注释内容，注释与代码之间空 1 个空格；
   位置：优先单独一行注释（上方空 1 行，除非紧跟代码块开头），禁止行尾注释（除非简短说明）；
   python
   运行
# 正确
# 计算用户总消费（含优惠券抵扣）
total_consume = calculate_consume(user_orders, coupons)

if is_vip:
# VIP用户额外赠送100积分
total_points += 100

# 错误
total_consume = calculate_consume(user_orders, coupons)#计算总消费
# if is_vip:
# total_points += 100
#
6.3 文档字符串（Docstring）
遵循 Google 风格，用于模块、类、函数的详细说明；
必须包含：功能描述、参数、返回值、异常（如有）、示例（复杂函数）；
python
运行
# 函数文档字符串示例
def calculate_total_price(
price: float,
discount: float = 0.0,
tax_rate: float = 0.1
) -> float:
"""计算商品最终价格（含折扣和税费）

    Args:
        price: 商品原价（元）
        discount: 折扣率（0-1，默认0，即无折扣）
        tax_rate: 税率（默认0.1，即10%）

    Returns:
        最终价格（保留2位小数）

    Raises:
        ValueError: 当price为负数或discount超出0-1范围时抛出

    Examples:
        >>> calculate_total_price(100, 0.1, 0.1)
        99.0
        >>> calculate_total_price(200)
        220.0
    """
    if price < 0 or not (0 <= discount <= 1):
        raise ValueError("价格或折扣率不合法")
    discounted_price = price * (1 - discount)
    total = discounted_price * (1 + tax_rate)
    return round(total, 2)

# 类文档字符串示例
class Order:
"""订单类，管理订单的创建、修改和查询

    Attributes:
        order_id: 订单ID
        items: 订单商品列表（包含商品ID和数量）
        create_time: 订单创建时间
    """
    def __init__(self, order_id: str, items: list[dict]):
        self.order_id = order_id
        self.items = items
        self.create_time = datetime.now()
6.4 特殊注释
统一格式，便于检索和管理：
TODO：标记待完成功能 / 优化点，格式：# TODO: 待实现分页逻辑；
FIXME：标记需修复的 Bug，格式：# FIXME: 修复空列表时的索引越界问题；
NOTE：标记重要说明，格式：# NOTE: 该接口返回数据格式需与后端保持一致。
7. 错误处理规范
   7.1 异常捕获
   禁止「裸 except」：必须指定具体异常类型，避免捕获所有异常；
   捕获异常后必须处理（日志 / 提示 / 回滚），禁止空 except 块；
   优先使用 try-except-else-finally 结构，else 处理正常逻辑，finally 释放资源；
   python
   运行
# 正确
import logging

logger = logging.getLogger(__name__)

def read_file(file_path: str) -> str:
"""读取文件内容"""
try:
with open(file_path, "r", encoding="utf-8") as f:
content = f.read()
except FileNotFoundError:
logger.error(f"文件不存在：{file_path}")
raise  # 重新抛出，由调用方处理
except PermissionError:
logger.error(f"无权限读取文件：{file_path}")
raise
else:
logger.info(f"成功读取文件：{file_path}")
return content
finally:
# 无论是否异常，都执行（如关闭连接）
pass

# 错误
def read_file(file_path: str) -> str:
try:
with open(file_path, "r") as f:
content = f.read()
except:  # 裸except，捕获所有异常
pass  # 空处理，隐藏错误
return content
7.2 边界检查
函数入参、接口返回值必须做边界校验（空值、类型、范围）；
避免 None 导致的 AttributeError/KeyError，优先使用 if x is None 判断；
python
运行
# 正确
def get_user_name(user: dict | None) -> str:
"""获取用户名，处理None和空字典"""
if user is None or not isinstance(user, dict):
return "未知用户"
return user.get("name", "未知用户")

# 错误
def get_user_name(user: dict | None) -> str:
return user["name"]  # user为None时报错
7.3 自定义异常
项目内统一自定义异常体系，便于异常分类和处理；
异常命名以 Error 结尾，包含错误码和描述；
python
运行
# 自定义异常示例（src/project_core/exceptions/__init__.py）
class BaseError(Exception):
"""基础异常类，所有自定义异常的父类"""
def __init__(self, code: int, message: str):
self.code = code
self.message = message
super().__init__(f"[{code}] {message}")

class DatabaseError(BaseError):
"""数据库异常"""
pass

class ApiError(BaseError):
"""API调用异常"""
pass

# 使用示例
def query_db(sql: str) -> list:
try:
# 数据库查询逻辑
pass
except Exception as e:
raise DatabaseError(5001, f"数据库查询失败：{str(e)}") from e
8. 性能与资源优化
   8.1 循环优化
   避免循环内频繁 IO（数据库 / 文件 / 网络），批量操作；
   优先使用内置函数（map/filter）、列表推导式，替代显式循环；
   大数据处理使用生成器（yield），避免一次性加载所有数据到内存。
   8.2 内存管理
   及时释放大对象引用（del），避免内存泄漏；
   避免创建不必要的中间变量，尤其是大数据结构；
   使用 __slots__ 减少类实例的内存占用（高频实例化的类）。
   8.3 IO 操作
   文件操作必须使用 with 语句（自动关闭文件句柄）；
   数据库连接使用连接池，避免频繁创建 / 关闭连接；
   网络请求设置超时时间，避免无限等待。
9. 工程化规范
   9.1 依赖管理
   分层管理：
   requirements/base.txt：生产 / 开发共用依赖（如 fastapi/pandas）；
   requirements/dev.txt：开发依赖（如 pytest/black/flake8）；
   requirements/prod.txt：生产依赖（仅包含运行必需的依赖）；
   版本锁定：
   使用 pip freeze > requirements/prod.txt 锁定依赖版本，避免版本兼容问题；
   现代项目优先使用 pyproject.toml（PEP 621）替代 setup.py。
   9.2 配置管理
   禁止硬编码配置（如数据库地址、API 密钥）；
   配置优先级：环境变量 > 配置文件 > 默认值；
   配置文件使用 YAML/JSON 格式，敏感信息（密钥）通过环境变量注入；
   python
   运行
# 配置加载示例（src/project_core/config/env.py）
import os
import yaml
from typing import Dict

def load_config() -> Dict:
"""加载配置（环境变量优先）"""
# 加载配置文件
with open("src/project_core/config/config.yaml", "r") as f:
config = yaml.safe_load(f)

    # 环境变量覆盖配置文件
    config["database"]["url"] = os.getenv("DB_URL", config["database"]["url"])
    config["api"]["key"] = os.getenv("API_KEY", config["api"]["key"])
    
    return config
9.3 日志规范
统一使用 logging 模块，禁止使用 print 输出日志（生产环境）；
日志分级：DEBUG（调试）、INFO（常规）、WARN（警告）、ERROR（错误）、CRITICAL（致命）；
日志格式：包含时间、模块、级别、内容、异常栈（错误日志）；
python
运行
# 日志配置示例（src/project_core/config/logging.py）
import logging
import sys

def setup_logging():
"""配置日志"""
log_format = "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
logging.basicConfig(
level=logging.INFO,
format=log_format,
handlers=[
logging.FileHandler("logs/app.log", encoding="utf-8"),  # 文件输出
logging.StreamHandler(sys.stdout)  # 控制台输出
]
)

# 使用示例
setup_logging()
logger = logging.getLogger(__name__)
logger.info("项目启动成功")
logger.error("数据库连接失败", exc_info=True)  # 输出异常栈
9.4 测试规范
测试框架：优先使用 pytest，替代 unittest；
测试覆盖率：核心业务代码覆盖率≥80%；
测试用例命名：test_<函数/方法名>_<场景>，如 test_calculate_total_price_negative_price；
测试分层：单元测试（测试单个函数 / 方法）、集成测试（测试模块间交互）、E2E 测试（测试完整流程）。
10. 规范落地工具链
    10.1 代码格式化
    强制使用 black：自动格式化代码，统一风格，无需人工争论；
    配置：在 pyproject.toml 中设置行长度为 88（默认）；
    toml
# pyproject.toml 中black配置
[
tool.black
]
line-length = 88
target-version = ["py39"]
include = '\.pyi?$'
exclude = '''
/(
\.git
| \.venv
| build
| dist
)/
'''
10.2 代码检查
flake8：检查语法错误、PEP 8 违规；
pylint：深度检查（代码质量、命名、注释）；
isort：自动排序导入语句；
bash
运行
# 安装工具
pip install black flake8 pylint isort

# 格式化代码
black src/ tests/

# 排序导入
isort src/ tests/

# 代码检查
flake8 src/ tests/
pylint src/
10.3 CI/CD 集成
在 GitLab CI/GitHub Actions 中集成检查，提交 / 合并代码时自动校验：
yaml
# GitHub Actions示例（.github/workflows/lint.yml）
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
- name: Install dependencies
run: |
python -m pip install --upgrade pip
pip install black flake8 pylint isort
- name: Run black
run: black --check src/ tests/
- name: Run isort
run: isort --check src/ tests/
- name: Run flake8
run: flake8 src/ tests/
- name: Run pylint
run: pylint src/
11. 规范推广与维护
    11.1 落地流程
    培训阶段：组织团队培训，讲解规范核心规则和工具使用；
    试点阶段：选择 1-2 个新项目试点，收集反馈并优化规范；
    推广阶段：全团队推广，老项目逐步整改（优先核心模块）；
    强制阶段：CI/CD 集成检查，未通过规范的代码禁止合并。
    11.2 规范维护
    版本迭代：每季度评审一次规范，根据团队反馈和 Python 新版本特性更新；
    争议处理：建立规范评审小组（3-5 人），投票决定规范调整；
    文档同步：规范更新后，同步更新 docs 目录下的文档，并通知全团队。
    11.3 违规处理
    轻微违规（如空格、空行）：CI 自动提醒，开发者即时整改；
    中度违规（如命名、注释）：代码评审时指出，整改后合并；
    严重违规（如错误处理、安全问题）：禁止合并，整改后重新评审。
11. 附录
    11.1 常用工具配置示例
    toml
# pyproject.toml 完整配置示例
[
build-system
]
requires = ["setuptools>=61.0"]
build-backend = "setuptools.build_meta"

[
tool.black
]
line-length = 88
target-version = ["py39", "py310"]
include = '\.pyi?$'
exclude = '''
/(
\.git
| \.venv
| build
| dist
| docs
)/
'''

[
tool.isort
]
profile = "black"
line_length = 88
multi_line_output = 3
include_trailing_comma = true
force_grid_wrap = 0
use_parentheses = true
ensure_newline_before_comments = true

[
tool.pylint.messages_control
]
disable = [
"C0114",  # 忽略模块缺少文档字符串
"C0116",  # 忽略函数缺少文档字符串（仅临时，建议补全）
]
11.2 违规案例对比表
表格
规范点	违规代码	合规代码
变量命名	UserName = "张三"	user_name = "张三"
函数默认值	def func(lst=[]):	def func(lst=None):
异常捕获	except:	except FileNotFoundError:
字符串拼接	str = "a" + "b" + "c"	str = "abc"
导入方式	from utils import *	from src.utils import date_utils
总结
核心基准：本规范以 PEP 8 为基础，结合 Google 风格指南和团队落地需求，覆盖命名、格式、语法、工程化等全维度，保证代码一致性和可读性。
落地保障：通过 black/flake8/isort 等工具自动校验，CI/CD 强制管控，降低人工维护成本；同时建立规范迭代和争议处理机制，确保可持续维护。
团队适配：规范兼顾不同类型 Python 项目（Web、数据分析、工具库），支持分层落地（试点→推广→强制），适配团队规模化开发需求。