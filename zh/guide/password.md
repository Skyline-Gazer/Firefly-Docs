# 文章可见性（原「文章加密」）

自 Suntory 6.17.0（L5 精简批次，F-34 移除）起，**文章密码加密功能已移除**。构建期 AES-256-GCM 加密管线（`crypto-utils.ts`、`EncryptedContent.astro`、`EncryptedPost.astro`）及其客户端 Web Crypto 解密已从产品中删除。

本页说明替代机制，以及此前使用 `password` / `passwordHint` 的文章如何迁移。

## 移除行为（fail closed）

旧加密键不会被静默剥离、自动解密或自动发布：

- 任何 Front-matter 中仍含 `password`、`passwordHint` 或 `encrypted` 的文章都会**使构建失败**，报 `LEGACY_ENCRYPTION_FORBIDDEN` 错误，并指明违规的键与路由。
- 内容 schema 同样拒绝未知的发布状态：文章要么正常发布，要么完全不发布。

## 发布标志（替代机制）

四个可选的 Front-matter 布尔值现在控制可见性，默认均为 `false`：

| 标志 | 行为 |
|------|------|
| `draft` | 不构建、不渲染——与之前一致 |
| `private` | 任何地方都不构建、不渲染（最严格） |
| `noindex` | 页面在直接 URL 上**正常渲染**，但不进入 sitemap、RSS/Atom、`llms.txt`、`/api/allPostMeta.json` 与搜索索引（Pagefind）；页面输出 `<meta name="robots" content="noindex, noarchive">` |
| `unlisted` | 页面在直接 URL 上**正常渲染**（HTTP 200），但在文章列表、`/archive/`、`/categories/`、`/tags/`、`/series/`、订阅源、`allPostMeta.json`、sitemap、`llms.txt` 与 Pagefind 中均无条目 |

```yaml
---
title: 内部笔记
published: 2026-01-01
unlisted: true
---
```

这些标志都不做任何加密——使用它们的内容在仓库源码中仍然可读，与旧 `password` 字段的情况相同。不要在仓库中存放真正敏感的信息。

## 迁移此前加密的文章

1. **移除旧键。** 删除文章 Front-matter 中的 `password`、`passwordHint` 与 `encrypted`。保留任意一个都会使构建失败并报 `LEGACY_ENCRYPTION_FORBIDDEN`——错误信息会指出该文件的路由，方便定位。
2. **正常发布或限制可见性。** 若内容可以公开，作为普通文章重新发布。若不希望出现在列表与搜索中，添加上述发布标志之一（`private` 完全隐藏；`unlisted` 保留直接 URL 可访问）。
3. **或将文件移入隔离目录。** 把文章移动到 `src/content/_quarantine/`（如不存在可自行创建）。该目录下的文件不参与内容构建。仓库的 `quarantine-bad-posts` 工具也可以自动把含旧 `password:` 键的文章移动过去；该工具不跟随符号链接，并在移动任何文件前强制 `realpath` 包含在校验（内容根目录之内），且绝不覆盖已存在的隔离副本。
4. **迁移受保护的相册。** 相册功能已在同一精简批次中移除，旧相册的 `password` / `passwordHint` 字段不复存在。升级前请把仍需要的相册内容迁移到普通文章（可选加发布标志）。

::: tip
回退到旧版 Firefly 可以恢复加密功能，但在 Suntory 线上这是一次破坏性变更：升级后必须先移除旧键，构建才能成功。不存在自动解密路径——仓库中存储的内容从未被加密过，只有构建产物是密文。
:::

::: warning
旧 `password` 字段是防君子机制，不是安全边界：密码以明文写在 Front-matter 中，可从仓库与 git 历史读出。替代的发布标志属于同类屏障——它们控制渲染与索引，不控制对仓库内容的访问。
:::
