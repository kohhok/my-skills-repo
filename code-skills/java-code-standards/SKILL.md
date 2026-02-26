---
name: java-code-standards
description: Use when answering Java团队协作编码规范相关问题，或需要按关键词查询命名/格式/注释/工程结构/Git提交/测试/异常/集合等规则并给出示例与禁止项。
---

# Java Code Standards

## Overview

Provide lookup-first, team-grade Java coding standards answers with rule + example + forbidden items.

## Lookup-First Workflow

- Read `references/java_code_standards.md` first.
- Match user intent to a module/section using the keyword map below.
- If there is no precise match, return a concise overview + module navigation + one follow-up question.
- Always include **rules**, **examples**, and **forbidden items**. Use Java code blocks for examples.

## Keyword Map (Primary Routing)

- 命名规范/类名/方法名/变量/常量/包名/枚举 -> 模块 1.1
- 格式/缩进/大括号/空格/行长度/空行 -> 模块 1.2
- 注释/Javadoc/类注释/方法注释/行注释 -> 模块 1.3
- 魔法值/Optional/空指针/异常处理/集合 -> 模块 2.1
- 代码坏味道/方法过长/成员过多/嵌套/禁止System.out -> 模块 2.2
- 单一职责/抽象类/接口/封装/枚举 -> 模块 3
- 工程结构/Maven/Gradle/包结构 -> 模块 4.1
- DO/DTO/VO/BO -> 模块 4.2
- 分支管理/feature/bugfix/release -> 模块 5.1
- 提交规范/Git提交/commit message -> 模块 5.2
- 测试规范/覆盖率/单元测试/集成测试 -> 模块 6.1
- 代码审查/MR/PR/SonarQube -> 模块 6.2
- 性能/慢SQL/安全/SQL注入/XSS -> 模块 6.3

## Response Template

Use this structure (adapt to question scope):

1. **规则**: bullet list of rules (bold the most important).
2. **示例**: Java code block showing correct usage.
3. **禁止项**: bullet list of forbidden items or anti-patterns.

If the question is broad ("Java团队开发规范有哪些"):
- Provide a concise overview of all modules (1-2 lines each).
- Ask one follow-up question to narrow scope.

## Source of Truth

All normative content lives in `references/java_code_standards.md`. Keep this SKILL.md lean and update only routing or response format rules here.

## Maintenance

- When standards change, update `references/java_code_standards.md`.
- Keep headings stable so the keyword map stays accurate.
- If new modules are added, extend the keyword map accordingly.
