# Theme System

EVE Flipper includes runtime theme switching with palette, mode, and font-size controls.

## Modes

- `dark`
- `light`
- `auto` (follows OS preference)

## Built-in Palettes

Current built-ins:
- `classic`
- `caldari`
- `amarr`
- `minmatar`
- `gallente`
- `serpentis`

Each palette defines core CSS variables (`bg/panel/accent/text/dim/success/error/border`) and derived UI colors.

## Custom Palettes

Theme switcher supports:
- create custom palette from current colors
- separate dark/light color sets inside one custom palette
- edit/delete custom palettes
- import/export via clipboard JSON

## Font Size

Available sizes:
- `XS`, `S`, `M`, `L`, `XL`

Current default is **S** (`sm`, 13px base).

## Storage

Theme state is persisted in `localStorage`:
- `eve-flipper-theme` (mode, active palette, font size)
- `eve-flipper-custom-palettes` (custom palette definitions)

## Technical Notes

- Theme is applied via `html[data-mode][data-palette]` and CSS variables.
- Custom palette preview is applied live and can be reverted on cancel.

## See Also

- [[Configuration]]
