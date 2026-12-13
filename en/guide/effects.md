# Page Transitions & Effects

Suntory uses a **pure-CSS cross-document router** for page transitions. There is no client-side router JavaScript: every navigation is a standard multi-page-app (MPA) page load, and the browser plays the transition between the old and new page natively.

## How It Works

The transition is driven by the CSS `@view-transition` at-rule in `src/styles/transition.css`:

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

- **Browsers that support cross-document view transitions** play a 160 ms cross-fade between pages.
- **Browsers without support** ignore the rule and simply do a full page load — nothing breaks, nothing polyfilled.
- **Total router JavaScript cost: 0 bytes.** This is enforced by `scripts/router-budget.test.mjs`, which fails the build if any router library (e.g. Swup) reappears in dependencies or bundles, or if the transition CSS block exceeds its 1.0 KB gzip budget.

## Reduced Motion

Users with `prefers-reduced-motion: reduce` get **no cross-document transition at all** — navigation is instant:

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

## Accessibility Landmarks

The router cutover also closed the site's keyboard/accessibility landmarks (RH-28):

- A **skip-to-main-content** link is the first Tab stop on every page; activating it jumps to the `<main>` content area.
- The site navigation is wrapped in `<nav aria-label="Site">`.
- The footer is a semantic `<footer>` landmark.

These are asserted in the automated Playwright accessibility suite across desktop and mobile viewports in light and dark themes.

## Removed Animation Features

The legacy SPA client router (Swup) and the decorative animation features it coordinated — sakura effect, Live2D/Spine mascots, music player — were removed in the L5 trim. Their config files (`effectsConfig.ts`, `pioConfig.ts`, `musicConfig.ts`) no longer exist; keeping references to them will not re-enable anything. See the [upgrade guide](./update.md#upgrading-to-suntory-6170-l5-trim-breaking-changes) for the full removal list.
