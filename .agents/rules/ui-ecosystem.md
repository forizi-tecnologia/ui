---
trigger: always_on
description: "Ecosystem map for @forizi-tecnologia/ui: entry points, components, composables, utils and documentation index."
---

# Ecosystem Map — Forizi UI (`@forizi-tecnologia/ui`)

Vue 3 + TypeScript + Vuetify 3 component library published to npm (`@forizi-tecnologia/ui`).

## Architecture & Domain Map

| Area | Path | Purpose |
| :--- | :--- | :--- |
| **Buttons** | `src/components/buttons/` | `FzIconToolTip` |
| **Inputs** | `src/components/inputs/` | `FzMoneyField`, `FzNumberField`, `FzEmailField`, `FzPasswordField`, `FzPhoneField`, `FzZipCodeField`, `FzCpfCnpjField`, `FzSelectField`, `FzAutocompleteField`, `FzChipsSelect`, `FzDatePicker`, `FzDateRangeField`, `FzTimePicker`, `FzFullAddress` |
| **Layout & Modals** | `src/components/layout/`, `src/components/modals/`, `src/components/messages/` | `FzLoadingOverlay`, `FzModalBase`, `FzFloatingNotify`, `FzConfirmDialog`, `FzCustomConfirmDialog`, `FzDataTable`, `FzPagination`, `FzEmptyState`, `FzConfigProvider` |
| **Composables** | `src/composables/` | `useBreakpoint`, `useGlobals`, `useLoading`, `useFzDefaults`, `useNumericInput`, `useClientDataTable`, `useMonthPicker` |
| **Utils & Plugins** | `src/utils/`, `src/plugins/` | `notify`, `loading`, `confirm`, `api`, `types`, `vuetify-check`, `globalsPlugin` |

## Documentation Index

| Topic | Read |
| :--- | :--- |
| Library architecture, CSS table & component pipeline | `.agents/ecosystem/flow-system-design.md` |
| Detailed folder structure & patterns | `docs/ARCHITECTURE.md` |
| Design decisions (`What / Why / Trade-offs`) | `docs/COGNITIVE.md` |
| Project-specific code & API rules | `.agents/rules/project-overrides.md` |
