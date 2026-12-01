---
tags: [convention, payload, backend]
---
# Payload

Payload CMS 3 on Next.js, TypeScript. See also [[general-conventions]].

## Layout
- `src/collections/`, `src/globals/`, `src/fields/` (reusable field factories like `link()`), `src/hooks/`, `src/access/`, `src/endpoints/`, `src/utilities/`.
- `@/` alias points to `src/`.

## Blocks
- One folder per block, `config.ts` exports a `Block`: `src/blocks/Sections/SectionServices/config.ts`.
- Groups: `Heroes/Hero*`, `Sections/Section*`. Slug is kebab-case of the name: `section-services`.
- Register new sections in `src/blocks/Sections/index.ts`, they're usable in the page layout and inside `DividerWrapper`.
- Every block gets a preview image: `public/blocks/<slug>.png`, wired via `admin.images.thumbnail: "/blocks/<slug>.png"`.
- Constrain editors in the schema: `required`, `minRows` / `maxRows`, `admin.description` saying why the limit exists.
- Block-specific custom admin components live next to the config (`SectionProjects/ProjectsGrid.tsx`).
- After schema changes: `pnpm generate:types` (and `pnpm generate:importmap` when adding admin components).

## Admin UI
- To match an existing admin look, reuse the markup and classes Payload / payload-theme already use (mirror `@payloadcms/ui/dist/...`). No new CSS that copies existing styles; add CSS only for what no class covers.
- When a look comes from nested or runtime classes, measure computed styles in the live admin instead of guessing from CSS files.
- Admin route is `/` (e.g. `/collections/posts`), not `/admin`.
