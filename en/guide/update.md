# Updating the template

This guide covers how to update the Firefly template to the latest version.

## Update Methods

### Method 1: Git Merge (Recommended)

If you obtained the project via `git clone`, you can pull upstream updates through Git.

#### 1. Add Upstream Remote

If you haven't added the upstream remote yet:

```bash
git remote add upstream https://github.com/CuteLeaf/Firefly.git
```

#### 2. Fetch Latest Code

```bash
git fetch upstream
```

#### 3. Merge Updates

```bash
git merge upstream/master
```

#### 4. Resolve Conflicts

If merge conflicts occur (usually in config files you've modified), resolve them manually:

```bash
git add .
git commit -m "merge: update Firefly theme"
```

::: tip
It's recommended to only modify files in `src/config/` (configuration) and `src/content/` (content). Avoid modifying core theme files to minimize conflicts during updates.
:::

### Method 2: Manual Override

If Git merge conflicts are too many or you've made extensive customizations:

1. Back up your files:
   - `src/config/` — all configuration files
   - `src/content/` — posts and page content
   - `public/` — static assets (images, fonts, etc.)

2. Download the latest version of Firefly

3. Restore your backed-up files to the corresponding directories

4. Reinstall dependencies:

```bash
pnpm install
```

5. Start the dev server and check for errors:

```bash
pnpm dev
```

## Post-Update Checklist

After updating, check the following:

1. **Config compatibility**: New versions may add config options. Check the repository's commit history for changes
2. **Type checking**: TypeScript errors may indicate changed type definitions — add any new required fields based on the type definitions
3. **Dependencies**: Run `pnpm install` to ensure dependencies are up to date
4. **Local preview**: Run `pnpm dev` to preview locally and confirm pages render correctly
5. **Build test**: Run `pnpm build` to confirm the build succeeds without errors

## Upgrading to Suntory 6.17.0 (L5 trim — breaking changes)

The 6.17.0 trim batch removes several features and changes defaults. Work through this checklist after updating; the build fails loudly (never silently drops content) when a legacy key remains.

### Content migration (required before `pnpm build` succeeds)

| Legacy front-matter key | Status | Action |
|---|---|---|
| `password` / `passwordHint` / `encrypted` (posts) | Removed (F-34) | Delete the keys, or move the file to `src/content/_quarantine/`. Keeping any of them fails the build with `LEGACY_ENCRYPTION_FORBIDDEN`. See [Post Visibility](./password) |
| `password` / `passwordHint` (gallery albums) | Removed (F-50, gallery deleted) | Move needed album content into regular posts |

### Removed routes (now true HTTP 404)

| Route | Replacement |
|---|---|
| `/gallery/`, `/gallery/<album>/` | Removed (F-50). A fail-closed build guard also rejects any consumer `public/gallery/**` files before they can be copied into `dist/` |
| `/dynamic/`, `/dynamic/comments/`, `/api/dynamic.json` | Removed (F-48/F-70). Moments sidebar component removed with it |
| `/booknav/`, `/sponsor/`, `/vndb/`, `/bilibili/`, `/bangumi/`, `/mal/` | Not deleted, but disabled by default (`siteConfig.pages.<k>: false`) — re-enable per page in `src/config/siteConfig.ts` |
| Sakura effects, Live2D/Spine mascots, music player | Removed (F-60..63) |

### Removed config files

Delete these imports/usages from any custom code: `src/config/galleryConfig.ts`, `dynamicConfig.ts`, `effectsConfig.ts`, `pioConfig.ts`, `musicConfig.ts` (and their `src/types/` counterparts). `pages.gallery` / `pages.dynamic` toggles no longer exist in `siteConfig.ts`.

### Changed defaults

| Setting | Old default | New default |
|---|---|---|
| `plantumlConfig.enable` | demo/external rendering | `false` — remote PlantUML rendering is fail-closed (`PLANTUML_EXTERNAL_SERVICE_FORBIDDEN`) |
| `plantumlConfig.darkTheme` | varies | `"cyborg"` |
| `randomCoverImage.apis` | demo API endpoints | `[]` (fill trusted endpoints yourself) |
| `friendsConfig.showCustomContent` | demo friends | `false` |
| `backgroundWallpaper` typewriter/links/waves/gradient | demo animated | all `false`, height `"10%"` |
| Front-matter publication flags | `draft` only | `draft` / `private` / `noindex` / `unlisted` (see [Post Visibility](./password)) |

### Base-path deployment

Astro `base` is now parameterized for subpath hosting (feeds, OG, discovery links honor it). If you deploy under a subpath, set the `BASE_URL` environment variable instead of rewriting URLs (feeds, OG and discovery links derive from it).

::: tip
Unknown front-matter keys and removed config keys fail loudly rather than being ignored — a red build after upgrade almost always points at one of the rows above, and the error names the offending file or key.
:::
