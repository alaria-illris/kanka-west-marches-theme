# WestMarches Reborn

WestMarches Reborn is a dark theme for the Kanka world "Fight a Dragon." It rebuilds the
old **WestMarches - Dark Mode Theme** plugin (MisterHims, v0.2 beta, 2022) for Kanka v4,
and keeps its colours, background art, and sidebar textures.

The theme sets no fonts. Your OpenDyslexic style sets the body font, and the
Calligraphic Headings V2 plugin sets the headings.

## Files

| File | What it is |
| --- | --- |
| `dist/westmarches-reborn.css` | The theme. Paste it into Kanka as a new Theming style. |
| `dist/opendyslexic-fonts.css` | Your OpenDyslexic style with the calendar tweaks removed. Paste it over the old style. |
| `reference/` | The original WestMarches CSS, your previous Theming style, and Calligraphic Headings V2, for reference only. |

There's no build step. Edit `dist/westmarches-reborn.css` directly.

## What the theme does

- **Colours:** the WestMarches palette (dark blue backgrounds, tonic red accents, and
  blue links), applied mostly by re-pointing Kanka's own colour variables.
- **Background:** the Concept-Cube "Fantasy Landscape V" image behind the whole page,
  fixed while scrolling.
- **Left sidebar:** a dark gradient and shadow, the stone texture behind each section
  heading, and the gold underline on hovered or active items.
- **Tables and buttons:** a red underline under table headings, a softer row hover,
  tonic red buttons inside boxes, and tonic red warning and danger alerts and badges.
- **Entity pages:** red markers on the active tab and entity menu item, brighter
  right-sidebar titles with separators, and a red glow on hovered links.
- **Forms:** dark inputs with light text, link-blue checkboxes, and a dark CSS editor,
  permissions screen, and reorder lists.
- **Calendar:** today in light tonic red, named weeks in grey, dark default events, and
  your three calendar tweaks (square days, yearly month boxes, and month title bars),
  recoloured to the WestMarches palette.
- **Dashboard:** less padding on an imaged header and a dark map widget background.

## Install

1. In your world, open **Theming** and create a new style. Paste in
   `dist/westmarches-reborn.css`.
2. Open your existing OpenDyslexic style and replace its contents with
   `dist/opendyslexic-fonts.css`. The calendar tweaks now live in the theme, so leaving
   them in the old style would apply them twice.
3. Keep **Calligraphic Headings V2** installed as a plugin.
4. Uninstall or disable the old **WestMarches - Dark Mode Theme** plugin.

### Style order

Put the styles in this order on the Theming page:

1. `westmarches-reborn.css`
2. `opendyslexic-fonts.css` (last, so it wins on fonts)

Kanka's source loads its own CSS first, then plugin CSS, then your Theming styles in
their set order. Calligraphic Headings V2 still wins on headings, because neither style
sets a font on `h1` to `h4`. Check the order in your browser, because this is read from
Kanka's source and wasn't tested live.

To change the background, edit `--wm-background-image` near the top of the theme.

## Known limits

- The background and sidebar images are hotlinked from another Kanka campaign (92778),
  for private use only. If that campaign removes them, the images disappear. Upload
  copies to your own campaign and update the URLs in the palette section to avoid this.
- Kanka v4 boxes no longer have a header element, so the theme skips the red underline
  and larger title under box headers.
- The old sidebar "add entity" button no longer exists. The theme colours the header's
  quick-create button instead.
- Kanka's sidebar is 240px wide, so the 264px stone texture is cropped slightly at the
  sides.
- Muted text uses 50% opacity instead of the original 30%, to keep it readable.
- The yearly calendar layout assumes 28-day months, no named weeks, and a start offset
  of 0.
- Today's cell keeps its red colour in the yearly view. The original tweak's dark cell
  background would have hidden it.

## Things to check in your browser

The theme marks these rules `/* UNVERIFIED */`, because the selectors couldn't be
confirmed in Kanka's source:

1. **Title strips:** the campaign name in the sidebar header and the right-sidebar
   section titles (Pins, Profile, and History) are forced transparent. No Kanka or theme
   rule was found that paints them, so if a strip remains, another style is causing it.
2. **Quick-create button:** `.quick-creator-button` in the header, standing in for the
   old sidebar button.
3. **Table row hover:** `.table tbody tr:hover`. Kanka may not add a row hover at all.
4. **Badges:** `.badge-warning` and `.badge-error`.
5. **Right-sidebar separators:** `.sidebar-elements > div > *`, checked only against the
   Profile section.
6. **Dropdown placeholder:** `.ts-control input::placeholder` in Tom Select fields.
7. **Attribute lock icon:** `.fa-unlock-keyhole` and `.fa-lock-keyhole` inside
   `.entity-attributes`.

These selectors were checked against Kanka's source (commit `f044184`, December 2026)
but not tested live: the page wrapper, sidebar menu, table headings, entity tabs and
menu, right-sidebar titles, inputs, the CSS editor, permissions, reorder lists, calendar
cells and events, the dashboard header, and the map widget.

## Credits

- Original theme: MisterHims, WestMarches - Dark Mode Theme v0.2. This rebuild reuses
  its colours and image URLs, not its code.
- Background art: Concept-Cube, "Fantasy Landscape V."
