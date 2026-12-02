# Lumen DS

## Design tokens

`resources/tokens.json` is the Figma variables export and the source of the
published `/tokens.json` catalog. `scripts/token-overrides.json` contains
temporary values for missing export references.

Run `npm run sync:tokens` (or `npm run tokens`) after updating the export. It
generates `src/tokens.lumen.css` from the same catalog used by `/tokens.json`,
including dark-theme overrides and Tailwind aliases, following the Modern
project's sync convention. Do not edit the generated stylesheet. Dark-only
tokens use `initial` in the light theme.

`npm run build` synchronizes tokens before compiling CSS and publishing the
static catalog. Development uses the generated snapshot; rerun the sync command
after changing the export.

## Icons

`<pp-icon>` (defined in `public/app.js`) injects the SVGs from
`public/assets/icons/`, resolved through `/icons.json`. It follows the same API
as Pega Plantao Modern:

```html
<pp-icon type="sidebar" name="calendar" class="size-6"></pp-icon>
<pp-icon type="tools" name="lock" color="secondary" tone="solid"></pp-icon>
<pp-icon type="tools" name="lock" color="custom" tone="solid"
         style="--pp-icon-color: var(--pp-palette-primary-700)"></pp-icon>
```

- `color`: `primary`, `secondary`, `tertiary`, `cyan`, `gray`, `green`, `red`,
  `white`, `black`, or `custom` with `--pp-icon-color`. Only the main color
  (`#1678DC`, or white in monochrome variants) changes.
- `tone="solid"` paints the whole icon in one color.
- `monochrome` / `data-monochrome` and `filled` pick the SVG variant.

The rules live in `src/input.css`.
