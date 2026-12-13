# 页面过渡与特效

Suntory 使用**纯 CSS 跨文档路由**实现页面过渡。没有任何客户端路由 JavaScript：每次导航都是标准的多页应用（MPA）整页加载，由浏览器原生完成新旧页面之间的过渡动画。

## 工作原理

过渡由 `src/styles/transition.css` 中的 CSS `@view-transition` 规则驱动：

```css
@view-transition {
    navigation: auto;
}

::view-transition-old(root),
::view-transition-new(root) {
    animation-duration: 160ms;
    animation-timing-function: ease-out;
}
```

- **支持跨文档 view transitions 的浏览器**会在页面之间播放 160 ms 的交叉淡入淡出。
- **不支持的浏览器**会忽略该规则，直接整页加载——不会出错，也没有任何 polyfill。
- **路由 JavaScript 总开销：0 字节。** 这由 `scripts/router-budget.test.mjs` 强制执行：任何路由库（如 Swup）重新出现在依赖或产物中，或过渡 CSS 块超出 1.0 KB gzip 预算，构建即失败。

## 减少动态效果

偏好 `prefers-reduced-motion: reduce` 的用户**完全不会有跨文档过渡**——导航瞬时完成：

```css
@media (prefers-reduced-motion: reduce) {
    @view-transition {
        navigation: none;
    }
    ::view-transition-old(root),
    ::view-transition-new(root) {
        animation: none;
    }
}
```

## 无障碍地标

路由切换同时补齐了站点的键盘/无障碍地标（RH-28）：

- **跳转正文**链接是每个页面的第一个 Tab 停靠点，激活后跳到 `<main>` 内容区。
- 站点导航包裹在 `<nav aria-label="Site">` 地标中。
- 页脚是语义化的 `<footer>` 地标。

这些断言已纳入自动化 Playwright 无障碍测试套件，覆盖桌面与移动视口、明暗两种主题。

## 已移除的动画特性

旧 SPA 客户端路由（Swup）及其协调的装饰性动画特性——樱花特效、Live2D/Spine 看板娘、音乐播放器——已在 L5 精简批次中移除。对应配置文件（`effectsConfig.ts`、`pioConfig.ts`、`musicConfig.ts`）已不存在；保留对它们的引用不会重新启用任何功能。完整移除清单见 [升级指南](./update.md#升级到-suntory-6170-l5-精简批次破坏性变更)。
