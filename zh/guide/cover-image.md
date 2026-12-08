# 封面图片

封面图片配置控制文章封面图的显示和随机封面图功能。

## 配置文件

`src/config/coverImageConfig.ts`

## 配置项

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enableInPost` | `boolean` | `true` | 是否在文章详情页显示封面图 |
| `enableInPostOverlay` | `boolean` | `false` | 是否将标题和元数据叠加显示在详情页封面上；关闭后使用传统布局 |
| `showLoading` | `boolean` | `false` | 是否显示加载动画 |
| `randomCoverImage.enable` | `boolean` | `false` | 是否启用随机封面图功能 |
| `randomCoverImage.apis` | `string[]` | `[]` | 随机图 API 列表 |

## 配置示例

```ts
export const coverImageConfig: CoverImageConfig = {
  enableInPost: true,
  enableInPostOverlay: false,
  showLoading: false,
  randomCoverImage: {
    enable: false,
    apis: [],
  },
};
```

## 使用随机封面图

主动启用 `randomCoverImage` 并在 `apis` 中填写可信接口，然后在文章的 Frontmatter 中将 `image` 设置为 `"api"`：

```yaml
---
title: 文章标题
image: "api"
---
```

系统依次尝试已配置的 API，全部失败后保留低质量图像占位（LQIP）并显示错误提示。
