# Audit and global rollout

## Audit
Search the code and count:
- hard-coded colors (hex, rgb) in `.scss`, `.css`, `.html`, `.ts`
- inline `style=` attributes, `!important`, `::ng-deep`
- different implementations of button, table, dialog, tabs, toast, date and currency format
- forms without validation messages; views without loading, empty or error states

Report as: problem, count, example files, proposed fix, risk.

## Phases
1. Tokens and global styles
2. Third-party theme mapping
3. Shared components
4. Pilot: one representative module, reviewed by the user
5. Remaining modules, one at a time
6. Remove dead styles and old components

## Safety
- Global style changes affect every screen: list what could shift.
- Replace values by meaning, not blind find-and-replace; the same hex may serve different roles.
- Keep old and new components side by side until consumers move.
- Preserve selectors and test hooks, or update the tests.
- Print views, PDFs, email templates and charts often hold their own colors; check them.

## Phase report
Changed, screens affected, reused or new components, checks run, what needs visual review, what remains.
