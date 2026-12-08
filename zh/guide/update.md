# 更新模板

本指南介绍如何将 Firefly 模板更新到最新版本。

## 更新方式

### 方法一：Git 合并（推荐）

如果你是通过 `git clone` 获取的项目，可以通过 Git 拉取上游更新。

#### 1. 添加上游仓库

如果还没有添加过上游仓库：

```bash
git remote add upstream https://github.com/CuteLeaf/Firefly.git
```

#### 2. 拉取最新代码

```bash
git fetch upstream
```

#### 3. 合并更新

```bash
git merge upstream/master
```

#### 4. 解决冲突

如果出现合并冲突，通常发生在你修改过的配置文件上。手动解决冲突后：

```bash
git add .
git commit -m "merge: update Firefly theme"
```

::: tip
建议只修改 `src/config/` 目录下的配置文件和 `src/content/` 目录下的内容文件，尽量不要修改主题核心文件，这样更新时冲突会比较少。
:::

### 方法二：手动覆盖

如果 Git 合并冲突太多或者你做了大量自定义修改：

1. 备份你的配置文件和内容：
   - `src/config/` — 所有配置文件
   - `src/content/` — 文章和页面内容
   - `public/` — 静态资源（图片、字体等）

2. 下载最新版本的 Firefly

3. 将备份的文件还原到对应目录

4. 重新安装依赖：

```bash
pnpm install
```

5. 启动开发服务器，检查是否有报错：

```bash
pnpm dev
```

## 更新后检查

更新完成后，建议检查以下内容：

1. **配置文件兼容性**：新版本可能新增了配置项，查看仓库的 commit 记录了解变更
2. **类型检查**：如果 TypeScript 报错，说明配置文件的类型定义可能有变化，参照类型定义补充新增的必填字段
3. **依赖更新**：运行 `pnpm install` 确保依赖是最新的
4. **本地预览**：运行 `pnpm dev` 在本地预览，确认页面渲染正常
5. **构建测试**：运行 `pnpm build` 确认构建没有错误

## 升级到 Suntory 6.17.0（L5 精简批次 — 破坏性变更）

6.17.0 精简批次移除了若干功能并调整了默认值。更新后请逐项核对以下清单；当旧键仍然存在时，构建会明确报错（绝不静默丢弃内容）。

### 内容迁移（`pnpm build` 成功前必须完成）

| 旧 Front-matter 键 | 状态 | 处理方式 |
|---|---|---|
| `password` / `passwordHint` / `encrypted`（文章） | 已移除（F-34） | 删除这些键，或将文件移动到 `src/content/_quarantine/`。保留任意一个都会使构建报 `LEGACY_ENCRYPTION_FORBIDDEN` 失败。详见 [文章可见性](./password) |
| `password` / `passwordHint`（相册） | 已移除（F-50，相册功能已删除） | 把仍需要的相册内容迁移到普通文章 |

### 已移除的路由（现为真 HTTP 404）

| 路由 | 说明 |
|---|---|
| `/gallery/`、`/gallery/<album>/` | 已移除（F-50）。构建期 fail-closed 守卫还会拒绝任何消费者的 `public/gallery/**` 文件进入 `dist/` |
| `/dynamic/`、`/dynamic/comments/`、`/api/dynamic.json` | 已移除（F-48/F-70）。动态侧边栏组件随之移除 |
| `/booknav/`、`/sponsor/`、`/vndb/`、`/bilibili/`、`/bangumi/`、`/mal/` | 路由未删除，但默认关闭（`siteConfig.pages.<k>: false`）——在 `src/config/siteConfig.ts` 中按需重新开启 |
| 樱花特效、Live2D/Spine 看板娘、音乐播放器 | 已移除（F-60..63） |

### 已删除的配置文件

自定义代码中引用了以下文件的请删除相关 import/用法：`src/config/galleryConfig.ts`、`dynamicConfig.ts`、`effectsConfig.ts`、`pioConfig.ts`、`musicConfig.ts`（及其 `src/types/` 对应文件）。`siteConfig.ts` 中的 `pages.gallery` / `pages.dynamic` 开关已不存在。

### 默认值变更

| 设置 | 旧默认 | 新默认 |
|---|---|---|
| `plantumlConfig.enable` | 演示/外部渲染 | `false` —— 远程 PlantUML 渲染 fail-closed（`PLANTUML_EXTERNAL_SERVICE_FORBIDDEN`） |
| `plantumlConfig.darkTheme` | 各版本不一 | `"cyborg"` |
| `randomCoverImage.apis` | 演示 API 端点 | `[]`（启用前自行填入可信接口） |
| `friendsConfig.showCustomContent` | 演示友链 | `false` |
| `backgroundWallpaper` 打字机/链接/波浪/渐变 | 演示动画 | 全部 `false`，高度 `"10%"` |
| Front-matter 发布标志 | 仅 `draft` | `draft` / `private` / `noindex` / `unlisted`（见 [文章可见性](./password)） |

### 子路径部署

Astro `base` 现已参数化以支持子路径部署（订阅源、OG 图、发现链接均遵循该值）。若部署在子路径下，请设置 `BASE_URL` 环境变量，而不是重写 URL（订阅源、OG 图与发现链接均从该值派生）。

::: tip
未知的 front-matter 键和已删除的配置键都会明确报错而不是被忽略——升级后构建变红，几乎总是对应上表中的某一行，且错误信息会指出违规的文件或键。
:::
