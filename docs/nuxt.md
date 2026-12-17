---
tags: [convention, nuxt, vue, frontend]
---
# Nuxt frontend

Nuxt + Vue, plain JavaScript. See also [[general-conventions]], [[js-conventions]], [[css-conventions]].

## General
- No TypeScript: `<script setup>`, `.js` files. No types, JSDoc or `lang="ts"`.
- Don't import what Nuxt auto-imports (Vue APIs, composables, utils, components). Import only from packages (`swiper/vue`, `@vueuse/core`).

## Vue components
- Block order: `<template>`, `<script setup>`, `<style lang="scss" scoped>`.
- Script order: imports, `// Props` (`defineProps` object syntax), emits, `useNuxtApp()` / stores, `// Refs`, state, computed, functions, lifecycle hooks, `defineExpose` last.
- Template refs: `const $refQuote = useTemplateRef("quote")` with `ref="quote"`.
- Props `kebab-case` in templates, `camelCase` in script.
- Template separators: `<!-- Slider -->`, `<!-- Navigation -->`.
- Files PascalCase, prefixed with their folder: `Testimonials/TestimonialsItem.vue`.
- CMS blocks live in `Payload/` and resolve from `blockType` via `PayloadComponent.vue` (`Payload/Sections/SectionTestimonials.vue` gets a `block` prop). Pairs with [[payload#Blocks]].
- Keep components small: split a sub-part into its own component.

## Sliders (Swiper)
- Every horizontal slider is Swiper (`swiper/vue`), no custom scroll containers.
- Always support side scroll (trackpad / Magic Mouse swipe, Shift + wheel): add the `Mousewheel` module with `:mousewheel="{ forceToAxis: true, releaseOnEdges: true, sensitivity: 1, thresholdDelta: 6 }"`. `forceToAxis` keeps vertical wheel scrolling the page, `releaseOnEdges` hands it back at the ends.

## Animation (GSAP)
- From `useNuxtApp()`: `const { $gsap, $splitText, $scrollTrigger } = useNuxtApp()`.
- Kill timelines and revert splits in `onBeforeUnmount`.
- Respect reduced motion with `prefersReducedMotion()` (jump the timeline to the end).
- Children expose animations as functions returning a timeline (`defineExpose({ enter, leave })`), the parent composes them.

## Data and state
- CMS data: `useAsyncPayloadData({ path })`, SEO: `usePayloadSEO`. Reuse composables in `app/composables/` first.
- New composables only for repeated tasks.
- Shared UI state: Pinia options stores in `app/stores/` (`useXStore`).
- Pure helpers: `app/utils/`, named exports, one function per file.
