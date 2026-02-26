---
name: js-code-standards
description: Use when answering JavaScript/TypeScript团队代码规范问题，或需要按关键词查询命名/格式/语法/注释/错误处理/性能实践等规则并给出示例与禁止项。
---

# JS Code Standards

## Overview

Provide lookup-first, team-grade JS/TS coding standards answers with rule + example + forbidden items.

## Lookup-First Workflow

- Read `references/js_code_standards.md` first.
- Match user intent to a section using the keyword map below.
- If there is no precise match, return a concise overview + section navigation + one follow-up question.
- Always include **rules**, **examples**, and **forbidden items**. Use JavaScript code blocks for examples.

## Keyword Map (Primary Routing)

- 前言/目的/适用范围/参考标准 -> 1
- 通用原则/可读性/简洁/兼容/安全 -> 2
- 命名/变量/常量/函数/类/文件名 -> 3
- 缩进/行长度/分号/空格/换行 -> 4
- var/let/const/字符串/对象/数组/函数/条件判断 -> 5
- 注释/单行注释/多行注释/TODO/FIXME/NOTE -> 6
- try-catch/异常/边界判断/空catch -> 7
- 性能/最佳实践/防抖/节流/内存泄漏/async-await -> 8
- Prettier/ESLint/VS Code -> 9

## Response Template

Use this structure (adapt to question scope):

1. **规则**: bullet list of rules (bold the most important).
2. **示例**: JavaScript code block showing correct usage.
3. **禁止项**: bullet list of forbidden items or anti-patterns.

If the question is broad ("JS团队开发规范有哪些"):
- Provide a concise overview of all sections (1-2 lines each).
- Ask one follow-up question to narrow scope.

## Source of Truth

All normative content lives in `references/js_code_standards.md`. Keep this SKILL.md lean and update only routing or response format rules here.

## Maintenance

- When standards change, update `references/js_code_standards.md`.
- Keep headings stable so the keyword map stays accurate.
- If new sections are added, extend the keyword map accordingly.
