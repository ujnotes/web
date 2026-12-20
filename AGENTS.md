# Agent instructions

Follow the workspace conventions in the parent AGENTS file [`../../AGENTS.md`](../../AGENTS.md) (`D:\Ujnotes\AGENTS.md`).

## Capture new learnings

When something new is learned, persist it: update a dedicated skill under `D:\Ujnotes\Website\.cursor\skills\` (and the tracked copy in `.cursor/skills/` in this repo for publish-pipeline skills) or add a short rule here / in `D:\Ujnotes\AGENTS.md`. Do not leave the lesson only in chat.

## Git commits

- When a task is completed, show the proposed commit message, then create the commit.
- Do not leave completed work uncommitted unless the user explicitly asks to skip the commit.

## Article cover URLs

- Fetch and list article covers as `/{slug}.jpg` (example: `https://ujnotes.local/world/philosophy/life.jpg?mode=prod`).
- Never use `/{slug}/index.jpg` as the Url.tsv / Tiggu / local preview cover URL.
- Baked `interim`/`public` preview hosts map `/{slug}.jpg` via `.htaccess`; production maps the same canonical URL via `firebase.json` rewrites onto `/{slug}/index.jpg`.
- See parent `AGENTS.md` section “Ujnotes article cover URLs” for the full rule.

## Production deploy trigger

- `ujnotes.com` deploys when `ujnotes/web-public` `main` is pushed (Firebase Hosting GitHub Action).
- That push is manual: local `publish-notion.ps1` / `publish-notion-subtree.ps1`, or the `Publish page from Source` `workflow_dispatch` on `ujnotes/web`.
- Notion database polling (15-minute cron) is parked. Do not restore it. The planned replacement is a URL hook / dashboard trigger.

## Local Notion subtree publishing

- Use `publish-notion-subtree.ps1` for an existing canonical article and its descendant articles. It is the supported path for shared-cover fan-out, one-time canonical queuing, configured-runner batch publication, atomic nested translations, and production cover hash verification.
- Run `-DryRun` when the subtree or source is uncertain. Require the exact supplied source to exist and already contain JPEG data; do not silently substitute or convert a similarly named file.
- Keep single-route builds genuinely isolated by filtering the canonical ID table and every localized `ID_<lang>.tsv` to the selected slug. Rebuilding all localized routes for every selected row is a publisher bug.
- Use canonical `/{slug}.json`, `/<lang>/{slug}.json`, and `/{slug}.jpg` verification URLs, with explicit UTF-8 decoding for localized content. XURL AJAX uses `/{slug}.json`; HTML-only publishes leave in-app navigation stale. Do not verify through deployment-only `/index.*` paths.
- Obsolete flat `public/{slug}.json` or `.html` beside `{slug}/index.*` shadows Firebase rewrites. Isolated Tiggu may emit only those flats; `Resolve-StagedPageArtifacts` must install `{slug}/index.*` first, then `Remove-ShadowingFlatArtifacts` must delete the flats.
- Default `-NcmsProject` is `D:\Ujnotes\Website\ncms`. After copying each rendered PHP variant, run `Protect-TimelineDates.py` so Timeline `<span class='date'>` columns survive NCMS overwrite. Missing `Component_image.php` files must fall back to `/resource/placeholder.svg` so PHP 8.4 cannot leak HTML into `/{slug}.json`.
- When merging `Config/ID.tsv`, preserve an existing Type. Do not force `article` on pages such as Timeline.
- Localized `ID_<lang>.tsv` descriptions must match Notion metadata exactly.
- Invoke as `& .\publish-notion-subtree.ps1 -RootSlug <slug>` from this directory. Do not wrap in `powershell.exe -File`; that breaks the embedded Python `-c` snippets.
- An isolated child publish does not rebuild parent listing HTML. Republish the listing slug to refresh child tiles (placeholder.svg on `/computer/game` while `/computer/game/doom` is already correct).
- Covers already on disk: omit `-CoverSource`.
- Set `[Console]::OutputEncoding` / `$OutputEncoding` to UTF-8 no BOM and `$env:PYTHONUTF8=1` before capturing NCMS Python. OEM CP437 turns Hindi into mojibake and fails the built-JSON description check. `NCMS_RESULT` must use `ensure_ascii=True`; read generated JSON/PHP with `Read-Utf8Text`.
- Homepage is slug `root` and bakes to `public/index.html`. It is not a Notion-queued article. Do not run `publish-notion.ps1 -Slug root` (that overwrites `Root.php` tree markup). Isolated child publishes do not rebuild homepage tiles.
- Rebuild the homepage with Tiggu: write a temporary `Config/Render.lsv` containing only `root`, delete stale `public/index.html` first (Tiggu `check()` ignores Resource/Url.tsv cover changes), run Tiggu through the renderer selected by `D:\Ujnotes\Website\console\config.yaml` (prefer `runner: native`), copy `public/index.html` into `web-public`, commit, and push. Delete `Render.lsv` afterwards. Do not commit it.
- Never edit `web-public` / GitHub raw HTML by hand (no search-replace on `build/public/*.html`). Production files are minify output. Always render into `interim`, let Tiggu minify into `public`, then publish that. If a tile or script src is wrong, fix source or rerun Tiggu, then publish.
- `Config/Translations.tsv` component slugs must reflect current canonical paths (e.g. `technology/computer/...` instead of legacy `computer/...`), otherwise Tiggu halts with "Translated component not found: <lang>/<slug>".
- Every row in `Config/Url.tsv` and `Url_<lang>.tsv` must return HTTP 200 on `ujnotes.local`. If any row 404s (such as invalid `.jpg` rows for `.svg` site pages or ungenerated covers), Tiggu's `download()` sets `Halt=TRUE` and fails the bake with exit code 1.
- In `Root/.htaccess`, exclude `/manifest.json` from the catch-all `RewriteRule ^(.*?)\.json$ Framework/HTML/Component.php [L]` (`RewriteCond %{REQUEST_URI} !^/manifest\.json$`), so `manifest.json` routes to `Framework/Files/Manifest.json.php` and returns HTTP 200.

## Resource → URL list

**Resource → URL list:** When you add a file under `root/Resource/` that must appear in production (covers, logos, static images), also add a matching row to the site’s bake URL list (`Config/Url.tsv` / `URL.tsv`, and `Url_<lang>.tsv` when language-specific). Empty Path + Name + Extension → public `/{name}.{ext}` (usual for covers like `faq.svg`). Path `resource/` → public `/resource/{name}.{ext}`. Live PHP may work from Resource alone; baked Firebase/`web-public` only gets assets Tiggu fetches from that list. Do not hand-edit `interim/`/`public/`/`web-public` for new assets—update Resource + Url list, then bake and publish.

## Article editing and publication verification

- Use gentle, considerate language around death, illness, and other sensitive events. Avoid blunt second-person hypotheticals such as “if you die.” Describe the circumstances or the needs of those affected.
- Keep narrative prose distinct from calculations. Use native Notion equations for formulas and compact tables for comparisons and numerical inputs; historical dates can stay in narrative prose. Match Notion's centered KaTeX typography and open equation spacing on the website. NCMS renders with pinned build-time KaTeX and retains presentation MathML as a fallback. Use supported LaTeX syntax, avoid text-heavy lists and unnecessary equation borders, and verify desktop and mobile rendering.
- When detailed mathematics interrupts a conceptual story, consider a separate linked mathematics article so readers can choose their level of depth. Keep tables compact, with gently rounded outer corners and clear internal dividers.
- A Notion row with status `publish` is queued for publication. Run the single-article workflow with the exact slug, validate the materialized HTML and JSON, and confirm the canonical URLs return HTTP 200. The publisher marks the row `published` only after live verification.
- Firebase Hosting file rewrites must explicitly map each canonical JSON/JPG/SVG route to its corresponding index artifact. The dynamic destinations `/:1/index.*` do not resolve on this site and shadow exact routes; the publisher removes those invalid rules.
- Keep single-article sitemap translation-group validation scoped to the selected slug, while retaining the live audit of sitemap URLs and honoring configured redirects. Remove identical duplicate sitemap entries without discarding conflicting metadata.
- Verify long article titles at a 390 px viewport. If the title container causes overflow, test `#title-container { min-width: 0 }` and retain the article-specific rendering adjustment in Notion.
