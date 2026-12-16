# 多 Agent 协同开发 Skill

通用 Agent Skills 格式，可导入支持 `SKILL.md` 的 Agent 工具。

本 Skill 自包含，涵盖多 Agent 协作中的角色职责、工作流程、技术决策、文档维护、任务交接、测试验证和交付要求，不依赖 Notion 或其他外部知识库。

## 安装

将整个 `multi-agent-software-development` 目录放入目标 Agent 软件的 skills 目录，或通过该软件的 Skill 导入功能选择此目录/压缩包。若软件只接受单文件，可单独导入 `SKILL.md`。

不同 Agent 产品的安装目录和启用方式不同，请按目标软件的 Skill 导入说明操作。

## 项目级配置

Skill 提供跨项目通用协作规范。具体项目的技术栈、目录、构建命令、分支策略、文档位置和工具权限，应由项目级指令（例如 `AGENTS.md`）说明。项目可使用 Notion、GitHub、GitLab Wiki、本地 Markdown 或其他知识管理方式；无需访问任何特定平台即可理解和执行本 Skill。
