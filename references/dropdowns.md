# Dropdowns and searchable selects (pkr-kitchen-frontend)

Before writing any select, check this file. Do not write a new search, filter or `filtered*` subject for a dropdown when one of the components below already does it.

## Which one to use

| Situation | Use | Notes |
|---|---|---|
| Choose one (or many) from a master list of objects, with search | `app-mat-form-select-filter` (`@shared/components/widgets/mat-form-select-filter`) | Standard for new code. Used in 25 files, 92 uses. |
| Few fixed options (about 10 or fewer), e.g. Capex / Opex | plain `mat-select` with `mat-option` | No search needed. |
| Search inside a list that is already in an existing screen | keep the existing component, do not add a second one on the same screen | Migrate when the screen is next touched. |
| `<ngx-mat-select-search>` | only in existing code (7 uses in 5 files) | Do not use in new code. |
| `<mat-select-filter>` (package `mat-select-filter`, 354 uses in 170 files) | only in existing code | Migration target. Do not use in new code. |
| `<app-searchable-select>` (3 uses) | only in existing code | Do not use in new code. |

## app-mat-form-select-filter (the standard)

```html
<app-mat-form-select-filter
  formControlName="department_id"
  [items]="departmentList"
  [key]="'dept_id'"
  [displayKey]="'department_name'"
  placeholder="Department"
  (selectionChange)="onDepartmentChange($event)"
></app-mat-form-select-filter>
```

Inputs:
- `items`: the list of objects. Set it once; the component filters a copy of it.
- `key`: the property used as the value (usually the id). Leave `null` to bind the whole object.
- `displayKey`: a string, or an array of strings. The search matches any of these keys, case-insensitive.
- `placeholder`: the label. It is shown as the field's label, so it must name the field.
- `multiple`: multi-select.
- `noneOption` (default `true`): shows a "None" option. Set `false` when a value is required.
- `disabled`.
- `searchPlaceholder` (default "Search"): the placeholder of the search box in the panel.
- `noResultsText` (default "No results found"): shown when a search has no matches.
- `showAddNew` and `addNewLabel` (default "Add New <placeholder>"): show an "Add New" row at the top of the panel. The caller decides whether the user may add.
- `canEditSelected`: show an edit icon in the field while a value is selected.

Outputs:
- `selectionChange`: the selected value.
- `addNew`: the user clicked "Add New". The caller opens its own dialog.
- `editSelected`: the edit icon was clicked. Emits the selected value.

Method:
- `upsertItem(item, select = true)`: after the caller's dialog saves a record, put it in the list (add, or replace the item with the same key) and select it. The component does not open dialogs itself.

Example (state picker with add and edit):
```html
<app-mat-form-select-filter formControlName="state_id" [items]="stateList" [key]="'states_id'"
  [displayKey]="'states_name'" placeholder="State / Province"
  [showAddNew]="canWriteState" [canEditSelected]="canWriteState"
  (addNew)="openMasterDialog('State')" (editSelected)="openMasterDialog('State', $event)"
  #stateSelect></app-mat-form-select-filter>
```
```ts
// Caller: owns the dialog and the permission check.
get canWriteState() { return this.accessData.canWrite('configurational-master/state-master'); }
openMasterDialog(kind: 'State', id?: any) {
  this.dialog.open(QuickModalComponent, { /* … */ }).afterClosed().subscribe((res) => {
    if (res) this.stateSelect?.upsertItem({ ...res, states_id: res.states_id ?? id }, true);
  });
}
```

Output: `selectionChange` (the selected value).

Form control: the component is a `ControlValueAccessor`. Use `formControlName`, and bind the value as the key.

Rules for new dropdowns:
1. Use `app-mat-form-select-filter` for any master list of more than about 10 items.
2. Do not add `itemFilterCtrl`, `filteredX`, `valueChanges` search or `startWith` for a select. The component already searches.
3. Do not add a custom search input inside `mat-select`.
4. Do not use the `filter_company_name` pipe for dropdowns. It filters one hard-coded field.
5. Bind the id (`key`), not the whole object, unless the caller needs the object.
6. Mark required fields the same way as the other fields on the form (see `shared-ui-kit.md`).

## Search behaviour (app-mat-form-select-filter)
- When the panel opens, the search box is focused. The user can type straight away.
- The search row is sticky at the top of the panel, with a search icon, a bordered input (height `$erp-button-height`, token colours, focus border) and a clear button while there is text.
- Keys typed in the search box do not reach `mat-select`: letters do not jump to options and Space does not select one. Escape closes the panel. Arrows, Tab and Enter still work on the list.
- Closing the panel clears the search, so the next open shows the full list.
- Do not add a second search input inside a `mat-select`. Use the component's `searchPlaceholder` to change its label.

## Layering rule
A shared widget must not import module code (dialogs from `@modules/...`) or permission services. The caller owns dialogs and permissions and passes behaviour in through `showAddNew`, `canEditSelected`, `addNew`, `editSelected` and `upsertItem()`.

## Fixed (2026-12-04)
- Colours and inline styles moved to classes (`.mfsf__*`) using the DROPDOWN tokens.
- Dialog and permission imports removed. The vendor create form now owns the State and City dialogs.
- `searchPlaceholder` input added.
- "No results" row added (shown only when a search has no matches).
- The "Add New" row is a div, not a `mat-option`, so it cannot select an undefined value.
- The search subscription is cleaned up on destroy.

Still to check: keyboard behaviour (arrow keys, Escape, Enter) of the search box inside `mat-select` when used in a dialog.

## Migration (proposal, not started)
Current state of the app: 2,302 raw `mat-select` uses in 467 files. This count includes selects with and without search; I have not split them. Search is split across four mechanisms: `app-mat-form-select-filter` (92 uses), `mat-select-filter` (354 uses), `ngx-mat-select-search` (7), and custom search code (a search input inside `mat-select` in about 108 files, and `filtered*` subjects in about 242 TS files; these overlap).

Proposed order:
1. Fix the gaps above in `app-mat-form-select-filter`.
2. Move new code to it immediately (this file is the rule).
3. Replace `mat-select-filter` and the custom `filtered*` search with it, one module at a time, when a screen is next touched. Each replacement should delete the custom TS code it replaces.
4. Leave the 2,000+ plain `mat-select` uses alone unless they need search.
