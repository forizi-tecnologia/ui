---
trigger: always_on
description: "Project-specific overrides for @forizi-tecnologia/ui: is/has/can boolean prefix, library public API stability, testutils.ts and docs/ARCHITECTURE.md + docs/COGNITIVE.md."
---

# Project Overrides — `@forizi-tecnologia/ui`

Supplements `forizi-core` and `stack-vue` with rules specific to the Forizi UI component library:

## Code Style & Library Rules

- **Boolean naming**: in this library, booleans **ALWAYS** use `is`/`has`/`can` prefix (`isValid`, `hasError`, `canSave`) — overrides the generic `stack-vue` rule.
- **Formatting & Syntax**: single quotes (`'`), semicolons (`;`) required, zero `any`, zero `var`, zero comments, `@` alias for `src/` (never deep relative imports), `switch/case` forbidden (use early return / ternary / lookup map).
- **Generic components**: zero domain-specific business logic; labels in `pt-BR` hardcoded as defaults and always overrideable via props.
- **Public API & Exports**: keep `src/components/index.ts` and package entry points (`dist/`, `vite.config.ts` externals) backward-compatible; export consumer interfaces (`ModalAction`, `Address`, `DateRange`). Never use `defineExpose` for imperative control — use composables + props.
- **Breaking-change check (`/pipeline`)**: scan `git diff origin/main...HEAD` for deleted exports, narrowed prop types, renamed props/emits or changed defaults; flag **BREAKING** in the PR description if found.

## Testing & Verification

- **Unit tests**: use `createComponent` from `tests/testutils.ts` (`@/testutils`), `beforeEach` + `afterEach` (`wrapper.unmount()`), `setProps()`, and `it.each` with `as const`. File naming: `<Name>.spec.ts` in `__tests__/`. Every new component, composable or utility MUST have unit tests.
- **Commands**: `pnpm check` (`pnpm lint && pnpm test`) and `pnpm build` must pass with zero warnings.

## Documentation Sync

- Keep `docs/ARCHITECTURE.md` (structure/patterns) and `docs/COGNITIVE.md` (numbered `What / Why / Trade-offs` decisions) updated whenever architecture, patterns or public components change.
