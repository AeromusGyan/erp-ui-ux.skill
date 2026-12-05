# Listing pages: rows, search and toolbar (pkr-kitchen-frontend)

Every list page in the app has the same toolbar: a **Rows** dropdown on the left and a **search** box on the right, above the grid. Use this pattern for any new list, and when you change an existing list, move its toolbar to it.

Reference: the Shift List page (`@modules/hrms/shift-master/shift-list`), as in the screenshot of 2026-12-05.

## Page layout (top to bottom)
1. **Page header:** the module name (`HRMS`, large) and the breadcrumb (`Shift > Shift List`, the last item bold). Primary action on the right (`app-button variant="primary"`, for example "Add Shift").
2. **Toolbar card:** white, one row, subtle border, rounded corners, padding about 12px 14px.
   - Left: the Rows dropdown.
   - Right: the search box.
3. **Banner** for a load error, with Retry (tertiary). Stays until resolved.
4. **Loading** line with a spinner and text ("Loading shifts…").
5. **Grid** (ag-grid, alpine theme, client or server pagination).

## Rows dropdown
- Label "Rows" in muted text, then a bordered select with the current value, chevron on the right.
- Options: **10, 100, 500, 1000** (standard, used by the Shift List and most pages). Default is the first option, 10.
- Native `<select>` with `aria-label="Rows per page"`. Changing it sets the grid page size and returns to page 1.
- Do not add a second page-size control at the bottom of the grid.

Markup:
```html
<label class="list-rows">
  <span>Rows</span>
  <select #pageSize (change)="onPageSizeChanged(pageSize.value)" aria-label="Rows per page">
    <option *ngFor="let size of pageSizes" [value]="size">{{ size }}</option>
  </select>
</label>
```
```ts
readonly pageSizes = [10, 100, 500, 1000];
onPageSizeChanged(value: string): void { this.gridApi?.paginationSetPageSize(Number(value)); }
```

## Search box
- One input in a bordered box with a search icon at the left (Material icon `search`).
- Placeholder names the list: "Search shifts...", "Search employees...". Use the plural noun and three dots.
- `aria-label` matches the placeholder.
- Search as the user types, debounced (about 300 ms), and filter the grid through its quick filter. Searching returns to page 1.
- Show a clear button (Material icon `close`, `aria-label="Clear search"`) while there is text. Clearing it shows all rows again.
- Width about 320 px on desktop; full width on narrow screens.
- Do not use Bootstrap `bi-search` icons or the old `filter-text-box` id in new code.

Markup:
```html
<div class="list-search">
  <mat-icon class="list-search__icon" aria-hidden="true">search</mat-icon>
  <input #search type="text" class="list-search__input" placeholder="Search shifts..."
         aria-label="Search shifts" (input)="onSearch(search.value)" />
  <button *ngIf="search.value" type="button" class="list-search__clear" aria-label="Clear search"
          (click)="search.value = ''; onSearch('')"><mat-icon aria-hidden="true">close</mat-icon></button>
</div>
```

## Empty and error states (every list)
- **No rows yet** (nothing created): icon, title "No shifts yet", and a primary action when the user may add one.
- **No rows for the search or filters**: title "No shifts match your search", hint "Check the spelling, or clear the search." with a Clear search button.
- **Load error**: the banner above, with Retry. The grid stays empty, not blank.
- **No permission**: the no-permission state (see `SKILL.md`, "Permissions in screens").

## Tokens and styling
- Colours and sizes come from `_variables.scss` only (the DROPDOWN and BUTTONS sections, plus `$erp-border-subtle`, `$erp-border-control`, `$erp-focus-border`, `$erp-text-muted`, `$erp-neutral-50`).
- Input height `$erp-button-height` (36px). Radius 8px on the search box and the select.
- Focus: a 2px `$erp-focus-border` outline or border, never removed.

## What not to do
- No page-specific toolbar class names (`emp-toolbar`, `sl-toolbar`, `sl-search`, `emp-search-box`). Use the shared names above when you build a list.
- No second search box on the same page.
- No `Rows` select at the bottom of the grid.
- No `bi-search` icon, no `filter-text-box` id, no inline styles.

## Migration status (recorded 2026-12-05)
- Rows options: 452 pages use 10/100/500/1000. 21 use 50 and 14 use 25. Move the outliers to the standard when you touch them.
- Toolbar classes: page-local (`emp-*` on Employee List, `sl-*` on Shift List). A shared `app-list-toolbar` component is the next step; until it exists, copy the markup above and keep the same class names.
- Search placeholders vary across pages. Rename them to "Search <plural noun>..." when a page is touched.

## Checklist for a list page
- [ ] Header with breadcrumb and primary action
- [ ] Toolbar card: Rows on the left, search on the right
- [ ] Rows options 10, 100, 500, 1000; default 10; page resets on change
- [ ] Search with icon, placeholder "Search <plural noun>...", clear button, debounced
- [ ] Loading, error banner with Retry, two empty states, no-permission state
- [ ] Tokens only; no inline styles
- [ ] `aria-label`s on the select and the search input
