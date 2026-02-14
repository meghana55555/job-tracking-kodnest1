# KodNest Premium Build System — Implementation

## Usage

1. **Design tokens** — Load first in every page or app entry:
   ```html
   <link rel="stylesheet" href="styles/design-tokens.css">
   ```

2. **Base layout & components** — Load after tokens:
   ```html
   <link rel="stylesheet" href="styles/base-layout.css">
   ```

3. **HTML structure** — Use the layout classes as defined in `DESIGN_SYSTEM.md`:
   - `.kn-app` → wrapper
   - `.kn-topbar` (project, progress, status)
   - `.kn-context-header` (headline, subtext)
   - `.kn-main` → `.kn-workspace` (70%) + `.kn-panel` (30%)
   - `.kn-proof-footer` with checklist

4. **Components** — Use `.kn-card`, `.kn-btn--primary`, `.kn-btn--secondary`, `.kn-input`, and status modifiers (e.g. `.kn-topbar__status--in-progress`) as needed.

Do not override tokens with arbitrary values. Keep spacing to the five values (8, 16, 24, 40, 64px) and colors to the defined palette.
