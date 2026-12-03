# Forms and validation

## Layout
Sections with headings, in the order users work. One or two columns; line items in an editable grid. Labels always visible (placeholders are not labels). Mark required fields consistently. Smart defaults. Searchable select for long master lists (item, vendor, customer). Sticky action bar on long forms.

## Validation behaviour
- Validate after a field is touched or on submit, not while first typing.
- On failed submit: summary at top, focus the first invalid field, mark tabs and sections containing errors.
- Messages say how to fix: "Quantity must be between 1 and 500", not "Invalid input".
- Show async checks (duplicate code, GSTIN) as pending, debounced.
- Cross-field rules (delivery date on or after order date) display next to the related fields.
- Never clear what the user typed after an error.
- A disabled action needs a visible reason.

## Server is the authority
Repeat every rule in the Node.js layer. Map API field errors back onto the matching form controls; show others in a banner. Check stock, credit limit and approval rights on the server.

## Implementation
Typed reactive forms; reusable validators in `shared/validators`; one shared field-error component with a central message map. Money and quantity precision must match the database; do not rely on floating point for totals.

## Common business rules (confirm each with the user before enforcing)
Positive quantities; received not above ordered beyond tolerance; issue not above available stock; discount within role limit; unique codes; valid tax IDs for the country; no posting in closed periods.

## Safety
Unsaved-changes guard; draft save for long documents; handle concurrent edits (version or updated-at check) with a clear message.
