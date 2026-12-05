---
name: erp-ui-ux
description: UI/UX standards for business software built with Angular (14 and newer), Angular Material, Bootstrap or Tailwind and own components, with Node.js and MySQL - ERP, CRM, procurement, inventory, logistics, sales, production and asset management. Use this skill for ANY work that affects what users see or do - screens, themes, colors, components, tabs, dialogs, tables, forms, validation, dashboards, navigation, workflows, UI redesign or cleanup - even if the user only says "make it look better" or "fix this page".
---

# ERP UI/UX standards

Design for people who use these screens all day: fast to scan, predictable, hard to make mistakes in. Clean and consistent beats decorative.

If the fullstack-standards skill is available, follow it for architecture and code; this skill governs the interface.

## Order of work: global first
Fixing screens one by one creates new inconsistencies, so work from the foundation up:

1. **Audit** the current UI (`references/global-rollout.md`).
2. **Tokens and global theme**: colors, type, spacing; Material theme and Bootstrap/Tailwind mapped to the same tokens.
3. **Shared components**: buttons, fields, table, tabs, dialogs, status chips, toasts, states, page layout.
4. **Screens**, module by module, using only those pieces.
5. **Verify** and report.

For a small request ("fix this form"), still use tokens and shared components. If they do not exist yet, say so and propose the foundation; do not launch an app-wide change unasked. For an app-wide request, show the audit and plan, get approval, then deliver in phases that each leave the app working.

## References
| Task | Read |
|---|---|
| Audit, global change, rollout | `references/global-rollout.md` |
| Colors, type, spacing, theme | `references/design-system.md` and `assets/_tokens.scss` |
| Buttons, tables, tabs, dialogs, feedback | `references/components.md` |
| Tabs and step tabs: numbered step bar, states, routing, gating, migration (Employee Details reference) | `references/tabs.md` |
| Shared UI kit: `app-button`, `app-dialog-header`, `app-wrapper` header, form-page patterns (Create PR) | `references/shared-ui-kit.md` |
| Dialogs: pick-and-return, confirm, states, footer, checklist (Add Items reference) | `references/dialogs.md` |
| Dropdowns and searchable selects: which component to use, rules, migration | `references/dropdowns.md` |
| List pages: Rows dropdown, search box, toolbar, empty and error states | `references/listing-pages.md` |
| Forms and validation | `references/forms-validation.md` |
| Page layouts, navigation, flows, module patterns | `references/screens-and-flows.md` |

## Project token and button source
In pkr-kitchen-frontend the tokens are `src/app/_variables.scss` (`$erp-*`). The Material theme is built from them in `src/styles/_erp-theme.scss`. Button looks come only from the BUTTONS section of `_variables.scss`, through `app-button`. `assets/_tokens.scss` in this skill is a starting default only: do not add a second token file.

## Always
- No new hard-coded colors, sizes or z-index values; use tokens.
- Every list page has the same toolbar: a Rows dropdown (10, 100, 500, 1000) on the left and a search box on the right. See `references/listing-pages.md`. Do not invent a new toolbar or new class names for it.
- Every tab bar or step bar uses the step-tab design in `references/tabs.md`. Do not add `mat-tab-group`, custom tab menus or Bootstrap `nav-tabs`.
- Every button is `app-button`. Restyle buttons by changing a BUTTONS token, never by styling the page or its container.
- Reuse the shared component before building or styling another. For any dropdown with search, use `app-mat-form-select-filter` (see `references/dropdowns.md`). Do not write custom search or `filtered*` code for a select.
- Meaning is never shown by color alone.
- Every data view has loading, empty, error and no-permission states.
- UI work does not silently change business logic, API contracts, permissions, field names or calculations. Ask first.
- Keep what users already rely on (shortcuts, column order, default filters) unless the change is agreed.
- WCAG AA contrast, keyboard operation, visible focus.
- Show, hide or disable actions by permission through `AccessControlService` (`canWrite`, `canDelete`, `canRead`). Never read `localStorage` for user, role or entity data. See `fullstack-standards` `references/access-control.md`.

## Permissions in screens
- A screen the user cannot read shows the no-permission state, not a blank page or an error. Check `canRead` for the screen's menu path.
- A create, edit or add-new control the user cannot write is hidden. A delete control the user cannot delete is hidden. Use a disabled control only when the user can see why (see the footer rule in `dialogs.md`).
- The UI check is only a convenience. The API still refuses the action.

## Before finishing
Run the project's lint, tests and build. Check the changed screens at 1366x768 and 1920x1080, plus tablet width where used, with long text, no data, many rows and an API error. Say what could not be checked visually.
