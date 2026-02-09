# Theme System

EVE Flipper includes a built-in theme engine with dark/light modes, multiple color palettes, and full customization support.

## Modes

| Mode | Description |
|------|-------------|
| **Dark** | Dark background with light text (default) |
| **Light** | Light background with dark text |
| **Auto** | Follows your operating system preference |

## Built-in Palettes

Several pre-designed color schemes are available out of the box. Each palette defines colors for:
- **Accent** — Primary highlight color (buttons, links, active elements)
- **Background** — Main background color
- **Panel** — Card/panel background
- **Border** — Border and separator colors
- **Text** — Primary and secondary text colors
- **Dim** — Muted/secondary text

## Custom Palettes

### Creating a Custom Palette

1. Open the **Theme Switcher** (palette icon in the header)
2. Click **"Create Custom"**
3. Use the **color picker** for each color variable
4. Changes apply **live** as you edit — preview in real-time
5. Name your palette and save

### Per-Mode Customization

You can set different palettes for dark and light modes. Your dark mode palette won't affect light mode and vice versa.

### Import & Export

Share custom palettes with other users:

- **Export** — Copies your palette as JSON to clipboard
- **Import** — Paste a JSON palette from clipboard

This makes it easy to share themes in Discord or on forums.

## Font Size

Five font size levels are available:

| Size | Label |
|------|-------|
| **XS** | Extra small |
| **S** | Small |
| **M** | Medium (default) |
| **L** | Large |
| **XL** | Extra large |

Font size affects all UI elements proportionally.

## How to Access

Click the **palette icon** (🎨) in the application header bar to open the Theme Switcher panel.

## Storage

Theme preferences are stored in your browser's `localStorage`:
- Selected mode (dark/light/auto)
- Active palette name
- Custom palette definitions
- Font size preference

Settings persist between sessions and page reloads.

## See Also

- [[Configuration]] — Other application settings

---

[← Back to Home](Home)
