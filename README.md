# personal-skills

自用论文写作与通用 Agent Skill 集合，按标准 Skill 目录结构组织，可直接复制到任意项目的 `.agents/skills/` 或全局 `~/.gemini/config/skills/` 下使用。

## 包含的 Skills

| Skill 目录 | 用途说明 |
| :--- | :--- |
| `academic-clarity-refactor/` | 中英文学术论文逻辑重构、去 AI 味、术语/缩写分级治理、标题规范与四阶段样板先行工作流（含中英文参考手册） |
| `grill-me/` | 结构化需求与方案访谈（逐枝拆解决策树、一次一问、每问附推荐方案） |
| `find-skills/` | 发现与检索可安装的 Agent Skills |
| `systematic-debugging/` | 系统化根因排查与调试工作流 |

## 快速复用

- **单项目复用**：将所需 skill 目录复制到目标仓库根目录的 `.agents/skills/` 下。
- **全局复用**：复制到 `~/.gemini/config/skills/`（或对应 Agent CLI 的全局 skills 目录）下。
