# System Design — Forizi UI (`@forizi-tecnologia/ui`)

Resumo arquitetural para navegação rápida no harness; detalhes históricos e tabela completa de CSS vivem em `docs/ARCHITECTURE.md` e `docs/COGNITIVE.md`.

## Pipeline de Build & Publicação

- **Build da lib**: `pnpm build` (`vite build` + `vue-tsc --project tsconfig.build.json --declaration --emitDeclarationOnly --outDir dist`).
- **Peer dependencies externas (`vite.config.ts`)**: `vue`, `vuetify`, `pinia`, `axios`, `maska` (nunca entram no bundle).
- **Playground / Storybook**: `pnpm dev:playground` / `pnpm storybook`.
- **Testes**: `pnpm test` (`vitest run` sobre `src/**/*.spec.ts` usando `createComponent` de `tests/testutils.ts`).

## Decisões Chave

- `FzConfigProvider` fornece defaults (`variant`, `density`, `hideDetails`) via `provide/inject` (`FZ_DEFAULTS_KEY`).
- Singletons globais (`notify`, `loading`, `confirm`) comunicam-se com `FzFloatingNotify`, `FzLoadingOverlay` e `FzConfirmDialog` instalados uma vez no `App.vue` do consumidor.
- Mudanças em API pública (`src/components/index.ts`, props, emits, types) exigem verificação de breaking changes na etapa de review do `/pipeline`.
