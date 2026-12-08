# 主题集成与性能

本指南覆盖两个相关主题：`suntory-theme` Astro 集成（站点 YAML 配置校验与 Page Bundle 附件发布）和构建性能机制（内容哈希预检、CI 缓存与冻结的性能预算）。

## suntory.config.yaml

Firefly 通过 `suntory-theme` Astro 集成校验项目根目录下可选的 `suntory.config.yaml`。该文件按严格 schema（YAML 1.2）校验：未知键会以 `CONFIG_UNKNOWN_KEY` 诊断使构建失败，非法值以 `CONFIG_SCHEMA` 失败，两者都会标明出错路径 — 错误输出中永远不会回显值本身。

```yaml
site:
  title: 我的站点          # 必填，非空
  description: 关于我      # 可选
  timeZone: UTC           # 可选，默认 UTC

locales:
  default: zh-cn          # 小写 BCP-47 标签（正则校验）
  supported: [zh-cn]      # 至少一个；每个标签都校验

content:                  # 可选，以下为默认值
  root: content
  posts: content/posts
  pages: content/pages

archive:
  pageSize: 10            # 1–100

feeds:
  limit: 20               # 1–100

taxonomies:
  tags:                   # 标签词条的多语言 label/slug
    some-tag:
      label: { zh-cn: "某个标签" }
      slug: { zh-cn: "some-tag" }

build:
  instant: "2026-01-01T00:00:00Z"   # 可选，固定发布时刻

devPrivatePreview: false  # 仅开发环境的私有内容预览；生产恒为 false
```

该文件**可选** — 没有它时跳过校验，集成仍执行其构建期工作。已废弃的旧键会被接受并输出结构化的 `[CONFIG_DEPRECATED_KEY]` 警告，标明替代键。

如果站点配置文件放在别处，在 `astro.config.mjs` 中向集成传入文件名：

```js
suntoryTheme({ configFile: "config/suntory.yaml" })
```

也可以注入自己的 YAML 解析器：`suntoryTheme({ parseYaml })`（任意 `(text: string) => unknown` 函数，例如 `import { parse } from "yaml"`）；默认情况下集成通过常规 Node 包解析来加载 `yaml` 包。

## Page Bundle 附件（ICR-OD-05=A）

**叶子 Page Bundle** 是以目录形式组织的文章：目录内有 `index.md`（或 `index.mdx` / `index.markdown`）加附件文件。每次生产构建结束时，集成会把 bundle 附件发布到输出目录下带语言限定的路径：

```
src/content/posts/my-bundle/
├── index.md          （Frontmatter: id: my-bundle）
├── cover.png         → dist/posts/my-bundle/cover.png
└── assets/deep.txt   → dist/posts/my-bundle/assets/deep.txt
```

目标路径规则：

- **语言限定**：Frontmatter 为 `lang: zh-CN` 的文章发布到 `posts/zh-cn/<id>/…`（小写 BCP-47），站点默认语言发布到 `posts/<id>/…`。共享同一 `id` 和文件名的多语言 bundle 永不冲突。
- **路由对齐**：目标 id 使用文章的**路由 slug**（声明的 `slug` Frontmatter，或去掉 `index` 标记的文件路径 — 与 `src/pages/posts/[...slug].astro` 路由的 id 相同），因此 `![cover](./cover.png)` 这类相对路由的引用可以解析。订阅标识 `id`（Frontmatter `id:`，驱动 `urn:post:<id>:<locale>` 订阅 GUID）是另一个标识符，不会生成目标路径 — bundle 的订阅 id 与路由 slug 可能不同。
- **可见性镜像**：`draft` 与 `private` 文章复制 **0 字节** — 其附件不会出现在输出中。`noindex` 与 `unlisted` 文章在直链上渲染，附件正常发布。
- **路径包含**：附件路径在复制前全部校验 — `../` 穿越、绝对路径、反斜杠、NUL、百分号编码逃逸、以及指向内容根目录之外的符号链接都会使构建失败（exit-5 家族，标明源路径）。同目标冲突（大小写不敏感、NFC 归一化）直接失败。
- **全有或全无**：复制计划在写入第一个字节之前完整校验，复制中途失败会移除本次运行已写入的每个文件 — 失败的构建不会留下部分发布的附件集。

计划阶段只做计划：计划失败时不发布任何内容。

## 构建性能与 CI 缓存

### 内容哈希预检

每次构建都会计算覆盖**所有影响输出的输入**的完整输入 SHA-256 指纹：内容 Markdown 与 bundle 附件（符号链接穿透哈希）、`public/`、主题集成源码、模板/配置、锁文件与工具链版本、构建旗标（`BASE_URL`）、相关环境变量（**值只保留哈希 — 永不回显**），以及固定的发布时刻。

指纹与上次构建的 manifest 对比：

- **一致** → 可以干净地跳过构建（`OUT-0425`）。
- **任何变更**（文章改动、依赖升级、不同的 `BASE_URL`、环境变量变化…）→ 完整重建（`OUT-0426`）。
- **Manifest 缺失或损坏** → 一律重建 — 预检从不进行不安全的跳过，输入缺失直接失败（`FINGERPRINT_INPUT_MISSING`）。

CI 中预检在生产构建之前运行并记录决策（`skip-eligible` / `rebuild`）；PR 头上的构建步骤始终执行完整原生静态构建 — 正确性优先。部署管线可以在指纹与 manifest 匹配时消费该决策进行跳过。

### 双 Astro 缓存

CI 恢复 Astro 7 的两个原生缓存 — Content Layer 数据存储（`node_modules/.astro/`）与生成的类型/同步元数据（`.astro/`）— 按 OS/Node/SHA 作为键。恢复任一缓存**本身永远不会跳过构建**；只有内容哈希预检决定跳过还是重建，缓存只是缩短随后的重建。

### 性能预算

`Performance_Budget = B` 门禁（`scripts/perf-budget-gate.mjs`）对每次完成的生产构建按冻结上限测量：

| 指标 | 上限 |
| --- | --- |
| Router JS（发布包） | `0 B` |
| Router CSS 增量（`@view-transition` 块，gz） | `≤ 1.0 KB` |
| 关键 CSS（渲染阻塞样式表，gz 并集） | `≤ 35 KB` |
| Scale-300 构建墙钟 | `≤ 30 s` |
| 文章 HTML 中位数 / 最大值（原始字节） | `≤ 50 KB` / `≤ 150 KB` |
| 确定性差异 / 时钟泄漏 | `0` / `0` |

缺失的测量直接失败 — 对缺失数据静默放行的门禁等于放宽预算。在注册的基线债务关闭之前，CI 中门禁以**遥测模式**运行（计数在每次判定中可见，但不阻塞无关 PR）；移除 `--telemetry` 旗标即开启强制模式，`--strict-determinism` 会额外把确定性行变成硬失败。

对贡献者的直接影响：

- 新增 router JavaScript 会触发 `0 B` 不变量失败 — 页面过渡是纯 CSS（`@view-transition`），见[页面过渡与特效](./effects)。
- 确定性行的存在是因为两次相同输入的构建必须产出字节一致的输出；避免在 SSR 路径使用 `Math.random()` 和墙钟读取（发布时刻戳使用固定的 `SUNTORY_BUILD_INSTANT`）。
