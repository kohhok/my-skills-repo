# JavaScript Team Coding Standards (Reference)

Source: `doc/dev_js代码规范.md` (copied on 2026-02-26)

## Table of Contents
- 1. 前言
- 2. 通用原则
- 3. 命名规范
- 4. 代码格式
- 5. 语法与风格
- 6. 注释规范
- 7. 错误处理
- 8. 性能与最佳实践
- 9. 附录

---

## 1. 前言

### 1.1 目的
统一团队 JavaScript 编码风格，提高代码可读性、可维护性和可复用性，降低协作成本和潜在 Bug 风险。

### 1.2 适用范围
本规范适用于所有前端 / 后端 JavaScript/TypeScript 项目（TypeScript 可在此基础上补充类型相关规则）。

### 1.3 参考标准
基于 Airbnb JavaScript 风格指南、ECMAScript 最新规范，结合实际项目场景优化。

## 2. 通用原则

- 可读性优先：代码是写给人看的，其次才是给机器执行的，优先保证易读性。
- 简洁不冗余：避免重复代码，合理使用函数 / 组件复用逻辑。
- 兼容性：根据项目目标环境，兼容对应 ES 版本，避免使用未兼容的新特性（无编译工具时）。
- 安全性：避免 XSS、原型污染等安全问题，慎用 eval、with 等语法。

## 3. 命名规范

### 3.1 基本原则
- 语义化：命名需体现变量 / 函数 / 类的用途，避免拼音、无意义缩写（通用缩写如 URL/ID 除外）。
- 区分大小写：严格遵循命名风格的大小写规则，禁止随意大小写。

### 3.2 变量 / 常量

| 类型 | 风格 | 示例 | 错误示例 |
| --- | --- | --- | --- |
| 普通变量 | 小驼峰（camelCase） | userName、totalPrice | username、User |
| 常量 | 全大写 + 下划线 | MAX_SIZE、API_BASE_URL | maxSize、Max_Size |
| 布尔值 | 前缀用 is/has/can | isLogin、hasPermission | loginStatus、Islogin |

### 3.3 函数 / 方法
- 风格：小驼峰（camelCase），动词开头体现行为。
- 示例：getUserInfo()、calculateTotal()、validateForm()
- 错误示例：userInfo()、GetUserInfo()

### 3.4 类 / 构造函数
- 风格：大驼峰（PascalCase）。
- 示例：User、OrderService、FormValidator
- 错误示例：user、order_service

### 3.5 文件名
- 普通 JS 文件：小驼峰（如 userApi.js）
- 类 / 组件文件：大驼峰（如 TableComponent.js）
- 多人协作项目也可统一使用连字符（kebab-case）：如 user-list.js
- 禁止：文件名包含中文、特殊字符（除 -/_）、空格

## 4. 代码格式

### 4.1 缩进
- 统一使用 2 个空格缩进（禁止使用 Tab，可配置编辑器将 Tab 转为 2 空格）。

```javascript
// 正确
function add(a, b) {
  let sum = a + b;
  return sum;
}

// 错误（使用 Tab 或 4 空格）
function add(a, b) {
    let sum = a + b; // 4 空格
    return sum;
}
```

### 4.2 行长度
- 单行代码不超过 80 个字符（特殊场景如 URL 可放宽至 120 字符）。
- 超过长度时换行，换行后缩进 2 空格，运算符前置。

```javascript
// 正确
const result = calculateData(
  param1,
  param2,
  param3
);

const total = num1 + num2 + num3
  + num4 + num5;

// 错误（单行过长）
const result = calculateData(param1, param2, param3, param4, param5, param6, param7, param8);
```

### 4.3 分号
- 必须使用分号结尾，避免自动分号插入（ASI）导致的语法错误。

```javascript
// 正确
let a = 1;
function fn() { return 2; }

// 错误（无分号）
let a = 1
function fn() { return 2 }
```

### 4.4 空格

#### 4.4.1 运算符两侧
- 二元运算符（+/-/*/=/=== 等）两侧加 1 个空格。
- 一元运算符（++/--/! 等）两侧无空格。

```javascript
// 正确
let a = 1 + 2;
let b = !isTrue;
let c = a++;

// 错误
let a=1+2;
let b = ! isTrue;
```

#### 4.4.2 括号周围
- 函数参数括号、条件判断括号内侧无空格，外侧加空格（函数声明 / 调用除外）。

```javascript
// 正确
if (a > b) { ... }
function fn(a, b) { ... }
fn(1, 2);

// 错误
if(a>b){ ... }
function fn( a, b ) { ... }
```

#### 4.4.3 对象 / 数组
- 对象字面量的键值对冒号后加 1 个空格，前无空格。
- 数组元素逗号后加 1 个空格。

```javascript
// 正确
const obj = { name: '张三', age: 20 };
const arr = [1, 2, 3];

// 错误
const obj = { name:'张三', age :20 };
const arr = [1,2,3];
```

### 4.5 换行
- 左大括号 { 不单独换行，与前一行代码末尾加空格后同行。
- 右大括号 } 单独换行，与对应代码缩进一致。
- if/else/for/while 等语句，条件后换行，执行体缩进。

```javascript
// 正确
if (a > 0) {
  console.log(a);
} else {
  console.log(0);
}

// 错误
if (a > 0)
{
  console.log(a);
} else { console.log(0); }
```

## 5. 语法与风格

### 5.1 变量声明
- 禁止使用 var，统一使用 let / const。
- 优先使用 const，仅当变量需要重新赋值时使用 let。

```javascript
// 正确
const PI = 3.14159;
let count = 0;
count += 1;

// 错误
var name = '张三';
```

### 5.2 字符串
- 优先使用单引号 ' 定义字符串，模板字符串使用反引号 `。
- 禁止混用单双引号（除非嵌套场景）。

```javascript
// 正确
const str = 'hello world';
const templateStr = `hello ${name}`;

// 错误
const str = "hello world";
```

### 5.3 对象
- 使用字面量 {} 创建对象，禁止使用 new Object()。
- 对象属性名无需引号（特殊字符 / 关键字除外）。
- 解构赋值优先用于提取对象属性。

```javascript
// 正确
const obj = { id: 1, name: '张三' };
const { id, name } = obj;

// 错误
const obj = new Object();
obj['id'] = 1;
```

### 5.4 数组
- 使用字面量 [] 创建数组，禁止使用 new Array()。
- 扩展运算符 ... 优先用于数组拷贝 / 合并。

```javascript
// 正确
const arr = [1, 2, 3];
const newArr = [...arr, 4];

// 错误
const arr = new Array(1, 2, 3);
const newArr = arr.concat(4);
```

### 5.5 函数
- 回调与简短函数优先使用箭头函数，复用性高的函数用函数声明。
- 禁止冗余函数表达式（如 const fn = function() {}）。
- 参数默认值直接写在参数列表中，禁止在函数内部赋值。

```javascript
// 正确
function sum(a, b) {
  return a + b;
}

const double = num => num * 2;

function greet(name = '游客') {
  return `hello ${name}`;
}

// 错误
const sum = function(a, b) { return a + b; };
function greet(name) {
  name = name || '游客';
  return `hello ${name}`;
}
```

### 5.6 条件判断
- 全等判断：优先使用 ===/!==，禁止使用 ==/!=。
- 多条件判断：优先使用 switch 或数组 includes，避免多层 if-else。

```javascript
// 正确
if (a === 1) { ... }

const types = ['add', 'edit', 'delete'];
if (types.includes(type)) { ... }

// 错误
if (a == 1) { ... }
if (type === 'add' || type === 'edit' || type === 'delete') { ... }
```

## 6. 注释规范

### 6.1 基本原则
- 注释需准确、简洁，避免废话。
- 代码修改时，同步更新相关注释，禁止注释与代码不一致。
- 仅对复杂逻辑注释，避免过度注释。

### 6.2 单行注释
- 格式：`// 注释内容`，注释与代码之间空 1 个空格。
- 单独一行的注释上方空 1 行（除非紧跟代码块开头）。

```javascript
// 正确
// 计算用户总消费（含优惠券抵扣）
const totalConsume = calculateConsume(userOrders, coupons);

if (isVip) {
  // VIP用户额外赠送积分
  totalPoints += 100;
}

// 错误
const totalConsume = calculateConsume(userOrders, coupons);//计算总消费
//if (isVip) {
//totalPoints += 100;
//}
```

### 6.3 多行注释
- 格式：`/** 注释内容 */`，适用于复杂逻辑、函数 / 类说明。

```javascript
/**
 * 处理用户提交的表单数据
 * @param {Object} formData - 表单原始数据
 * @param {Boolean} isValidate - 是否开启表单验证
 * @returns {Object} 处理后的表单数据（过滤空值、格式化日期）
 */
function handleFormData(formData, isValidate) {
  // 复杂逻辑...
  return processedData;
}
```

### 6.4 特殊注释
- TODO：`// TODO: 待实现分页逻辑。`
- FIXME：`// FIXME: 修复空数组时的报错问题。`
- NOTE：`// NOTE: 该接口返回数据格式需与后端保持一致。`

## 7. 错误处理

### 7.1 try-catch
- 异步 / 同步代码可能抛出异常的场景，必须使用 try-catch 捕获。
- catch 块中需处理异常（如打印日志、提示用户），禁止空 catch。

```javascript
// 正确
async function fetchData() {
  try {
    const res = await axios.get('/api/data');
    return res.data;
  } catch (error) {
    console.error('请求数据失败：', error);
    alert('数据加载失败，请重试');
    return null;
  }
}

// 错误
async function fetchData() {
  try {
    const res = await axios.get('/api/data');
    return res.data;
  } catch (error) {
    // 空catch，异常未处理
  }
}
```

### 7.2 边界判断
- 对函数入参、接口返回值做边界检查，避免 undefined/null 导致的报错。

```javascript
// 正确
function getUserAge(user) {
  if (!user || !user.age) {
    return 0;
  }
  return user.age;
}

// 错误
function getUserAge(user) {
  return user.age; // user为null时报错
}
```

## 8. 性能与最佳实践

- 避免频繁 DOM 操作：批量操作 DOM 时，使用 DocumentFragment。
- 防抖 / 节流：高频事件（如 resize、scroll、input）需添加防抖 / 节流。
- 避免内存泄漏：及时清除定时器、事件监听，避免闭包引用无用变量。
- 异步代码：优先使用 async/await，替代嵌套 Promise/callback。
- 避免重复计算：将重复使用的计算结果缓存到变量中。

## 9. 附录

- 工具推荐
  - 代码格式化：Prettier（自动格式化代码，匹配本规范）。
  - 代码检查：ESLint（配置规则匹配本规范，提前发现违规代码）。
  - 编辑器配置：VS Code 安装 ESLint、Prettier 插件，开启保存自动格式化。
- 规范调整
  - 本规范可根据团队实际项目场景调整，调整需经团队讨论确认，并同步更新文档。

---

# 规范更新记录

| 日期 | 版本 | 变更内容 | 负责人 |
| --- | --- | --- | --- |
| 2026-02-26 | 1.0.0 | 初版整理与落地 | TODO |

# 团队定制项（简版）

- TODO: 补充团队统一的目录结构/包管理/构建工具（如 pnpm/yarn）规则
- TODO: 补充前端框架（React/Vue）与后端框架（Node/Koa/Nest）专项规范
- TODO: 补充 TypeScript 追加规范（类型命名、严格模式、tsconfig 约束）

---

# 示例问答（简版）

## 示例1：JS 命名规范怎么写？

**规则**
- **变量/函数**使用小驼峰（camelCase）
- **常量**全大写+下划线
- **类/构造函数**使用大驼峰（PascalCase）

**示例**
```javascript
class UserService {
  static DEFAULT_TIMEOUT = 3000;

  constructor(apiClient) {
    this.apiClient = apiClient;
  }

  getUserInfo(userId) {
    return this.apiClient.fetchUser(userId);
  }
}
```

**禁止项**
- 使用拼音或无意义缩写
- 类名小写或下划线命名

## 示例2：为什么要强制分号？

**规则**
- **所有语句以分号结尾**，避免 ASI 造成语义变化

**示例**
```javascript
const a = 1;
function fn() { return 2; }
```

**禁止项**
- 省略分号导致语句合并或解析错误

## 示例3：错误处理有哪些要求？

**规则**
- **必须使用 try-catch** 捕获异常场景
- **禁止空 catch**，需记录日志或提示

**示例**
```javascript
async function fetchData() {
  try {
    const res = await axios.get('/api/data');
    return res.data;
  } catch (error) {
    console.error('请求数据失败：', error);
    return null;
  }
}
```

**禁止项**
- 空 catch 或吞掉异常
