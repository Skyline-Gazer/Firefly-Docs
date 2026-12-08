# Cover Image

The cover image configuration controls post cover display and random cover image functionality.

## Config File

`src/config/coverImageConfig.ts`

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `enableInPost` | `boolean` | `true` | Show cover image on post detail pages |
| `enableInPostOverlay` | `boolean` | `false` | Overlay the title and metadata on the post cover; disable it to use the classic layout |
| `showLoading` | `boolean` | `false` | Show loading animation |
| `randomCoverImage.enable` | `boolean` | `false` | Enable random cover image |
| `randomCoverImage.apis` | `string[]` | `[]` | Random image API list |

## Example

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

## Using Random Cover Images

To opt in, enable `randomCoverImage` and supply trusted endpoints in `apis`. Then set `image` to `"api"` in your post's frontmatter:

```yaml
---
title: Post Title
image: "api"
---
```

The system tries configured APIs in order. If all fail, it retains the low-quality image placeholder (LQIP) and shows an error.
