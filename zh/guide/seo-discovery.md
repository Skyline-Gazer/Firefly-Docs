# SEO 与内容发现

Firefly 开箱即提供完整的发现（Discovery）能力：带稳定多语言标识的 RSS/Atom 订阅、多语言 sitemap、规范链接（canonical URL）、`robots.txt`，以及一组面向 LLM 的导出接口。以下所有内容均在构建时生成，无需安装插件或配置第三方服务。

## 生成的内容面

| 地址 / 内容面 | 说明 | 隐藏文章是否排除 |
|---------------|------|------------------|
| `/rss.xml`、`/atom.xml` | RSS 2.0 与 Atom 订阅 | draft / private / unlisted / noindex |
| `/sitemap-index.xml` + `sitemap-*.xml` | Sitemap（由 `@astrojs/sitemap` 生成） | draft / private / unlisted / noindex，以及已关闭的页面 |
| `/robots.txt` | 爬虫规则 + sitemap 指针 | — |
| `/llms.txt` | LLM 友好站点地图（标题 + 链接） | draft / private / unlisted / noindex |
| `/llms-full.txt` | 全部公开文章的全文 LLM 导出 | draft / private / unlisted / noindex |
| `/posts/<slug>.md` | 每篇文章页面的原始 Markdown 镜像 | noindex（另见下方可见性规则） |
| `<link rel="canonical">` | 每个页面的规范链接 | — |

这里的"隐藏文章"指带有 `draft`、`private`、`noindex`、`unlisted` 任一发布标记的文章 — 见[文章可见性](./password)。所有标记默认为 `false`。

## 订阅标识（`urn:post:<id>:<locale>`）

每条订阅条目都携带稳定标识，而不是以链接作为身份：

- **RSS**：`<guid isPermaLink="false">urn:post:<declaredId>:<locale></guid>`
- **Atom**：`<id>urn:post:<declaredId>:<locale></id>`

语法为 `urn:post:<declaredId>:<locale>`，其中：

- **`declaredId`** 是文章 Frontmatter 中显式声明的 `id` 键。**没有任何回退**：slug、文件名或 URL 永远不会用作身份。标识必须符合 RFC 8141 — `A-Za-z0-9._~!$&'()*+,;=@-` 之外的字符必须百分号编码，字面 `:`（URN 组件分隔符）必须写作 `%3A`。百分号转义的十六进制位在输出时统一为大写。
- **`locale`** 是文章规范的小写 BCP-47 语言标签：取 Frontmatter 的 `lang`（设置时），否则继承站点语言（`siteConfig.lang`）。同一 URN 格式适用于**所有**语言，包括默认语言 — 不存在不带语言限定的形式。

```yaml
---
title: 我的第一篇文章
published: 2025-01-01
id: my-first-post        # 稳定标识；发布后请勿修改
lang: zh-CN              # 可选；省略时继承站点语言
---
```

### 构建期强制规则

以下情况构建会直接失败（诊断信息中会标明出错的源文件）：

| 失败 | 诊断 | 修复 |
|------|------|------|
| 可进订阅的文章没有 `id` | `FEED_DECLARED_ID_MISSING` | 添加稳定的 `id:` Frontmatter 键 |
| `id` 含未转义的 `:`、无效的百分号编码或禁止字符 | `FEED_URN_INVALID` | 对值做百分号编码 |
| `lang` 非空但不是合法的 BCP-47 标签 | `FEED_LOCALE_INVALID` | 使用规范标签（如 `zh-CN`、`en`）或省略该键 |
| 两篇文章解析出相同的百分号**解码后** (`id`, `locale`) 组合 | `FEED_URN_COLLISION` | 让标识在每种语言内唯一；诊断会列出两个源文件路径 |

冲突检测先解码百分号转义再比较，因此 `a%3Ab`、`a%3ab` 与解码后的 `a:b` 互为冲突 — 编码写法只是输出格式，不是漏洞。

## LLM 友好导出

### `/llms.txt`

按 [llms.txt 规范](https://llmstxt.org) 生成：站点标题、站点描述、主要页面（按[页面开关](./site#页面开关)过滤）与最近文章及链接。以 UTF-8 提供（带 BOM，避免 Windows 编辑器把 `.txt` 按本地编码解码导致乱码）。`/rss/` 与 `/atom/` 页面提供订阅的复制链接与最新文章预览；页脚默认提供两个订阅的快捷链接。

### `/llms-full.txt`

全文版配套导出：全部公开文章的标题 + 描述 + 完整 Markdown 正文，可一次性摄取整站内容。

### `/posts/<slug>.md`

每篇公开路由的文章都会在其 HTML 页面旁生成一份原始 Markdown 镜像（`/posts/<slug>/` 是 HTML 页面，`/posts/<slug>.md` 是镜像）。镜像以一段精简 Frontmatter 开头（`title`、`description`、`published`、`updated`、`category`、`tags`），后接原始 Markdown 源文。

镜像的准入规则与直链契约一致：

| 文章状态 | HTML 页面 | `.md` 镜像 |
|----------|-----------|------------|
| 普通 | ✅ | ✅ |
| `unlisted` | ✅（仅直链可达） | ✅ |
| `draft` | 仅开发预览 | 仅开发预览 |
| `private` | ❌ 永不 | ❌ 永不 |
| `noindex` | ✅ 但带 robots meta | ❌ **永不生成** |

`noindex` 的文章永远不生成镜像：静态 `.md` 文件没有响应头，HTML 页面上的 robots meta 保护不了它 — 唯一 fail-closed 的策略就是根本不生成该文件。

## Sitemap 与规范链接

Sitemap 生成在 `/sitemap-index.xml`（较大时拆分为多个 `sitemap-*.xml` 分片）。带 `draft`、`private`、`noindex`、`unlisted` 标记的文章在构建期被排除，通过 `siteConfig.pages` 关闭的页面同样被排除（例如 `pages.friends: false` 会移除 `/friends/`）。

每个页面都会输出规范链接（`<link rel="canonical">`，并同步到 `og:url` 与 `twitter:url`）。筛选视图（如 `/archive/?tag=…`、`/search?q=…`）会规范化到未筛选页面，查询串不会产生重复收录的 URL。

多语言站点通过 Frontmatter 的 `lang` 标识每篇文章的语言（见[订阅标识](#订阅标识-urnpostidlocale)）；省略时继承站点语言。

## robots.txt

`/robots.txt` 在构建时生成：

```
User-agent: *
Disallow: /archive/?tag=
Disallow: /archive/?category=
Disallow: /archive/?uncategorized=

Sitemap: https://example.com/sitemap-index.xml
```

空参数的筛选 URL 被禁止收录，sitemap 指针为绝对地址。`/_astro/` 等资源路径**刻意不**禁止 — 带哈希的资源及其 CSS/JS 可被爬取，并从 sitemap 引用。

## 子路径部署

站点部署在子路径下时（`BASE_URL=/blog/`），所有发现类 URL — 订阅链接、条目链接、sitemap 指针、规范链接 — 会自动加上基础路径前缀。见[部署指南](./deploy)。

## 搜索引擎提交

- **Google Search Console**：提交 `https://example.com/sitemap-index.xml`。
- **Bing 站长工具**：提交同样的 sitemap 地址（Bing 也会通过兼容 IndexNow 的订阅发现站点）。

提交 sitemap 只保证页面被*发现*；Firefly 不承诺任何排名 — 内容质量与上述发布标记决定最终收录范围。
