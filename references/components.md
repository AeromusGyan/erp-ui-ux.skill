# Components

Build once in `shared/ui`, wrapping Angular Material where useful. Use inputs and content projection, not per-screen style overrides.

## Buttons
One primary button per view or dialog. Secondary outlined, tertiary text, destructive in danger style. Label with verb and object ("Approve order"). Show progress and block double submit.

## Data table (the core ERP component)
Server-side pagination, sort and filter; sticky header and key column; column show/hide; row actions (up to two visible, rest in a menu); bulk actions on selection with the count shown; filters visible as removable chips with "Clear all"; filters kept on return from a detail page; export where permitted; totals clearly labelled as page or all results.

## Tabs
For sibling views of one record. Keep to about seven. Reflect the active tab in the URL, lazy load content, show counts or error markers, and do not lose unsaved input when switching.

## Dialogs and drawers
| Need | Use |
|---|---|
| Confirm | small dialog |
| Short form, up to about 6 fields | dialog |
| View or edit while keeping list context | side drawer |
| Long or multi-section work | full page |

Title states the task. Footer: Cancel, then primary on the right. Body scrolls, header and footer stay. Trap and restore focus. Do not stack dialogs. Warn before discarding changes. Destructive confirms name the record and consequence; high-risk ones require a reason or typed confirmation.

## Feedback
- Toast: brief success or non-blocking notice.
- Inline banner: problem the user must resolve, stays visible.
- Field message: input problem.
- Skeleton for first load; keep old data visible with a progress bar on refresh.
- Empty state: say why and offer the next action. "No results for filters" differs from "nothing created yet".
