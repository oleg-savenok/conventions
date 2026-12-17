---
tags: [convention, all]
---
# Code style

Match the surrounding code first. Language rules: [[js-conventions]], [[css-conventions]]. Stack rules: [[nuxt]], [[payload]].

## General
- Write as little code as possible. When something grows too big, split it into modules or rewrite it.
- Don't add a dependency for what a few lines or an installed package already covers.

## Asking questions
- Ask one question at a time. Wait for the answer before asking the next one, even when there are several open points.

## Naming
- Never shorten names: `direction` not `dir`, `offsetX` not `dx`, `element` not `el`, `index` not `i`. Names describe what they hold. Well-known short words are fine: `nav`, `prev`, `next`.
- Booleans read as questions: `isVisible`, `isMobileNavOpen`, `hasPanel`.

## Comments
- Short couple-word comments as separators between parts: `// Props`, `// Refs`, `// Init`, `// Leave`. Same in templates: `<!-- Slider -->`.
- Long comments only where the code is hard to read at a glance, and they explain why, not what.
