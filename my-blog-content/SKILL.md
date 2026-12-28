---
name: my-blog-content
description: Use when creating, reading, updating, or deleting posts in the yangzeelong/my-blog Jekyll blog, or when asked to write, publish, edit, or remove an article there. Covers post file naming, front matter schema, category whitelist, validation, and deployment confirmation.
---

# my-blog 内容操作

## 何时使用

用户要求对博客做以下任一操作时：

- 写新文章、发布文章
- 修改已有文章
- 删除文章
- 查询、列出文章
- 新增分类
- 确认文章是否已上线

不适用于：改站点样式、改 layout、改部署配置。那些属于代码改动，走项目 `AGENTS.md` 的通用规范。

## 实例配置（按需修改）

本 Skill 以 `yangzeelong/my-blog` 为实例。换博客时按下表替换。

| 项 | 当前值 |
|---|---|
| 仓库 | `yangzeelong/my-blog` |
| 站点 | https://yangzeelong.github.io/my-blog/ |
| 生成器 | Jekyll |
| 部署 | GitHub Pages，push 到 `main` 触发 |
| 内容目录 | `_posts/` |
| 分类白名单 | `_data/topics.yml` |
| 校验脚本 | `tools/validate-posts.rb` |
| 校验 workflow | `.github/workflows/validate-posts.yml` |
| 部署 workflow | `.github/workflows/pages.yml` |
| 内容管理 UI | Decap CMS（`/admin/`）；agent 默认走文件/git，如需通过 CMS 操作，遵循 `AGENTS.md` §4.2 |

本地 clone 路径因机器而异，不写死。agent 应在博客仓库根目录操作；若当前工作目录不是仓库根目录，先向用户确认路径。

## 核心认知

**内容就是 `_posts/` 下的 Markdown 文件，没有数据库、没有内容 API。**

所以增删改查 = 操作 Markdown 文件 + git 提交。不要去找什么接口。

## 文章规范

### 文件名

```
_posts/YYYY-MM-DD-slug.md
```

- 日期前缀必须与 front matter 的 `date` 日期部分一致
- `slug` 仅限小写字母、数字、连字符
- 中文标题必须显式给英文 slug，不要自动转拼音

### front matter

```yaml
---
layout: post
title: "文章标题"
date: 2026-12-29 15:00:00 +0800
description: "摘要，可选"
categories: [engineering]
series: "NexusFlow"
tags: [C++, 性能优化]
---
```

| 字段 | 必填 | 约束 |
|---|---|---|
| `layout` | 是 | 固定 `post` |
| `title` | 是 | 非空 |
| `date` | 是 | `YYYY-MM-DD HH:mm:ss +0800`，时区必须 +0800 |
| `description` | 否 | 摘要 |
| `categories` | 是 | 非空，且必须来自白名单 |
| `series` | 否 | 自由填写 |
| `tags` | 否 | 自由填写 |
| `published` | 否 | 设为 `false` 即软删除 |

### 分类白名单

来自 `_data/topics.yml`，**不要自造分类**：

| category | 中文名 | 覆盖范围 |
|---|---|---|
| `llm` | 大语言模型 | 模型原理、训练微调、RAG、Agent、推理部署 |
| `engineering` | 工程实践 | C++、Python、模型部署、边缘计算、性能优化 |
| `thinking` | 技术思考 | 学习记录、技术观点 |
| `projects` | 项目记录 | 个人项目、工具开发、过程复盘 |

## 操作流程

### 增：写新文章

1. 确认标题、slug、分类、标签、内容要点。缺 slug 就问用户，不要猜拼音。
2. 新建 `_posts/YYYY-MM-DD-slug.md`，日期用当天。
3. 写 front matter，字段按上表。
4. 写正文，中文为主，代码块带语言标识。
5. 跑校验：`ruby tools/validate-posts.rb`
6. 通过后提交。默认开分支提 PR；用户明确说直接 push 才 push main。

**不要覆盖已存在的文件。** 同名文件存在就报错并问用户。

### 改：更新文章

1. 先读目标文件，确认当前内容。
2. 只改用户要求的字段或段落，不要顺手重写其他部分。
3. **不要随意改 `date` 或文件名**，两者都影响公开 permalink。
4. 跑校验，提交。

### 删：删除文章

默认软删除：

```yaml
published: false
```

文件保留，URL 失效，可恢复。

只有用户明确说「永久删除」「删掉文件」时才硬删。硬删会让公开 URL 直接 404。

### 查：列出或搜索文章

直接读 `_posts/` 目录，或按 front matter 过滤。没有索引需要同步。

## 校验

```bash
cd <本地 clone 路径>
ruby tools/validate-posts.rb
```

通过时输出 `OK: N 篇文章通过校验`，退出码 0。有错时逐条列出，退出码 1。

Windows 未安装 Ruby 时可用 WSL：

```bash
wsl -d <发行版名> -- bash -lc 'cd /mnt/c/<路径> && ruby tools/validate-posts.rb'
```

注意：PowerShell 里 `$?` 只表示上一条命令成功/失败，取原生程序退出码用 `$LASTEXITCODE`。

### 常见报错

下表不是全集，以脚本实际输出为准。

| 报错 | 修法 |
|---|---|
| 文件名应为 YYYY-MM-DD-slug.md | 改成小写英文短横线 |
| 缺少 front matter，文件必须以 --- 开头 | 在文件第一行补 `---` |
| front matter 未闭合，缺少结束的 --- | 在 front matter 末尾补 `---` |
| front matter 不是键值映射 | front matter 必须是 `key: value` 形式 |
| 缺少必填字段 title | 补上 |
| layout 必须是 post | 改成 post |
| date 格式应为 … | 补全时间和 +0800 时区 |
| date 的日期部分 X 与文件名 Y 不一致 | 统一两处日期 |
| 未知分类 "xxx" | 用白名单里的值 |
| categories 不能为空 | 补上 |
| front matter YAML 解析失败 | 按提示行号修引号等 |

## 新增分类

顺序不能反：

1. 改 `_data/topics.yml` 加一条
2. 改 `admin/config.yml` 的 `categories` options 加一项
3. 再写文章

只改第 1 步的话，Decap CMS 里选不到新分类。

## 发布与确认

```
改文件 → 校验 → commit + push → 开 PR → Validate posts → 合并到 main → Pages 部署 → 确认
```

确认命令：

```bash
gh run list --workflow validate-posts.yml --branch main --limit 1
gh run list --workflow pages.yml --branch main --limit 1
```

**两个都 success 才能说「已上线」。** 只 push 成功不等于部署成功。

部署确认规则以博客仓库 `HARNESS.md` 第 7 节为准，本节是摘要。

## 禁止事项

- 不要自造分类，除非先改 `_data/topics.yml` 和 `admin/config.yml`
- 不要随意改已有文章的 `date` 或文件名
- 不要硬删文章，除非用户明确要求
- 不要覆盖已存在的文章文件
- 不要改 `_config.yml`、layout、`pages.yml`（那是代码改动，不是内容操作）
- 不要声称已部署，除非 Pages workflow 真的 success
- 不要引入 gem 或构建步骤

## 适配其他博客

换一个 Jekyll 博客时，按以下顺序改：

1. **实例配置表**：替换仓库、站点、内容目录。本地 clone 路径由使用者自行确认。
2. **分类白名单**：读目标仓库的 `_data/topics.yml`（或等价文件），替换表格内容。若目标博客没有分类白名单，删掉这条校验规则。
3. **front matter 字段**：读目标仓库的 `admin/config.yml` 或现有文章，确认字段名和必填性。不同博客可能用 `category` 而非 `categories`，或用 `permalink` 自定义 URL。
4. **校验脚本**：把 `tools/validate-posts.rb` 复制过去，改 `POSTS_DIR`、`TOPICS_FILE`、`FILENAME_RE`、`DATE_RE` 四个常量，以及 `REQUIRED`（必填字段列表）、layout 校验里的 `"post"` 字面量，和分类字段名（脚本读 `fm["categories"]`，目标博客若用 `category` 需同步改）。脚本只用 Ruby 标准库，无需装 gem。
5. **校验 workflow**：复制 `.github/workflows/validate-posts.yml`，确认 `paths` 过滤和 Ruby 版本。
6. **删除策略**：确认目标博客是否支持 `published: false`。Jekyll 原生支持；其他生成器需核实。

校验脚本的核心模式是可复用的：**把「文件名 + front matter + 分类白名单」的约定写成可执行检查，本地和 CI 共用同一份脚本**。这个模式适用于任何基于文件的静态站点。
