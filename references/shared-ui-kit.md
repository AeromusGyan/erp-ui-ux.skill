# Shared UI kit (pkr-kitchen-frontend)

Use the shared pieces before writing page-level markup or styles. Paths are from `src/app`.

## 1. app-button (every button)
Path: `@shared/components/ui/app-button`. Declared and exported by `ShairedModule`.

| Input | Use |
|---|---|
| `variant` | `primary` (one per view or dialog), `secondary` (outlined), `tertiary` (text), `success`, `warning`, `danger` |
| `type` | defaults to `button`. Use `submit` only on the form's submit action, so Enter in a field still submits |
| `icon` | Material icon name shown before the label, e.g. `add`, `cloud_upload`, `arrow_back` |
| `loading` | shows a spinner and blocks clicks (double-submit guard) |
| `disabled`, `ariaLabel` | as usual; `ariaLabel` when the label alone is not enough |
| `(clicked)` | emits the click event; not emitted while disabled or loading |

Label is the content: `<app-button variant="secondary" icon="add" (clicked)="addItem()">Add Items</app-button>`.

Button looks are set only by the BUTTONS tokens in `src/app/_variables.scss` (`$erp-button-radius`, `$erp-button-height`, `$erp-button-font-size`, and the variant colours). Changing one token changes every button in the app.

## 1b. app-dialog-header (every dialog)
Path: `@shared/components/ui/app-dialog-header`. Declared and exported by `ShairedModule`.

- `[title]` states the task ("Add Items"). Anything below it (a count such as "1 selected") goes in the default slot; the row hides itself when empty.
- The close icon is built in. Inside a `MatDialog` it closes that dialog. Do not add another close button.
- Colours come only from the DIALOG HEADER tokens in `_variables.scss`.

Dialog layout, states and footer rules: `references/dialogs.md`.

## 2. app-wrapper (page header)
Path: `@shared/components/widgets/wrapper`. Used on about 99 templates.

Inputs: `title`, `subTitle`, `subheading`, `showActions`, `isBack`, `actions`.
`actions` is `{ label, icon?, callback, color? }[]`. `isBack` adds a Back button (secondary) that calls `history.back()`.

Legacy `color` names are mapped to variants by `WrapperComponent.toVariant()`:

| Old `color` | Variant |
|---|---|
| (none), `primary`, `blue` | primary |
| `red`, `danger`, `warn` | danger |
| `green`, `limegreen`, `success` | success |
| `orange`, `darkorange`, `warning` | warning |
| `tertiary` | tertiary |
| anything else (`gray`, `black`, `purple`, `cyan`, ...) | secondary |

New code: pass a variant name directly and keep `color` out.

## 3. Forms and footers
- Form footer: Cancel (secondary) then the primary action on the right. Put one `type="submit"` primary on the form.
- Row of actions inside a form: use a `form-action-group` class (flex, gap 10px) in the component's own SCSS, not a global container class.
- Do not add global rules that target `button` inside a container (`.add_button button`, `.common_button_sub button`, `.add_button_hover button` exist in `styles.scss`). They use `!important` and would override `app-button`. The Create PR page no longer uses them.

## 4. What not to do
- No `btn btn-*` (Bootstrap) and no `mat-raised-button`/`mat-flat-button` in new code.
- No inline `style=` on buttons.
- No `::ng-deep` to restyle a button.
- No second button colour source (a page-level `.btn-navy` or similar).

## 5. Create PR page audit (purchase-form, screenshot of 2026-12-04)
Page: `@shared/components/widgets/purchase-form` (Create PR route uses it).

Done in the button change:
- Back and "+ Add Items" were navy and gradient only because of global container rules. They now use `app-button`. The primary colour is the BUTTONS token (`#1D55C7`), so the navy look is gone. This is a visible change; confirm it.
- Footer buttons, Upload Files and the budget dialog's Cancel now use `app-button`.

Open, needs a decision before changing:
1. Budget numbers have no thousands grouping (`1000000000.00`, `999842359.14`). Options: `indianCurrency` pipe (`@shared/indian-currency`) or `number` with `en-IN`. Use one shared format.
2. Required date shows `04/12/2026`. Confirm the display format (dd/mm/yyyy or mm/dd/yyyy) and apply one shared date pipe.
3. Required markers are inconsistent: Budget Type has `*`, Department and Cost Center do not, although Cost Center has a required error. Mark every required field the same way.
4. Footer order is Submit, then Cancel. The standard is Cancel before the primary action.
5. Empty items table says only "Items Not Selected". It should say what to do next ("No items added. Use Add Items to start.").
6. Items and budget tables use Bootstrap `table table-bordered`. Move them to the shared table when it exists. Budget values should be right-aligned.
7. Validation uses toast ("Please fill all the required fields") and a dialog for over-budget. Apply the feedback policy: inline banner for the form summary, dialog only for the budget block.
8. Enter in a field previously triggered the first submit button in the form, which in Add mode was "+ Add Items" (a default-type button). Now Enter triggers Submit. Confirm this is the intended behaviour.
9. The over-budget dialog still uses an `h2 matDialogTitle` and `hr`. Convert it to `app-dialog-header` (see `references/dialogs.md`).

Already done: the Add Items dialog (`@modules/purchase-management/dialog/add-product-dialog`) uses `app-dialog-header`, `app-button`, the DIALOG tokens and the states in `references/dialogs.md`. It is the reference for new dialogs.
