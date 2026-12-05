# Components

Build once in `shared/ui`, wrapping Angular Material where useful. Use inputs and content projection, not per-screen style overrides.

## Buttons
Use `app-button` (`src/app/@shared/components/ui/app-button`) for every button. Never style a button by its container, and never use Bootstrap `btn` classes or `mat-*-button` directly in new code. Rules, legacy colour mapping and the `app-wrapper` header: `references/shared-ui-kit.md`.

One primary button per view or dialog. Secondary outlined, tertiary text, destructive in `danger`. Label with verb and object ("Approve order"). Use `[loading]` to show progress and block double submit. Use `type="submit"` only on the form's submit action, so Enter in a field still triggers it.

## Data table (the core ERP component)
Server-side pagination, sort and filter; sticky header and key column; column show/hide; row actions (up to two visible, rest in a menu); bulk actions on selection with the count shown; filters visible as removable chips with "Clear all"; filters kept on return from a detail page; export where permitted; totals clearly labelled as page or all results.

## Tabs and step tabs
One tab design for the whole app: a full-width segmented bar with a number (for ordered steps), an icon and a label on each segment, as in the Employee Details page. Use it for steps and for sibling views of one record. Keep to about seven segments. The URL shows the current tab, content loads when opened, locked steps are disabled with a hint, and unsaved input is guarded when switching. Full markup, states, and migration status: `references/tabs.md`. Do not use `mat-tab-group`, custom tab menus, `mat-stepper` or Bootstrap `nav-tabs` in new screens.

## Dialogs and drawers
| Need | Use |
|---|---|
| Confirm | small dialog |
| Short form, up to about 6 fields | dialog |
| View or edit while keeping list context | side drawer |
| Long or multi-section work | full page |

Title states the task. Footer: Cancel, then primary on the right. Body scrolls, header and footer stay. Trap and restore focus. Do not stack dialogs. Warn before discarding changes. Destructive confirms name the record and consequence; high-risk ones require a reason or typed confirmation.

Use `app-dialog-header` for the header and follow `references/dialogs.md` for the body states, the footer note, and the checklist. The Add Items dialog is the reference.

## Feedback
- Toast: brief success or non-blocking notice.
- Inline banner: problem the user must resolve, stays visible.
- Field message: input problem.
- Skeleton for first load; keep old data visible with a progress bar on refresh.
- Empty state: say why and offer the next action. "No results for filters" differs from "nothing created yet".
