# nasboost-posts

NASBoost 多语种文章归档仓库。由内容分发系统自动写入，**请勿手工编辑**（手工修改会在下次分发时被覆盖）。

- 主站：<https://www.nasboost.com>
- 分发系统源码：`nasboost-site/distributor`（Go）

## 一、仓库用途

本仓库是 NASBoost 主站文章的**镜像归档**，承担两个职责：

1. **canonical 反链**：每篇文章的 front matter 中 `canonical_url` 指回主站原始地址，向搜索引擎声明主站为权威来源，避免镜像页与主站竞争排名。
2. **内容归档与下游消费**：供静态站点生成器（Hugo / Astro / VitePress 等）或第三方服务按目录结构直接读取 Markdown。

> GitHub 页面本身对 SEO 权重贡献有限（`github.com` 域名 + robots 策略），真正价值在于 canonical 反链与内容长期归档。

## 二、目录结构

```
nasboost-posts/
├── README.md                 # 本文件
├── articles/                 # 日语文章（Zenn 专用，Zenn front matter）
│   └── {slug}.md
└── posts/                    # 其余 6 个语种（GitHub front matter）
    ├── en/{slug}.md
    ├── de/{slug}.md
    ├── es/{slug}.md
    ├── fr/{slug}.md
    ├── ko/{slug}.md
    └── vi/{slug}.md
```

### 为什么 `ja` 单独放在 `articles/`

Zenn 没有独立发布 API，只能通过绑定 GitHub 仓库、读取 `articles/` 目录实现自动发布。
因此 `ja` 文章由 Zenn 适配器写入 `articles/`，使用 Zenn 要求的 front matter；
其余 6 个语种由 GitHub 适配器写入 `posts/{lang}/`，使用通用 front matter。
两者**互不重叠**，避免同一文件出现两套 front matter 冲突。

## 三、语种与目录映射

| 语种 | 目录 | front matter 规范 | 写入方 |
|---|---|---|---|
| `ja` | `articles/` | Zenn | Zenn 适配器 |
| `en` | `posts/en/` | GitHub | GitHub 适配器 |
| `de` | `posts/de/` | GitHub | GitHub 适配器 |
| `es` | `posts/es/` | GitHub | GitHub 适配器 |
| `fr` | `posts/fr/` | GitHub | GitHub 适配器 |
| `ko` | `posts/ko/` | GitHub | GitHub 适配器 |
| `vi` | `posts/vi/` | GitHub | GitHub 适配器 |

## 四、front matter 规范

### 4.1 `posts/{lang}/` —— GitHub front matter

```yaml
---
title: "NAS-Mainboard nach Workload auswählen (5 Szenarien)"
lang: "de"
slug: "how-to-choose-a-nas-motherboard-by-workload-5-scenarios"
canonical_url: "https://www.nasboost.com/de/how-to-choose-a-nas-motherboard-by-workload-5-scenarios/"
tags: ["NAS", "Mainboard", "Hardware"]
---
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `title` | string | 文章标题，与主站一致 |
| `lang` | string | 语种代码（`en`/`de`/`es`/`fr`/`ko`/`vi`） |
| `slug` | string | 文章 slug，与文件名一致 |
| `canonical_url` | string | 主站原始地址，**必填**，用于 canonical 反链 |
| `tags` | string[] | 标签，可为空（为空时该行省略） |

### 4.2 `articles/` —— Zenn front matter

```yaml
---
title: "ワークロード別にNASマザーボードを選ぶ（5シナリオ）"
emoji: "🖥️"
type: "tech"
topics: ["nas", "hardware", "motherboard"]
published: true
---
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `title` | string | 文章标题 |
| `emoji` | string | Zenn 封面 emoji |
| `type` | string | 固定 `tech` |
| `topics` | string[] | 至少 1 个，为空时自动兜底补 `nas` |
| `published` | bool | 固定 `true`（自动发布） |

## 五、canonical 策略

所有文章正文均为**主站内容的完整镜像**，但通过 `canonical_url` 声明主站为原始来源：

```
主站（权威）  https://www.nasboost.com/{lang}/{slug}/
   ↑ canonical_url
镜像（本仓库） posts/{lang}/{slug}.md
```

搜索引擎抓取镜像页时，会依据 canonical 将权重归并到主站，避免重复内容惩罚。

## 六、自动分发机制

### 6.1 数据流

```
主站 WordPress（Polylang 多语言）
   ↓ RSS Feed（按语种）
分发系统 distributor（Go）
   ↓ 幂等判断（content_hash = sha256(title + "\n" + markdown)）
GitHub Contents API（PUT /repos/{owner}/{repo}/contents/{path}）
   ↓
本仓库 posts/{lang}/{slug}.md
```

### 6.2 幂等策略

分发系统为每篇文章 × 每个平台维护一条 `dist_target` 记录，含 `content_hash`：

| 现有状态 | 内容哈希 | 动作 |
|---|---|---|
| `pending` / `failed` | — | 新建（`Create`） |
| `success` / `skipped` | 与当前一致 | 跳过（不产生 commit） |
| `success` / `skipped` | 与当前不同 | 更新（`Update`，先取 sha 再 PUT） |

因此**重复运行不会产生重复 commit**，只有主站内容实际变更时才会更新文件。

### 6.3 写入方式

通过 GitHub Contents API 写入：

- 新建：`PUT /repos/{owner}/{repo}/contents/{path}`，不带 `sha`
- 更新：先 `GET` 取现有 `sha`，再 `PUT` 带 `sha`

> **已知限制**：多个任务并发写同一仓库时，`GET sha → PUT` 存在竞态，后写入者会收到
> `409 is at <new_sha> but expected <old_sha>`。当前通过串行重跑规避，后续将在适配器内加重试/互斥。

## 七、当前归档状态

| 语种 | 目录 | 已归档篇数 |
|---|---|---|
| `ja` | `articles/` | 7 |
| `en` | `posts/en/` | 1 |
| `de` | `posts/de/` | 1 |
| `es` | `posts/es/` | 1 |
| `fr` | `posts/fr/` | 1 |
| `ko` | `posts/ko/` | 1 |
| `vi` | `posts/vi/` | 1 |

> 归档策略：每个语种仅保留**最新一篇**文章，历史文章不回溯分发。

## 八、注意事项

1. **请勿手工编辑本仓库文件**：所有 `posts/` 与 `articles/` 下的文件均由分发系统生成，手工修改会在下次内容变更时被覆盖。
2. **不要重命名目录**：目录名是分发系统的写入路径约定，重命名会导致重复创建。
3. **不要删除 `canonical_url`**：这是本仓库存在的核心价值。
4. 如需修正文章内容，请修改**主站**原文，分发系统会在下次运行时同步更新。

## 九、相关链接

- 主站：<https://www.nasboost.com>
- Zenn 主页：<https://zenn.dev/>
- GitHub Contents API 文档：<https://docs.github.com/rest/repos/contents>
