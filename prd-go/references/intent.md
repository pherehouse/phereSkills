# 意图对齐规范

用于在需求模糊、方向未定时快速收拢目标、边界与红线。

## 1. 模式

- **默认（对话内对齐）**：通过 1–2 轮追问补齐缺口，确认后直接按 [功能 PRD 规范](concise-prd.md) 编写，不生成 `intent.md` 文件。
- **落盘（按需）**：仅用户明确要求先输出一页纸意图文档时生成 `intent.md`。

## 2. 最小意图 4 要素（待决项按需补充）

1. **问题（Problem）**：谁在什么场景下遇到什么具体卡点。
2. **预期结果（Proposed Outcome）**：做到什么程度算完成，可观测结果是什么。
3. **影响对象与系统（Affected Users & Systems）**：涉及的角色、页面、接口、服务或数据。
4. **约束与不做范围（Constraints & Non-goals）**：合规、安全、性能红线，以及本期明确不做的内容。
- **待决项（Open Questions，可选）**：有未拍板的业务取舍时列出，无则省略。

## 3. 追问规则

- 先从已有材料提取已知要素，只问会改变方案、范围或验收的缺口。
- 每次只问 1–2 个关键问题，并附推荐选项。
- 不在意图阶段深挖字段、文案或局部交互细节。

## 4. 一页纸 Intent 模板（仅落盘模式使用）

严格控制在一页纸以内，不写界面细节和技术实现：

```markdown
---
title: 功能/主题 Intent
type: intent
author: 发起人或团队
date: YYYY-MM-DD
status: draft
summary: 一句话说明核心意图与预期结果。
---

# Intent: 标题

## 1. 问题（Problem）
- 当前卡点与缺失能力。

## 2. 预期结果（Proposed Outcome）
- Outcome 1：可验证的用户或系统结果。
- Outcome 2：业务目标（无基线时不虚构数字）。

## 3. 影响对象与系统（Affected Users & Systems）
- 影响用户：
- 关联系统/模块：

## 4. 约束与本期不做（Constraints & Non-goals）
- 硬约束：
- 本期不做：

## 5. 待决项（Open Questions）
- 待拍板事项（无待决项时删除本章）。
```

`status` 取值：`draft`、`review`、`accepted`。
