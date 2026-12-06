# phereSkills

个人打磨并开源的 AI Agent Skills 集合，聚焦 AI 产品经理与产研协作工作流。

## 包含的 Skills

### `prd-go`
面向 AI 产品与数字产品的 PRD 编写、补全与审核技能，让人（产品、UI、开发、测试）和 AI Agent 都能直接接手。

**核心特性**：
- **自适应意图门禁**：需求模糊时先核对 4 项最小意图（问题、预期结果、影响对象与系统、约束与不做范围），默认对话内对齐、不额外生成垃圾文件；需要时可落盘一页纸 `intent.md`。
- **EARS 需求语法 + 编号验收**：统一用 EARS 5 类句式拆分全局约束、正常触发（When）、持续状态（While）、异常兜底（If...then）与配置差异（Where），禁用模糊词，验收标准带唯一编号（`AC-x`），并要求写清存量数据与进行中任务兼容。
- **确定性与概率性分离**：涉及大模型 / Agent 能力时自动叠加 `ai-prd.md`，补充人工确认（HITL）与可逆性、延迟/步数/降级预算，以及 `EVAL-x` 评测样例表。
- **顺应大模型注意力与 Obsidian 友好**：主 PRD 与功能 PRD 拆层、统一轻量 YAML 元数据、Skill 三层渐进式披露。

## 快速安装

### 方式一：直接让 Agent 自动安装（推荐）
把下面这句话发给你的 Agent（Claude Code、Antigravity、Codex、Cursor，以及 WorkBuddy、豆包工作、千问办公等支持 Skill 的工具）：

```text
帮我安装这个 Skill：https://github.com/pherehouse/phereSkills
```

### 方式二：手动克隆安装
```bash
git clone https://github.com/pherehouse/phereSkills.git
cp -R phereSkills/prd-go ~/.agents/skills/prd-go
```

## 目录结构

```text
phereSkills/
└── prd-go/
    ├── SKILL.md                    # 入口：共同原则、意图检查与场景路由
    ├── agents/
    │   └── openai.yaml             # 展示元数据与默认调用提示
    └── references/
        ├── intent.md               # 按需加载：最小意图 4 要素访谈与一页纸模板
        ├── concise-prd.md          # 默认加载：通用功能 PRD（EARS + AC-x + 存量兼容）
        ├── ai-prd.md               # 叠加加载：AI/Agent 补充规范（HITL、预算降级、EVAL-x）
        └── full-prd.md             # 按需加载：主 PRD（产品总纲、全局规则 G-x 与功能索引）
```

## License

MIT
