---
tags: [convention, css]
---
# CSS conventions

See also [[general-conventions]]. Nuxt SCSS helpers: [[nuxt#Styles (SCSS)]].

## Naming
- Naming, tokens, typography and `:deep()`.
- BEM with the component's kebab-case name as the block: `.testimonials-item`, `.testimonials-item__quote`.
- In SCSS nest via `&__element` and `&--modifier`.
- No shortened names, same as in JS.

## Values
- Use design tokens instead of raw values when the token exists: `var(--space-*)`, `var(--color-*)`, `var(--grid-gap)`, `var(--ease-*)`.
- Typography through global classes on the element (`title-m`, `heading-l`, `body-l`), not re-declared font styles.
- Sizes in `px-to-rem()`, `clamp-calculator()`, `stepped()`.

## Media
- Breakpoints only via mixins: `@include respond-mobile(m)`, `@include respond-desktop(s)`. Abstracts are injected globally, don't import them.

## Specificity
- `:deep()` only to style third-party markup (Swiper etc.).
