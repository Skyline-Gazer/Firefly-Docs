# Post Visibility (formerly Encryption Post)

As of Suntory 6.17.0 (L5 trim, F-34 removal), **post password encryption has been removed**. The AES-256-GCM build-time encryption pipeline (`crypto-utils.ts`, `EncryptedContent.astro`, `EncryptedPost.astro`) and its client-side Web Crypto decryption have been deleted from the product.

This page explains what replaced it and how to migrate posts that previously used `password` / `passwordHint`.

## Removal behavior (fail closed)

Legacy encryption keys are never silently stripped, auto-decrypted, or auto-published:

- Any post whose Front-matter still contains `password`, `passwordHint`, or `encrypted` **fails the build** with a `LEGACY_ENCRYPTION_FORBIDDEN` error naming the offending key and route.
- The content schema also rejects unknown publication states: posts are published plainly or not at all.

## Publication flags (replacements)

Four optional Front-matter booleans now control visibility. All default to `false`:

| Flag | Behavior |
|------|----------|
| `draft` | Never built, never rendered — same as before |
| `private` | Never built or rendered anywhere (strictest flag) |
| `noindex` | The page **renders** at its direct URL, but is excluded from the sitemap, RSS/Atom feeds, `llms.txt`, `/api/allPostMeta.json`, and search (Pagefind); a `<meta name="robots" content="noindex, noarchive">` is emitted |
| `unlisted` | The page **renders** at its direct URL (HTTP 200), but has zero entries in post listings, `/archive/`, `/categories/`, `/tags/`, `/series/`, feeds, `allPostMeta.json`, the sitemap, `llms.txt`, and Pagefind |

```yaml
---
title: Internal note
published: 2026-01-01
unlisted: true
---
```

None of these flags encrypt anything — content stored with them is readable in the repository source, exactly as the old `password` field was. Do not store truly sensitive material in the repository.

## Migrating previously encrypted posts

1. **Remove the legacy keys.** Delete `password`, `passwordHint`, and `encrypted` from the post's Front-matter. Keeping any of them fails the build with `LEGACY_ENCRYPTION_FORBIDDEN` — the error names the file's route so it is easy to locate.
2. **Publish plainly or restrict visibility.** If the content may be public, republish it as a normal post. If it should stay out of listings and search, add one of the publication flags above (`private` hides it entirely; `unlisted` keeps the direct URL working).
3. **Or quarantine the file.** Move the post to `src/content/_quarantine/` (create the directory if needed). Files there are excluded from the content build. The repository's `quarantine-bad-posts` tooling can also move legacy `password:` posts there automatically; it refuses to follow symlinks and enforces `realpath` containment inside the content root before moving any file, and never overwrites an existing quarantine copy.
4. **Migrate protected photo albums.** The gallery feature was removed in the same trim batch; the old album `password` / `passwordHint` fields no longer exist. Move any album content you still need into regular posts (optionally with a publication flag) before upgrading.

::: tip
Rolling back to an older Firefly version will restore the encryption feature, but the removal is a breaking change on the Suntory line: once upgraded, posts must have the legacy keys removed before the build will succeed. There is no auto-decryption path — content was never stored encrypted in the repository, only in the build output.
:::

::: warning
The old `password` field was a politeness barrier, not a security boundary: the password sat in plaintext in the Front-matter and was readable from the repository and its git history. The replacement publication flags are the same kind of barrier — they control rendering and indexing, not access to repository content.
:::
