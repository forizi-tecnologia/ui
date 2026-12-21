# @forizi-tecnologia/ui

Biblioteca de componentes Vue 3 + TypeScript + Vuetify 3 (`@forizi-tecnologia/ui` / `@forizi/ui`).

## Stack

- Vue 3.5 (Composition API, `<script setup>`) + TypeScript 5.9 (strict) + Vuetify 3 & Pinia 3 (peer deps) + Vite 7 + Vitest 4 + ESLint 9.

## Comandos

```bash
pnpm build            # gera dist/ (ES modules + types)
pnpm dev              # build em watch mode
pnpm lint             # eslint com auto-fix
pnpm test             # vitest run
pnpm test:watch       # vitest watch
pnpm check            # lint + test
pnpm dev:playground   # ambiente visual de testes
```

## Verificacao e Docs

1. Rodar checklist `/code-review` (incluindo deteccao de breaking change em exports/props/emits).
2. Rodar `pnpm check` e `pnpm build` (zero warnings, todos os testes verdes).
3. Consultar `docs/ARCHITECTURE.md` e `docs/COGNITIVE.md` antes de grandes mudancas e mante-los sincronizados apos alteracoes estruturais.

## Navegacao no Harness (`.agents/`)

- **Plugins centralizados (`forizi-core`, `stack-vue`)**: `.agents/plugins.json`
- **Contrato e guards**: `.agents/harness.json`
- **Mapa de componentes e fluxos**: `.agents/rules/ui-ecosystem.md` -> `.agents/ecosystem/flow-system-design.md`
- **Overrides da biblioteca (vencem plugins)**: `.agents/rules/project-overrides.md`
