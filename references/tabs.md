# Tabs and step tabs (pkr-kitchen-frontend)

One design for every tab bar: a single segmented bar, full width, with a number, an icon and a label on each segment. Use it for ordered steps (Employee Details 1–6) and for sibling views of one record (Overview, Documents, History). Do not add a second tab style.

Reference: Employee Details (`@modules/hrms/employee-master/employee/employee-create`), as in the screenshot of 2026-12-05.

## Anatomy
- **Container:** `<nav class="…" aria-label="…">` directly under the page header, with the same side padding as the header (15px), so the bar lines up with the title and the Back To List button.
- **Group:** one bordered box (1px `$erp-border-control`, radius 10px, white, clipped), segments of equal width (`flex: 1 1 0`). The group is `min-width: max-content`, so on narrow screens the bar scrolls sideways instead of wrapping.
- **Segment:** number (22px circle), icon (20px Material icon), label (13.5px, semibold, one line). A 1px `$erp-border-subtle` line separates segments.
- **Number:** use it when the order matters (steps). Leave it out for sibling views that have no order, and keep the icon and label.

Markup from the reference, with the number and the icon as the first two parts of each segment:
```html
<nav class="steps" aria-label="Employee details sections">
  <mat-button-toggle-group class="steps__group" name="section" aria-label="Employee details sections">
    <mat-button-toggle value="basic-details" [routerLink]="['basic-details']" routerLinkActive
                       #rla1="routerLinkActive" [checked]="rla1.isActive">
      <span class="step__num" aria-hidden="true">1</span>
      <mat-icon aria-hidden="true">badge</mat-icon>
      <span class="step__label">Basic Details</span>
    </mat-button-toggle>
    <mat-button-toggle value="personal-details" [routerLink]="['personal-details']" routerLinkActive
                       #rla2="routerLinkActive" [checked]="rla2.isActive" [disabled]="!hasEmployee">
      <span class="step__num" aria-hidden="true">2</span>
      <mat-icon aria-hidden="true">person</mat-icon>
      <span class="step__label">Personal Details</span>
    </mat-button-toggle>
    <!-- one toggle per section -->
  </mat-button-toggle-group>
  <p class="steps__hint" *ngIf="!hasEmployee">Save Basic Details first to open the other sections.</p>
</nav>
```

Styles come from `_variables.scss` only (the reference uses `$erp-action-primary`, `$erp-action-text`, `$erp-info-subtle`, `$erp-border-control`, `$erp-border-subtle`, `$erp-neutral-50`, `$erp-text-strong`, `$erp-text-muted`, `$white`). The `.mat-button-toggle` internals need `::ng-deep` in the component, because the label wrapper sits inside Material's template. Scope it under `:host` and keep it in this one file.

## States
| State | Look |
|---|---|
| Default | white, strong text, primary icon, plain number circle |
| Hover | neutral-50 background (not on the current or disabled segment) |
| Current | primary fill, action text colour, number circle inverted |
| Disabled | muted text and icon, neutral-50 background, not clickable |
| Error or count marker (optional) | small dot or count beside the label, plus text in the segment's `aria-label`. Never colour alone |

The current state comes from `routerLinkActive` (or the active tab index), not from a separate flag. Add `ariaCurrentWhenActive="step"` on `routerLinkActive` so screen readers hear the current step.

## Behaviour
- **Routing:** each step or tab has its own route, so the URL shows the current step and Back, refresh and links work. Do not keep the current step only in a component field.
- **One navigation path:** navigate with `routerLink` only. Do not also call `router.navigate` from `(click)` on the same segment: two navigations for one click are a bug waiting to happen. The employee page does both today; fix this when the page is next changed.
- **Gating:** a step that needs a saved record is disabled until the record exists, and the hint line says what unlocks it. Do not hide the locked steps; the user should see the whole process.
- **Lazy load:** each step loads its content when opened. Do not load all steps up front just to show their counts.
- **Unsaved input:** switching step with unsaved changes asks first ("Discard changes?" or "Save and continue"). Use a route guard for this, not a silent switch.
- **Keyboard and focus:** the group is keyboard operable, focus is visible (2px `$erp-focus-border`), and each segment has a text label, so it reads correctly with icons hidden.
- **Responsive:** the bar scrolls horizontally when it does not fit; labels stay on one line.

## Limits
- About seven segments at most. More than that means the screen should be split or the steps grouped.
- Sibling tabs: the same bar, without numbers, and no disabled state unless the tab needs a saved record.

## What not to do
- No `mat-tab-group` or `mat-tab` for new screens.
- No custom `tab_menu` or `main-button` tab components, and no Bootstrap `nav-tabs` or `nav-pills`.
- No `mat-stepper` for a section list that users may open in any order. Use the step bar above.
- No step state kept only in a component variable. The URL is the source of truth.
- No colour alone for the current or error state.

## Migration status (recorded 2026-12-05)
- `mat-tab-group`: 43 uses in 42 files.
- `mat-tab` (inside those groups): 108 uses.
- Custom `tab_menu` or `main-button` bars: 66 files.
- Step or stepper classes: 15 files. `mat-stepper`: 3 files.
- Bootstrap `nav-tabs`: 1 file.

Move a screen to this design when you change it. A shared `app-step-tabs` component (inputs: steps with label, icon, route, disabled, hint; output: none, navigation is by route) is the next step. Until it exists, copy the markup above and keep the class names consistent.

## Checklist
- [ ] Uses the step bar (not mat-tab-group, custom tabs or nav-tabs)
- [ ] Number shown only for ordered steps; icon and label on every segment
- [ ] Each step has a route; current step comes from routerLinkActive
- [ ] `aria-label` on the nav and the group; `ariaCurrentWhenActive` set
- [ ] Locked steps disabled, with a hint saying what unlocks them
- [ ] Unsaved changes guarded when switching
- [ ] Scrolls on narrow widths; checked at 1366x768 and 1920x1080
- [ ] Tokens only; no inline styles
