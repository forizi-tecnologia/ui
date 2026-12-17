---
name: refactory
description: Refactors a Vue component, composable, or utility in @forizi-tecnologia/ui to strictly follow library code style without breaking public exports, props, or emits.
---

# Refactory — Forizi UI

Use when refactoring an existing file in `src/` to adhere to library conventions.

## Steps

1. Read the target file and an existing clean reference (e.g., `EmailField.vue`, `IconToolTip.vue`, `useLoading.ts`).
2. Read the existing `*.spec.ts` (if present) and barrel exports in `src/components/index.ts` so no public props, emits, slots or types break.
3. Apply transformations following `stack-vue` + `.agents/rules/project-overrides.md`:
   - `<script setup lang="ts">` with standard block order.
   - Early return > ternary; zero `switch/case`, zero nested `if/else`, zero logic in template.
   - `is`/`has`/`can` prefix on booleans, single quotes, semicolons, zero `any`/`var`/comments, Vuetify utilities before scoped CSS.
4. Update unit tests if behavior changed and run:
   ```bash
   pnpm check && pnpm build
   ```
