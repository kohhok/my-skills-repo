# Java Team Coding Standards (Reference)

Source: `doc/dev_java代码规范内容.md` (copied on 2026-02-26)

## Table of Contents
- 技能基础配置（Skill Meta）
- 核心指令内容（Skill Content）
  - 指令触发规则
  - 模块1：基础编码风格规范
    - 1.1 命名规范
    - 1.2 格式规范
    - 1.3 注释规范
  - 模块2：语法与编码实践规范
    - 2.1 基础语法规则
    - 2.2 不良编码习惯禁止
  - 模块3：面向对象设计规范
  - 模块4：工程结构规范
    - 4.1 标准Maven/Gradle结构
    - 4.2 数据模型命名
  - 模块5：版本控制规范
    - 5.1 分支管理
    - 5.2 提交规范
  - 模块6：质量保障规范
    - 6.1 测试规范
    - 6.2 代码审查
    - 6.3 性能与安全
- Skill-Creator 适配配置（调用逻辑）
  - 技能调用逻辑配置
  - 扩展配置（可选）

---

# 技能基础配置（Skill Meta）
{
  "skill_name": "Java团队协作开发规范",
  "skill_description": "提供完整的Java团队协作编码规范，涵盖命名、格式、注释、工程结构、版本控制、质量保障等全维度规则，支持按关键词精准查询",
  "skill_version": "1.0.0",
  "skill_author": "团队名称/个人",
  "trigger_words": [
     "Java命名规范", "Java格式规范", "Java注释规范", "Java工程结构",
     "Git提交规范", "Java异常处理", "Java集合使用规范", "Java测试规范"
  ],
  "language": "Java",
  "scenario": "团队协作开发、代码审查、新人培训、代码质量管控"
}


# 核心指令内容（Skill Content）
## 指令触发规则
触发条件：用户输入包含【触发词】中的任意关键词，或直接提问“Java团队开发规范有哪些”“Java命名要注意什么”等相关问题
输出规则：
1. 精准匹配关键词时，返回对应模块的完整规范；
2. 无精准匹配时，返回规范总览+核心模块指引；
3. 所有返回内容需包含示例代码，避免纯文字描述。

## 核心指令内容（Skill Content）
### 模块1：基础编码风格规范
#### 1.1 命名规范（核心：见名知意，符合Java语义）
- 类/接口：大驼峰（PascalCase），示例：UserService、OrderDao、IUserRepository
- 方法：小驼峰（camelCase），动词/动宾短语，示例：getUserById()、calculateTotalPrice()
- 变量：小驼峰，避免单字符（i/j除外），示例：userName、orderAmount
- 常量：全大写+下划线，示例：MAX_RETRY_TIMES、DEFAULT_PAGE_SIZE
- 包名：全小写+域名反转+业务模块，示例：com.company.project.user
- 枚举：类名大驼峰，枚举值全大写+下划线，示例：enum OrderStatus {PENDING, PAID, SHIPPED}

#### 1.2 格式规范（核心：统一排版，提升可读性）
- 缩进：4个空格（禁用Tab）
- 大括号：左括号不换行，右括号单独换行，单行代码块也保留{}
  正确示例：
  if (user != null) {
  doSomething();
  }
- 空格：运算符两侧、逗号后加空格，示例：int sum = a + b; List<User> list = getUserList(10, "active");
- 行长度：单行≤120字符，超行则换行并缩进2级
- 空行：方法/逻辑块之间加1个空行

#### 1.3 注释规范（核心：清晰易懂，与代码同步）
- 类/接口：Javadoc注释，包含功能、作者、版本、日期
  示例：
  /**
    * 用户业务逻辑层，负责用户增删改查、权限验证
    * @author 张三
    * @version 1.0.0
    * @date 2026-02-26
      */
      public class UserService { ... }
- 方法：Javadoc注释，包含入参、出参、异常、业务逻辑
  示例：
  /**
    * 根据用户ID查询用户信息
    * @param userId 用户唯一标识
    * @return 封装后的用户对象
    * @throws UserNotFoundException 用户不存在时抛出
      */
      public User getUserById(Long userId) throws UserNotFoundException { ... }
- 行注释：仅解释复杂逻辑，用//且与代码隔1个空格，禁用无意义注释

**团队定制项（简版）**
- TODO: 补充团队统一的命名/格式/注释细则（如前缀约定、包层级、Javadoc模板）

### 模块2：语法与编码实践规范
#### 2.1 基础语法规则
- 禁用魔法值：用常量替代硬编码数字/字符串
  正确：private static final int PAGE_SIZE = 20; list = queryData(PAGE_SIZE);
  错误：list = queryData(20);
- 空指针防范：使用Optional、StringUtils.isEmpty()，禁用null对象直接调用方法
- 异常处理：捕获具体异常（如IOException）、catch块至少打印日志、自定义业务异常
- 集合使用：初始化指定容量、禁用ArrayList的remove(int)遍历删除、优先使用不可变集合

#### 2.2 不良编码习惯禁止
- 方法行数≤50行，类成员变量≤20个，循环嵌套≤3层
- 禁用System.out.println()，统一用SLF4J日志框架

**团队定制项（简版）**
- TODO: 补充团队允许的工具库、异常基类、日志规范等

### 模块3：面向对象设计规范
- 类的单一职责：一个类仅负责一个业务模块
- 抽象类与接口区分：抽象类复用代码，接口定义行为
- 封装控制：成员变量私有化，方法访问修饰符最小化
- 枚举替代状态类常量：如订单状态优先用枚举而非static final

**团队定制项（简版）**
- TODO: 补充团队的设计边界、抽象层次与接口拆分准则

### 模块4：工程结构规范
#### 4.1 标准Maven/Gradle结构
project-root/
├── src/
│   ├── main/
│   │   ├── java/          // 核心代码
│   │   │   ├── com/company/project/
│   │   │   │   ├── common/       // 公共工具/常量/异常
│   │   │   │   ├── config/       // 配置类
│   │   │   │   ├── controller/   // 接口层
│   │   │   │   ├── service/      // 业务逻辑层（含impl）
│   │   │   │   ├── dao/          // 数据访问层
│   │   │   │   ├── model/        // 数据模型
│   │   │   │   └── util/         // 工具类
│   │   └── resources/     // 配置文件
│   └── test/              // 测试代码（结构与main一致）
├── pom.xml/ build.gradle  // 依赖配置
└── README.md              // 工程说明

#### 4.2 数据模型命名
- DO：数据库实体，示例：UserDO
- DTO：接口传输对象，示例：UserDTO
- VO：视图对象，示例：UserVO
- BO：业务对象，示例：OrderBO

**团队定制项（简版）**
- TODO: 补充项目层级、模块命名、目录约定与资源文件组织

### 模块5：版本控制规范
#### 5.1 分支管理
- 主分支：main/master（生产）、develop（开发）
- 功能分支：feature/xxx（如feature/user-login）
- 修复分支：bugfix/xxx（如bugfix/order-calculate）
- 发布分支：release/v1.0.0

#### 5.2 提交规范
- 提交格式：[类型] 描述（类型：feat/fix/docs/style/refactor/test）
- 示例：[feat] 新增用户手机号验证、[fix] 修复订单金额计算错误
- 提交粒度：一个提交仅做一件事，禁用大杂烩提交
- 禁止提交：IDE配置、编译产物、敏感信息

**团队定制项（简版）**
- TODO: 补充分支命名、MR/PR模板、强制检查项等

### 模块6：质量保障规范
#### 6.1 测试规范
- 单元测试：核心逻辑覆盖率≥80%，测试类命名：原类名+Test，方法名：test+业务场景
- 集成测试：覆盖跨模块/跨服务场景

#### 6.2 代码审查
- 流程：MR/PR提交后，至少1人审查通过方可合并
- 重点：规范符合性、逻辑正确性、性能/安全风险
- 自动化：集成SonarQube检测代码异味/漏洞

#### 6.3 性能与安全
- 性能：禁用频繁创建对象、优化慢SQL（索引/分页）
- 安全：防止SQL注入（参数化查询）、XSS攻击（参数过滤）、敏感数据加密

**团队定制项（简版）**
- TODO: 补充覆盖率阈值、审查角色、性能基线与安全红线


# Skill-Creator 适配配置（调用逻辑）
## 技能调用逻辑配置
1. 精准查询：用户输入“Java命名规范”→ 返回【模块1.1】完整内容+示例
2. 模糊查询：用户输入“Java代码怎么写规范”→ 返回规范总览+各模块核心指引
3. 场景查询：用户输入“Java团队Git提交要注意什么”→ 返回【模块5.2】提交规范+示例
4. 输出格式：所有返回内容包含“规则+示例+禁止项”，代码示例用Java代码块展示，关键规则加粗

## 扩展配置（可选）
- 支持自定义扩展：可在各模块后添加“团队定制项”，补充团队特有的规范要求
- 支持版本迭代：预留“规范更新记录”字段，便于后续维护

---

# 规范更新记录

| 日期 | 版本 | 变更内容 | 负责人 |
| --- | --- | --- | --- |
| 2026-02-26 | 1.0.0 | 初版整理与落地 | TODO |

---

# 示例问答（简版）

## 示例1：Java命名规范怎么写？

**规则**
- **类/接口**使用大驼峰（PascalCase）
- **方法/变量**使用小驼峰（camelCase）
- **常量**全大写+下划线

**示例**
```java
public class UserService {
    private static final int MAX_RETRY_TIMES = 3;
    private String userName;

    public User getUserById(Long userId) {
        return userRepository.findById(userId);
    }
}
```

**禁止项**
- 单字符变量（i/j除外）
- 方法名使用名词或无动作语义

## 示例2：Git 提交规范有哪些？

**规则**
- **格式**: [类型] 描述（类型：feat/fix/docs/style/refactor/test）
- **粒度**: 一个提交只做一件事

**示例**
```text
[feat] 新增用户手机号验证
[fix] 修复订单金额计算错误
```

**禁止项**
- 大杂烩提交
- 提交 IDE 配置、编译产物、敏感信息

## 示例3：Java异常处理的规范是什么？

**规则**
- 捕获**具体异常**（如 IOException）
- catch 块**至少打印日志**
- 业务异常用**自定义异常**

**示例**
```java
try {
    userService.loadUserProfile(userId);
} catch (IOException e) {
    log.error("load profile failed, userId={}", userId, e);
    throw new UserProfileLoadException("load failed", e);
}
```

**禁止项**
- 捕获过于宽泛的 Exception
- 吞掉异常或不记录日志
