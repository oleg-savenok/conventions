---
tags: [convention, js]
---
# JS conventions

See also [[general-conventions]]. Nuxt specifics: [[nuxt]].

- Arrow functions for local functions: `const onSlideChange = (swiper) => { ... }`.
- Event handlers start with `on`: `onSlideChange`, `onClick`.
- Early returns over nested `if`s.
- Optional chaining for maybe-missing CMS data: `item.link?.url`.
