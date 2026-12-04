# Dialogs (pkr-kitchen-frontend)

Reference implementation: the Add Items dialog, `@modules/purchase-management/dialog/add-product-dialog` (opened by `PurchaseFormComponent.addProduct`). Copy its structure for any dialog that lets the user pick rows and returns them to the caller.

Shared pieces it uses: `app-dialog-header`, `app-button`, `app-mat-form-select-filter`, Material dialog and form controls. Colours come only from tokens.

## Choosing the surface
| Need | Use |
|---|---|
| Confirm an action | small dialog (see "Confirm" below) |
| Pick rows and return them | dialog, as Add Items (900px, maxWidth 95vw) |
| Short form, up to about 6 fields | dialog |
| View or edit while keeping list context | side drawer |
| Long or multi-section work | full page |

Never stack dialogs. A dialog that needs another dialog should be a page or a drawer.

## Shape
- Three parts, in order: `app-dialog-header`, `mat-dialog-content` (scrolls), `mat-dialog-actions` (footer, top border, stays visible).
- Open with `disableClose: true` when closing would lose a selection or typed data. The header close icon and Cancel still close.
- Return data with `dialog.close(result)`. The caller reads `afterClosed()`. Do not call the API from the dialog just to close it.

## Header
- `<app-dialog-header [title]="'Add Items'">`. The title is the task: verb plus object.
- Put the live count in the default slot, for example `1 selected` with `aria-live="polite"`. The meta row hides itself when empty.
- The close icon is built in (inverse, icon-only, `aria-label="Close"`). Do not add a second close control in the body.
- Header colours come from the DIALOG HEADER tokens. Do not give one dialog its own colour.

## Body, top to bottom
1. **Search first** when the list can be large. Outline field, visible label, example in the placeholder, search icon. Debounce about 300 ms.
2. **Filters row**: selects with the shared filter component. Placeholder names the field the same way the table column does.
3. **Load error**: an inline banner with `role="alert"`, error tokens and a tertiary Retry button. It stays until resolved.
4. **Loading**: spinner with text ("Loading items…") and `role="status"`.
5. **Empty states**: two different ones.
   - Nothing searched yet: icon, title "Find items to add", hint on how to start.
   - Searched, no match: icon `search_off`, title "No items match your search", hint "Check the spelling, or try a part number."
6. **Results table**:
   - Checkbox column with select-all, showing indeterminate when some are picked. Each checkbox has an `aria-label` with the item name.
   - Image with a fallback on error.
   - Name in bold, code muted below it.
   - Category.
   - Quantity input, `min="1"`. Clicking it must not toggle the row.
   - Whole-row click toggles the item. Picked rows get the success-subtle tint.
   - Invalid quantity: danger border on the input, message in the footer.
7. **Keep the selection** when the search or filters change. The selection lives in the dialog, not in the visible rows.

## Footer
- Left: a note that says why the primary is disabled ("Select at least one item to continue.") or the validation error (`role="alert"`). Never leave a disabled button without a reason.
- Right: Cancel (secondary, `mat-dialog-close`), then the primary with the count in its label: "Add 1 Item", "Add 2 Items". Use the `add` icon.
- Primary is enabled only when the selection is not empty and every quantity is at least 1.
- Duplicates already on the page are reported by the caller with a toast, not blocked silently.

## Confirm dialogs
- Title states the question: "Delete 3 items?"
- Body names the record(s) and the consequence ("This cannot be undone.").
- Footer: Cancel (secondary) and the destructive primary with the verb and count ("Delete 3 items"), in `variant="danger"`.
- High-risk actions also need a reason field or a typed confirmation.

## Colours, sizes and motion
- Tokens only. Check every new dialog with `grep -E '#[0-9a-fA-F]{3,6}|rgba?\(' <file>.scss`. The result must be empty.
- Dialog width comes from the opener, not from the dialog's own CSS.
- Motion is Material's default. Do not add custom animations.

## Accessibility
- Focus moves into the dialog on open and returns to the opener on close (Material default). Keep it that way.
- The table has a visually hidden caption ("Items you can add to this request").
- Every checkbox and quantity input has an `aria-label`.
- Escape closes the dialog unless `disableClose` is set.

## Checklist for a new dialog
- [ ] `app-dialog-header` with title; count or reference in the default slot if useful
- [ ] Search first if the list can be large; debounced
- [ ] Loading, both empty states, and an error banner with retry
- [ ] Footer note explains a disabled primary; primary label states the count
- [ ] Returns data with `close(result)`; no API call on close
- [ ] Tokens only, zero hex or rgb in its SCSS
- [ ] `aria-label`s on controls; table caption; `role="alert"` and `role="status"` used
- [ ] `disableClose` set when closing would lose data
- [ ] Spec file, with `MAT_DIALOG_DATA` and `MatDialogRef` provided

## Known gaps (to fix when the dialog is next touched)
- The over-budget dialog in `purchase-form.component.html` still uses `h2 matDialogTitle` and `hr`. Convert it to `app-dialog-header` with a body and footer like this pattern.
