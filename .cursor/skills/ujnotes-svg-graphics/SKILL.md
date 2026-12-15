---
name: ujnotes-svg-graphics
description: Create and verify Ujnotes Resource SVG diagrams and theme-aware SVG covers, including asset registration and raster fallbacks.
---

# Ujnotes SVG graphics

Use editable SVG for diagrams and alphabet or process examples. Ordinary covers follow `site/project/IMAGE_STYLE.md`; explicitly requested explanatory covers can use SVG and meaningful labels.

## Concept and style

- Prefer recognizable objects and explicit operations over abstract decoration. Show or explain every key, control, or object named in the analogy.
- Preserve the real operation and its limits. Verification graphics must distinguish detecting a change from preventing one. Name the actual algorithm when its behavior matters instead of presenting a scheme-specific mechanism as universal.
- Use muted slate outlines and primary text such as `#40516f`, rounded geometry, and restrained accent colours. Preserve user-approved visual details across revisions.
- Keep prose in native Notion blocks. Store article diagrams as standalone SVG resources in the article's directory. Use the same name under the language prefix for localized copies.
- In Notion use a 🏞️ callout with `name|svg|alt text|true`. Use the filename stem without the extension. The last field centres the image. Check the diagram in the local article preview.

## Theme and placement

1. Give a standalone SVG a numeric `viewBox`, a title and a description. Scope styles and IDs per diagram. Legacy inline graphics use the page's `html.dark-mode` class.
2. Give standalone SVGs internal palettes with `prefers-color-scheme`. Standalone SVG images can inherit `color-scheme`, while embedded objects can continue to follow the OS theme. Give diagram objects their own contrasting background and check them in both site modes.
3. SVG covers default to tile size. Add a `hero` role in `config/Image_display.tsv` for a wide explanatory cover. Image lookup prefers SVG when both SVG and JPG exist.
4. Register base diagram URLs in `Config/Url.tsv` and localized ones in `Url_<lang>.tsv`. Use canonical flat cover URLs `/{slug}.svg` and `/{slug}.jpg`; follow the publishing skill for index layouts and syncing existing JPG bytes.

## Verify and export

- For rounded diagrams, paint the SVG canvas edge to edge and clip the embedding element in the containing page. A single clipping edge lets the page background show through the cutouts without a pale seam from the embedded canvas. Register supporting stylesheets under the site's shared `/resource/` URL prefix. Declare the site font directly in the SVG and keep a fallback for scripts it does not cover.
- Inspect the actual article's light and dark toggles and thumbnail view. OS-theme emulation alone does not verify the site's manually selected theme. Check labels, arrow direction, contrast, clipping, and operation order.
- Verify deployed SVG and fallback routes after publication.
- When rasterizing with browser canvas inside an SVG document, use `document.createElementNS('http://www.w3.org/1999/xhtml', 'canvas')`. Plain `createElement('canvas')` there can create an element without `getContext`.
