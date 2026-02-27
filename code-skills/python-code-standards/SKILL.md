---
name: python-code-standards
description: Use when answering Python团队代码规范问题，或需要按关键词查询目录结构/命名/格式/语法/注释/错误处理/工程化等规则并给出示例与禁止项。
---

# Python Code Standards

## Overview

Provide lookup-first, team-grade Python coding standards answers with rule + example + forbidden items.

## Lookup-First Workflow

- Read `references/python_code_standards.md` first.
- Match user intent to a section using the keyword map below.
- If there is no precise match, return a concise overview + section navigation + one follow-up question.
- Always include **rules**, **examples**, and **forbidden items**. Use Python code blocks for examples.

## Keyword Map (Primary Routing)

- 前言/目的/适用范围/参考标准/规范原则 -> 1
- 目录结构/项目结构/requirements/pyproject -> 2
- 命名/变量/常量/函数/类/模块/文件名/私有/类型别名 -> 3
- 缩进/行长度/空格/换行/空行/分号/行连接 -> 4
- 类型注解/变量/字符串/数据结构/条件判断/循环/函数规范/类规范/导入规范 -> 5
- 注释/Docstring/文档字符串/TODO/FIXME/NOTE -> 6
- 异常/错误处理/try-except/边界检查/自定义异常 -> 7
- 性能/资源/内存/IO -> 8
- 工程化/依赖管理/配置管理/日志/测试 -> 9
- 工具链/black/flake8/isort/pylint/CI/CD -> 10
- 规范推广/维护/违规/附录/违规案例 -> 11

## Response Template

Use this structure (adapt to question scope):

1. **规则**: bullet list of rules (bold the most important).
2. **示例**: Python code block showing correct usage.
3. **禁止项**: bullet list of forbidden items or anti-patterns.

If the question is broad ("Python团队开发规范有哪些"):
- Provide a concise overview of all sections (1-2 lines each).
- Ask one follow-up question to narrow scope.

## Source of Truth

All normative content lives in `references/python_code_standards.md`. Keep this SKILL.md lean and update only routing or response format rules here.

## Maintenance

- When standards change, update `references/python_code_standards.md`.
- Keep headings stable so the keyword map stays accurate.
- If new sections are added, extend the keyword map accordingly.
