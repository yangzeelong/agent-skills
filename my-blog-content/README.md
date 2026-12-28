# my-blog 内容操作 Skill

通用 Agent Skills 格式，可导入支持 `SKILL.md` 的 Agent 工具。

本 Skill 面向 Jekyll 静态博客的内容操作，以 `yangzeelong/my-blog` 为实例，涵盖文章增删改查、文件名与 front matter 规范、分类白名单、格式校验和发布确认。核心思路是：**内容就是 `_posts/` 下的 Markdown 文件，把约定写成可执行校验，本地和 CI 共用同一份脚本。**

## 安装

将整个 `my-blog-content` 目录放入目标 Agent 软件的 skills 目录，或通过该软件的 Skill 导入功能选择此目录/压缩包。若软件只接受单文件，可单独导入 `SKILL.md`。

不同 Agent 产品的安装目录和启用方式不同，请按目标软件的 Skill 导入说明操作。

## 依赖

| 依赖 | 用途 | 是否必需 |
|---|---|---|
| 博客仓库本地 clone | 读写 `_posts/` | 是 |
| Ruby | 运行 `tools/validate-posts.rb` | 本地校验需要；CI 由 `ruby/setup-ruby@v1` 提供 |
| `gh` CLI | 确认部署状态 | 确认上线时需要 |

校验脚本随博客仓库分发，无需额外安装，也不依赖任何 gem。

## 配套文件

本 Skill 需要博客仓库里存在以下文件才能完整工作：

| 文件 | 作用 |
|---|---|
| `AGENTS.md` 第 4 节 | agent 协作约定 |
| `HARNESS.md` 第 7 节 | 部署确认规则；`SKILL.md` 的「发布与确认」是其摘要 |
| `tools/validate-posts.rb` | 本地与 CI 共用的校验脚本 |
| `.github/workflows/validate-posts.yml` | PR 阶段强制校验 |
| `_data/topics.yml` | 分类白名单 |
| `admin/config.yml` | front matter 字段定义 |

## 适用范围

适用于内容操作：写文章、改文章、删文章、查文章、加分类、确认上线。

不适用于：改站点样式、改 layout、改部署配置。那些属于代码改动，走项目 `AGENTS.md` 的通用规范。

## 可移植性

这是一个项目特定的 Skill，不是通用规范。但其中两样东西可以复用到其他 Jekyll 博客：

1. **校验脚本模式**：把文件名、front matter、分类白名单的约定写成可执行检查，本地和 CI 共用。
2. **删除策略**：用 `published: false` 软删除，避免公开 URL 直接 404。

`SKILL.md` 末尾的「适配其他博客」一节列出了换博客时需要改的具体位置。
