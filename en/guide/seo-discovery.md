# SEO & Discovery

Firefly ships a complete discovery surface out of the box: RSS/Atom feeds with stable per-locale identities, a multilingual sitemap, canonical URLs, a `robots.txt`, and a set of LLM-friendly exports. Everything below is generated at build time — no plugins to install or third-party services to configure.

## Generated surfaces

| URL / surface | What it is | Excluded for hidden posts? |
|---------------|------------|----------------------------|
| `/rss.xml`, `/atom.xml` | RSS 2.0 and Atom feeds | draft / private / unlisted / noindex |
| `/sitemap-index.xml` + `sitemap-*.xml` | Sitemap (via `@astrojs/sitemap`) | draft / private / unlisted / noindex, plus disabled pages |
| `/robots.txt` | Crawler rules + sitemap pointer | — |
| `/llms.txt` | LLM-friendly site map (titles + links) | draft / private / unlisted / noindex |
| `/llms-full.txt` | Full-text LLM export of every listed post | draft / private / unlisted / noindex |
| `/posts/<slug>.md` | Raw-markdown mirror of each post page | noindex (plus the visibility rules below) |
| `<link rel="canonical">` | Canonical URL on every page | — |

"Hidden posts" here means posts carrying one of the publication flags `draft`, `private`, `noindex` or `unlisted` — see [Post Visibility](./password). All flags default to `false`.

## Feed identity (`urn:post:<id>:<locale>`)

Every feed entry carries a stable identity instead of a link-as-identity:

- **RSS**: `<guid isPermaLink="false">urn:post:<declaredId>:<locale></guid>`
- **Atom**: `<id>urn:post:<declaredId>:<locale></id>`

The grammar is `urn:post:<declaredId>:<locale>`, where:

- **`declaredId`** is the explicit frontmatter `id` key of the post. There is **no fallback**: a slug, filename, or URL is never used as identity. The identifier must be RFC 8141-safe — characters outside `A-Za-z0-9._~!$&'()*+,;=@-` must be percent-encoded, and a literal `:` (the URN component separator) must be written as `%3A`. Percent-escape hex digits are canonicalized to uppercase in the output.
- **`locale`** is the post's canonical lowercase BCP-47 language tag: the frontmatter `lang` when set, otherwise the site language (`siteConfig.lang`). The same URN format applies to **all** locales, including the default — there is no unqualified form.

```yaml
---
title: My First Post
published: 2025-01-01
id: my-first-post        # stable identity; do not change after publishing
lang: zh-CN              # optional; omit to inherit the site locale
---
```

### Rules the build enforces

The build fails closed (with an actionable diagnostic naming the source file) when:

| Failure | Diagnostic | Fix |
|---------|-----------|-----|
| A feed-eligible post has no `id` | `FEED_DECLARED_ID_MISSING` | Add a stable `id:` frontmatter key |
| The `id` contains an unescaped `:`, invalid percent-encoding or forbidden characters | `FEED_URN_INVALID` | Percent-encode the value |
| The `lang` value is non-blank but not a well-formed BCP-47 tag | `FEED_LOCALE_INVALID` | Use a canonical tag (e.g. `zh-CN`, `en`) or omit the key |
| Two posts resolve to the same percent-**decoded** (`id`, `locale`) pair | `FEED_URN_COLLISION` | Make identities unique per locale; both source paths are named |

The collision check decodes percent-escapes first, so `a%3Ab`, `a%3ab` and the decoded `a:b` all collide — the encoded spelling is only output formatting, never a loophole.

## LLM-friendly exports

### `/llms.txt`

Generated following the [llms.txt spec](https://llmstxt.org): site title, site description, key pages (filtered by the [page toggles](./site#page-toggles)) and recent posts with links. Served as UTF-8 (with a BOM so editors on Windows decode it correctly). `/rss/` and `/atom/` pages provide copy-link previews of the feeds; the footer links both by default.

### `/llms-full.txt`

The full-content companion: every publicly listed post, title + description + complete markdown body, suitable for ingesting a whole site in one request.

### `/posts/<slug>.md`

Every publicly routed post emits a raw-markdown mirror next to its HTML page (`/posts/<slug>/` renders HTML, `/posts/<slug>.md` is the mirror). The mirror starts with a minimal frontmatter block (`title`, `description`, `published`, `updated`, `category`, `tags`) followed by the raw markdown source.

Mirror eligibility follows the direct-URL contract:

| Post state | HTML page | `.md` mirror |
|------------|-----------|--------------|
| Normal | ✅ | ✅ |
| `unlisted` | ✅ (direct URL only) | ✅ |
| `draft` | dev preview only | dev preview only |
| `private` | ❌ never | ❌ never |
| `noindex` | ✅ but robots meta | ❌ **never emitted** |

`noindex` posts never get a mirror: a static `.md` file carries no response headers, so the HTML page's robots meta cannot protect it — the only fail-closed policy is not to emit the file at all.

## Sitemap & canonical URLs

The sitemap is generated at `/sitemap-index.xml` (split into `sitemap-*.xml` shards when large). Posts flagged `draft`, `private`, `noindex` or `unlisted` are excluded at build time, as are pages turned off via `siteConfig.pages` (e.g. `pages.friends: false` removes `/friends/`).

Every page emits a canonical URL (`<link rel="canonical">`, mirrored into `og:url` and `twitter:url`). Filter views such as `/archive/?tag=…` and `/search?q=…` canonicalize to the unfiltered page, so query strings never create duplicate indexed URLs.

Multilingual sites identify each post's language through the frontmatter `lang` (see [feed identity](#feed-identity-urnpostidlocale)); omit it to inherit the site language.

## robots.txt

`/robots.txt` is generated at build time:

```
User-agent: *
Disallow: /archive/?tag=
Disallow: /archive/?category=
Disallow: /archive/?uncategorized=

Sitemap: https://example.com/sitemap-index.xml
```

Filter URLs with empty parameters are disallowed, and the sitemap pointer is absolute. Asset paths such as `/_astro/` are deliberately **not** disallowed — hashed assets and their CSS/JS are crawlable and referenced from the sitemap.

## Subpath deployments

If the site is deployed under a subpath (`BASE_URL=/blog/`), all discovery URLs — feed links, GUID-free item links, the sitemap pointer, canonical URLs — are prefixed with the base path automatically. See [Deployment Guide](./deploy).

## Search engine submission

- **Google Search Console**: submit `https://example.com/sitemap-index.xml`.
- **Bing Webmaster Tools**: submit the same sitemap URL (Bing also discovers many sites through IndexNow-compatible feeds).

Submitting the sitemap gets pages *discovered*; Firefly makes no ranking guarantees — content quality and the publication flags above determine what is indexed.
