# Theme Integration & Performance

This guide covers two related topics: the `suntory-theme` Astro integration (site YAML config validation and page-bundle attachment publication) and the build performance machinery (content-hash pre-check, CI caching, and the frozen performance budget).

## suntory.config.yaml

Firefly validates an optional `suntory.config.yaml` file at the project root through the `suntory-theme` Astro integration. The file is strict-schema validated (YAML 1.2): unknown keys fail the build with a `CONFIG_UNKNOWN_KEY` diagnostic, and invalid values fail with `CONFIG_SCHEMA`, both naming the offending path — values are never echoed in the error output.

```yaml
site:
  title: My Site          # required, non-empty
  description: About me   # optional
  timeZone: UTC           # optional, default UTC

locales:
  default: zh-cn          # lowercase BCP-47 tag (regex-validated)
  supported: [zh-cn]      # at least one; each tag validated

content:                  # optional, all defaults shown
  root: content
  posts: content/posts
  pages: content/pages

archive:
  pageSize: 10            # 1–100

feeds:
  limit: 20               # 1–100

taxonomies:
  tags:                   # per-locale labels/slugs for tag terms
    some-tag:
      label: { en: "Some Tag" }
      slug: { en: "some-tag" }

build:
  instant: "2026-01-01T00:00:00Z"   # optional pinned publish instant

devPrivatePreview: false  # dev-only private-content preview; prod always false
```

The file is **optional** — a tree without it skips validation and the integration still performs its build-phase work. Deprecated legacy keys are accepted with a structured `[CONFIG_DEPRECATED_KEY]` warning naming their replacement.

If the site config file lives elsewhere, pass a name to the integration in `astro.config.mjs`:

```js
suntoryTheme({ configFile: "config/suntory.yaml" })
```

You can also inject your own YAML parser with `suntoryTheme({ parseYaml })` (any `(text: string) => unknown` function, e.g. `import { parse } from "yaml"`); by default the integration resolves the `yaml` package through normal Node package resolution.

## Page Bundle attachments (ICR-OD-05=A)

A **Leaf Page Bundle** is a post whose source is a directory with an `index.md` (or `index.mdx` / `index.markdown`) plus attachment files. At the end of every production build, the integration publishes bundle attachments to locale-qualified paths under the output directory:

```
src/content/posts/my-bundle/
├── index.md          (frontmatter: id: my-bundle)
├── cover.png         → dist/posts/my-bundle/cover.png
└── assets/deep.txt   → dist/posts/my-bundle/assets/deep.txt
```

Destination rules:

- **Locale qualification**: a post with frontmatter `lang: zh-CN` publishes to `posts/zh-cn/<id>/…` (lowercase BCP-47), while the site default locale publishes to `posts/<id>/…`. Localized bundles sharing an `id` and a filename never collide.
- **Route alignment**: the destination id is the post's **route slug** (the declared `slug` frontmatter, or the file path minus the `index` marker — the same id `src/pages/posts/[...slug].astro` routes), so route-relative references like `![cover](./cover.png)` resolve. The feed identity `id` (frontmatter `id:`, which drives the `urn:post:<id>:<locale>` feed GUIDs) is a separate identifier and never mints a destination — a bundle's feed id and route slug may differ.
- **Visibility mirroring**: `draft` and `private` posts copy **0 bytes** — their attachments never reach the output. `noindex` and `unlisted` posts render at their direct URL, so their attachments ship normally.
- **Containment**: attachment paths are validated before anything is copied — `../` traversal, absolute paths, backslashes, NUL, percent-encoded escapes, and symlinks pointing outside the content root all fail the build (exit-5 family, naming the source paths). Same-destination collisions (case-insensitive, NFC-normalized) fail closed.
- **All-or-nothing**: the copy plan is fully validated before the first byte is written, and a mid-copy failure removes every file the run wrote — a failed build never leaves a partially published attachment set.

Planning is plan-only: if planning fails, nothing is published.

## Build performance & CI caching

### Content-hash pre-check

Every build computes a complete-input SHA-256 fingerprint over **every output-affecting input**: content markdown and bundle assets (symlink targets hashed through), `public/`, theme integration source, templates/config, lockfiles and toolchain versions, build flags (`BASE_URL`), relevant environment variables (**values are hashed — never echoed**), and the pinned publish instant.

The fingerprint is compared against the previous build's manifest:

- **Identical** → the build may be skipped cleanly (`OUT-0425`).
- **Any mutation** (a changed post, a bumped dependency, a different `BASE_URL`, a changed env value…) → full rebuild (`OUT-0426`).
- **Missing or corrupt manifest** → always rebuild — the pre-check never skips unsafely, and a missing input fails closed (`FINGERPRINT_INPUT_MISSING`).

In CI the pre-check runs before the production build and records the decision (`skip-eligible` / `rebuild`); the build step itself always runs the full native static build on PR heads — correctness first. A deployment pipeline may consume the decision to skip when fingerprint and manifest match.

### Dual Astro caches

CI restores Astro 7's two native caches — the Content Layer data store (`node_modules/.astro/`) and the generated types/sync metadata (`.astro/`) — keyed per OS/Node/SHA. Restoring either cache **never** skips a build by itself; only the content-hash pre-check decides skip vs rebuild, and the caches shorten the rebuild that follows.

### The performance budget

The `Performance_Budget = B` gate (`scripts/perf-budget-gate.mjs`) measures every completed production build against frozen ceilings:

| Metric | Ceiling |
| --- | --- |
| Router JS (shipped bundles) | `0 B` |
| Router CSS delta (`@view-transition` block, gz) | `≤ 1.0 KB` |
| Critical CSS (render-blocking stylesheets, gz union) | `≤ 35 KB` |
| Scale-300 build wall clock | `≤ 30 s` |
| Post HTML median / max (raw bytes) | `≤ 50 KB` / `≤ 150 KB` |
| Determinism diffs / clock leaks | `0` / `0` |

Missing measurements fail closed — a gate that silently passes on absent data would relax the budget. The gate runs in **telemetry mode** in CI while registered baseline debts are open (the counts stay visible in every verdict without blocking unrelated PRs); removing the `--telemetry` flag turns on enforcement, and `--strict-determinism` additionally makes the determinism rows hard failures.

Contributor-facing implications:

- Adding router JavaScript will fail the `0 B` invariant — page transitions are CSS-only (`@view-transition`), see [Page Transitions & Effects](./effects).
- The determinism rows exist because two identical builds must produce byte-identical output; avoid `Math.random()` and wall-clock reads in SSR paths (use the pinned `SUNTORY_BUILD_INSTANT` for publish stamps).
