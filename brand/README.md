# Brand assets

Source-of-truth StableHeat logo files. **Not deployed** (this folder lives
outside `public/`, so Astro never publishes it).

| File | What |
| ---- | ---- |
| `StableHeat_Logo.pdf` | Logo sheet: three lockups (color, grayscale, all-navy) + the roundel mark |
| `StableHeat_Logo.ai`  | Adobe Illustrator source |

## Brand colors

| Token | Hex | Use |
| ----- | --- | --- |
| Navy  | `#17324A` | Ring + outer bars, "STABLE" wordmark |
| Rust  | `#B94E3A` | Middle bar, "HEAT" wordmark |
| Gray  | 72% black | Monochrome variant |

Typography on the official lockup: **Gomme Sans SemiBold** (wordmark),
**Myriad Pro Regular** (tagline).

## Where the mark is used on the site

The roundel is recreated as scalable SVG in
`src/components/BrandMark.astro` (header, footer) and `public/favicon.svg`.
If conversion tooling (Inkscape / poppler / Illustrator) becomes available,
regenerate exact-vector lockups from the files above.
