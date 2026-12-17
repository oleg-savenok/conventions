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
- Sizes in `px-to-rem()`, `clamp-calculator()`, `stepped()`.
- `clamp-calculator($min, $max)` always runs on its default viewports. Never pass custom ones.

## Typography
- One type scale: `abstracts/_typography.scss` holds every font size, line height and letter spacing. Nothing else declares them.
- One mixin per style, and `base/_typography.scss` generates a class for each: `.heading-24 { @include heading-24; }`.
- Names are `<role>-<desktop px>`: `display-72`, `title-44`, `heading-24`, `body-18`, `caption-12`, `figure-48`. Roles: `display`, `title`, `heading`, `body`, `caption`, `figure`. Fully fluid styles with no fixed desktop size use letters: `display-l`.
- Sizes are even px only, desktop and mobile both.
- A style that changes size is fluid: `font-size: clamp-calculator(<mobile>, <desktop>)`. One size: `font-size: px-to-rem(<size>)`. No stepped sizes at breakpoints.
- Mobile is usually the desktop size minus 2. Keep the scale monotonic, and don't add a style 1-2px from an existing one: reuse it.
- In templates put the class on the element: `class="card__title heading-24"`. `@include heading-24` only where a class can't go (rich text, a variant, a breakpoint swap).
- Renaming a style renames its class everywhere: templates, `@include`s, the generated class.

## Media
- Breakpoints only via mixins: `@include respond-mobile(m)`, `@include respond-desktop(s)`. Abstracts are injected globally, don't import them.

## Specificity
- `:deep()` only to style third-party markup (Swiper etc.).
