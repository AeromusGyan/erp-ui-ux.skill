# Design system

Company brand and existing tokens come first. `assets/_tokens.scss` is the default: copy it into `src/styles/` and import it once globally.

## One source of truth
- **Angular Material:** define the theme with the API for the installed Material version (it differs across versions; check before writing) using palettes that match the tokens.
- **Bootstrap:** override its Sass variables or CSS variables from the same values. Sass color functions need real values, not `var()`.
- **Tailwind:** map theme colors, spacing and radius to the token variables, in the config format of the installed version.
- Remove old duplicate variables as screens migrate.

## Color use
| Role | Use |
|---|---|
| Primary | main action, active tab, links, selection |
| Success | approved, completed, in stock, paid |
| Warning | pending, low stock, due soon |
| Danger | rejected, overdue, out of stock, destructive action |
| Info | in progress, in transit |
| Neutral | draft, closed, cancelled |

One status means one color in every module. Keep a single status-to-style map in shared code. Status chips use the subtle background with the strong text color.

## Type and layout
- Body 14px, table 13-14px, page title 20px. Two or three weights.
- 4px spacing scale. Group with space and headings before adding boxes.
- Numbers right-aligned with tabular figures; consistent date, currency, quantity and unit formats through shared pipes.
- Compact density by default on desktop; comfortable for touch use (warehouse, shop floor).
- One icon set. Icon-only buttons need a tooltip and `aria-label`.
