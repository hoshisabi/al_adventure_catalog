# Adventure Catalog Master Task List

## 0. Theming (2026-06-12)
- [x] **Dual theme: parchment (default) / night sky** — shared with hoshisabi.github.io.
    - Theme tokens live in a marked `SHARED THEME TOKENS` block, kept identical in
      `assets/css/catalog.css` and `hoshisabi.github.io/assets/css/style.scss`.
    - Run `python check_theme_sync.py` after editing either block to confirm they match.
    - Toggle button in each page header (`assets/js/theme.js`); boot script in each
      `<head>` applies localStorage choice or OS preference before first paint.
    - `stats.html` charts read colors from the CSS variables and re-render on the
      `themechange` event.

## 1. High-Performance Data Architecture (New Optimization)
- [x] **Python: Generate Summary Index (`summary_index.json`)**
    - Only include fields needed for UI display/slicers (ID, Title, Code, Tier, Level, Campaign).
- [ ] **Python: Generate Search Index (`search_index.json`)** — tracked in [#8](https://github.com/hoshisabi/al_adventure_catalog/issues/8)
    - Create a map of `{ id: "normalized_search_string" }`.
    - Normalize: Lowercase, remove punctuation, concatenate Title + Code + Authors.
- [ ] **JS: Async Detail Fetching** — tracked in [#9](https://github.com/hoshisabi/al_adventure_catalog/issues/9)
    - Update `index.html` to load the small indices on page load.
    - Fetch `_data/{product_id}.json` only when a user selects an adventure.
    - Implement a simple JS cache for fetched details.

## 2. Python Aggregator & Data Quality
- [ ] **Validation Enhancements** (in `aggregator.py`)
    - Flag malformed `hours` or `apl` fields.
    - Add a "Sanity Check" build step: Ensure every index entry has a matching individual JSON file.
- [ ] **Deduplication Strategy**
    - Refine logic to handle duplicate codes or titles during aggregation.
- [ ] **Stats Generation**
    - Update aggregator to output `stats.json` for the stats dashboard.

## 3. Web UI Improvements
- [x] **Search Experience** — tracked in [#8](https://github.com/hoshisabi/al_adventure_catalog/issues/8)
    - The search box exists and filters `catalog.json` client-side (substring match on title, code, authors).
      With ~2,400 adventures a filter pass takes under 1 ms, so a separate `search_index.json` (§1) isn't
      needed for speed. Remaining gap vs. #8: search doesn't match campaign/season and doesn't ignore
      punctuation. Decide whether that's worth doing, then close #8.
    - [x] **Accent-insensitive search (2026-10-17)** — query and fields are NFD-folded, so `murghom` finds
      `PO-MURGHÔM-…` and `przeklety` finds "Przeklęty Klucz".
- [x] **Premier Organization (PO) filter** (2026-10-17)
    - PO = an organization with special WotC permission; very few adventures, so a dedicated filter helps.
    - Known POs: Border Kingdoms (`PO-BK-*`, `PO-BK2-*`, 38 entries), Murghôm (`PO-MURGHÔM-*`, 3 entries
      as of 2026-10-17), Baldman Games (`BMG-DRW`/`BMG-MOON`/`BMG-DL` and `-EP` variants, ~31 entries).
      BMG doesn't use the `PO-` prefix, so detection is a list of prefixes, not a `PO-` match.
    - Flag bit `8` in catalog `f`, set by the aggregator from the code (`is_premier_organization_code`).
      "Premier Organization" checkbox + chip in the UI, `?poOnly=true` in the URL. 71 adventures flagged.
    - Decided: older `CCC-BMG-*` / `CCC-BMG-MOON*` adventures are **not** PO (CCC-era content).
    - New PO regions: add the region to `DC_CAMPAIGNS` for its campaign. New non-`PO-` organizations: add the
      prefix to `PREMIER_ORG_CODE_PREFIXES`.
    - Parser recognizes any `PO-<REGION>-…` code, including non-ASCII regions.
- [ ] **Detail View** — tracked in [#9](https://github.com/hoshisabi/al_adventure_catalog/issues/9)
    - Create a UI component (modal or side-panel) to display the "fetched" individual adventure data.
- [x] **Result Counts** — "Showing X-Y of Z" updates with filters + search.
- [x] **Security: escape rendered data (2026-10-09)** — catalog text goes through `escapeHtml()`; private
      inventory links go through `safeUrl()` (absolute http(s) only). Before this, a crafted
      `?inventory=` URL could run script on the site's origin.
- [x] **Keyboard shortcuts (2026-10-09)** — ignore Ctrl/Meta/Alt combos and focused `<select>`s.
- [x] **Empty / loading states, active-filter count, view mode in URL (2026-10-09)** — "Show Filters (N)"
      when filters are active and the panel is closed; `?view=card` persists card view.
- [x] **Accessibility of grid view (2026-10-09)** — sort headers are buttons with `aria-sort`; rows are
      focusable and open card view on Enter/Space, with focus moved to the card; page labels are buttons.
- [x] **Removable active-filter chips (2026-10-09)** — one chip per active filter above the results.
      Clicking a value inside the results (pill, author, code) adds a chip without opening the filter
      panel, and scrolls the chips into view if they are off-screen.
- [x] **First/last page (2026-10-09)** — « » buttons in both paginations; Shift+←/→ shortcuts.
      WASD also works: A/D = previous/next page, W/S = first/last page. Button tooltips list the keys.
- [ ] **Clear Filters vs. display options** — Clear Filters leaves Show Product ID / Show Author on. Decide
      whether that's intended.
- [ ] **Items per page on resize** — `updateItemsPerPage()` runs only at startup.
- [ ] **Search debounce + console logging** — `applyFilters()` logs on every keystroke.
- [ ] **Replace Tailwind Play CDN with built CSS** — the CDN compiles in the browser on every visit and warns
      "should not be used in production" in the console.
- [ ] **Meta description / Open Graph tags** — shared links have no preview; `<title>` says "AL DC Catalog"
      while the heading says "AL Adventure Catalog".
- [x] **Card highlight colours in dark theme (2026-10-09)** — highlight uses a `.card-highlight` class built on theme tokens.

## Stats Page (2026-10-09)
- [x] **Season chart says what it leaves out** — `stats.py` emits `total` and `season_excluded`; the page
      notes how many adventures have no season or belong to other series.
- [x] **Readable forms** — campaign and seed charts are sorted horizontal bars (were pies with repeated
      colours and clipped legends); single-series bars have no legend box.
- [x] **Headline tiles** — total adventures and stats generation date.
- [x] **Click-through** — tier, duration, campaign and season bars open the catalog filtered to that value.
- [x] **Table view + load error message** — each chart has a "Show as table" view (with catalog links).
- [ ] **Duplicate seed name** — "I'd Like to Make a Return Please" and "I'd Like to Make a Return, Please"
      are counted separately; extend `normalize_seed_name()` or fix the `_dc` data. Also check the "Special" seed.
- [ ] **Unmerged season name** — one adventure has season "9 - Baldur's Gate: Descent into Avernus"; should
      normalize to "9 - Avernus Rising".
- [ ] **Season counts differ slightly from the catalog filter** — stats derive the season from the code when
      the stored season is empty (e.g. 13 - Planescape: 120 in stats vs 119 via `?season=`).

## Private Inventory Rethink (low priority, undecided — 2026-10-09)
- [x] **Escape inventory table (2026-10-09)** — `inventory.html` `renderTable()` wrote ID/URL/title into
      `innerHTML` unescaped; an imported inventory file could run script on every page load.
- [ ] **Decide whether to redesign the feature.** Current setup needs product IDs, a share link per PDF
      (only automated by `sync_local_inventory.py`, which reads Google Drive for Desktop's local DB), and a
      CORS-enabled hosted JSON for cross-device use. In practice only usable by the maintainer.
    - Idea under consideration (not agreed): per-adventure **Owned / Played / Ran** marks toggled in the
      catalog, stored in localStorage, with "Hide played" / "Owned only" filters. Bulk "owned" import via a
      bookmarklet on the DM's Guild library page (unverified: library page link format not checked).
      PDF links kept as an optional per-item field for power users.
    - Note: `index.html` now ignores non-http(s) private links, so `file://` fallbacks from
      `sync_local_inventory.py` no longer show an icon (browsers block http→file navigation anyway).
- [ ] **`PRIVATE_INVENTORY_HELP.md` is out of date** — refers to a "Private Inventory JSON URL" field and a
      "Try Example" button in the catalog filter panel, which no longer exist (both are on `inventory.html`
      now, as URL import). Has two sections labelled "Option B". Fix or rewrite once the redesign is decided.

## 4. Repository & Maintenance (Plan 2 Implementation)
- [ ] See "Data Handling & Repo Restructure (Plan 2)" below for the full plan (private fixtures submodule, `.gitignore`/pre-commit guard, history scrubbing, licensing & policy).

## Series / Anthology Tracking

Two distinct concepts, both worth tracking:

* **Anthology** — a single product containing multiple sub-adventures. The component `product_id` suffix (e.g. `SRC-00014-01`) already encodes parent membership, but an `anthology` field would make the human-readable name explicit (e.g. `"Tales from the Yawning Portal"`).
* **Series** — a named collection spanning multiple products over time (e.g. `"Planar Pub Crawl"` — 15+ adventures across many DM's Guild packs). An adventure can belong to both: `PS-DC-PUB-01` is a chapter of an anthology (one Pub Crawl pack of 4–5) and also entry 1 of the Planar Pub Crawl series.

Tasks:
* [ ] Add `anthology` field (string) — name of the parent product collection for component adventures.
* [ ] Add `series` field (**array of strings**, not a single string) — an adventure can belong to multiple series, and membership is often discovered incrementally through community knowledge rather than web scraping. Expect to add entries over time as people explain connections.
* [ ] Retrofit pass: sweep `_dc/` for adventures with a numbered-suffix code pattern (e.g. `PS-DC-PUB-01`) to identify candidates and backfill both fields.
* [ ] Frontend: group or badge by anthology/series; consider series filter.

## Data Quality & Validation

* [ ] Extend `aggregator.py` to perform stronger validation, not just parsing:

    * Flag empty or malformed `hours` (e.g., `""`, `"2,2"`, or mixed range/list formats).
    * Normalize `product_id` to string type.
    * Normalize `apl` to numeric or array of numbers.
    * Handle missing or null `season` (mark as placeholder or future tag).
    * Detect duplicated or conflicting entries.
* [ ] Improve resilience against inconsistent human-entered data (graceful fallbacks, warnings rather than crashes).
* [ ] Add validation reports/logs so problems are visible without breaking the build.

## Stats Page

* [ ] Ensure `stats.json` is published to `assets/data/` so `stats.html` loads correct values.
* [ ] Update `aggregator.py` to compute grouped counts:

    * by `campaign`
    * by `tier`
    * by `hours`
    * by `season`
* [ ] Confirm chart data aligns with validated catalog entries.

## Index Page Improvements

* [ ] Add a text search box for adventures (filter by title, code, campaign, season, tags).
* [ ] Replace client-side slicing with pre-generated JSON files (`by_campaign.json`, `by_tier.json`, `by_hours.json`).
* [ ] Update result count display to reflect filters + search.

## Build & Deployment

* [ ] Update aggregator to write all outputs (`catalog.json`, `stats.json`, grouped JSON) into `assets/data/`.
* [ ] Remove reliance on `_stats/` (or configure `_config.yml` to include it).
* [ ] Standardize Python version to `3.12` for GitHub Actions unless 3.13-specific features are required.

### RSS Sync Action (`.github/workflows/rss-sync.yml`) — RETIRED, no planned fix ([#7](https://github.com/hoshisabi/al_adventure_catalog/issues/7))

* Fixed a rebase-conflict crash (`workflow_dispatch` was checking out a stale
  pinned SHA, regenerating `catalog.json`/`stats.json` from an outdated
  `_dc/` tree, then conflicting on `git pull --rebase` with newer generated
  files already on `main`). See commit `ccf1ea15`.
* However, DMsGuild returns `403 Forbidden` to GitHub-hosted runners (same
  URL + User-Agent returns `200` from a home IP) — looks like an
  IP-reputation/WAF block on Azure datacenter ranges. `process_rss` swallows
  the error and reports "0 products", so the job exits "success" while
  silently doing nothing.
* **Decision (2026-06-12)**: treat the IP block as an intentional signal to
  respect (like `robots.txt`), not a bug to work around. No self-hosted
  runner, alternate fetch path, etc. planned. Workflow stays disabled
  (`gh workflow disable rss-sync.yml`); new adventures continue via the
  manual HTML bookmarklet + `process_downloads.py`. Revisit only if DM's
  Guild offers an official API or lifts the block.

---

## Data Handling & Repo Restructure (Plan 2)

> Goal: keep **code public** while storing **real HTML snapshots** in a **private fixtures repo**.

### Immediate Safety

* [ ] **Make current repo private** temporarily if any HTML snapshots are public.
* [ ] Add a protective `.gitignore` in the public repo:

  ```gitignore
  dmsguildinfo/
  **/dmsguildinfo-*.html
  _dc/
  private-fixtures/
  ```
* [ ] Add an optional pre-commit hook to prevent accidental adds:

  ```bash
  # .git/hooks/pre-commit
  if git diff --cached --name-only | grep -E '(^|/)(dmsguildinfo-.*\.html|dmsguildinfo/)' >/dev/null; then
    echo "❌ Refusing to commit DMG HTML into the public repo."; exit 1; fi
  ```

### Split Public Code vs Private Fixtures

* [ ] Create **private** repo `al_catalog-fixtures-private` and move real HTML snapshots there (`dmsguildinfo/`, optional `_dc/`).
* [ ] In the public repo, mount it as a **git submodule**:

  ```bash
  git submodule add git@github.com:<you>/al_catalog-fixtures-private.git private-fixtures
  git commit -m "Add private fixtures submodule"
  ```
* [ ] Document collaborator setup:

  ```bash
  git clone --recurse-submodules git@github.com:<you>/al_adventure_catalog.git
  # or
  git submodule update --init --recursive
  ```
* [ ] Update tests to **fall back** to synthetic fixtures if `private-fixtures/` is missing (CI-friendly).

### Purge Previously-Published HTML from History

* [ ] Remove tracked HTML files from the current tip:

  ```bash
  git rm -r --cached dmsguildinfo || true
  git commit -m "Remove DMG HTML snapshots from tree"
  ```
* [ ] Rewrite history to purge past commits containing HTML (choose one):

    * **git filter-repo** (recommended):

      ```bash
      pipx install git-filter-repo  # or brew install git-filter-repo
      git filter-repo --invert-paths --paths dmsguildinfo --force
      git push --force origin main
      ```
    * **BFG Repo-Cleaner** (alternative):

      ```bash
      java -jar bfg.jar --delete-folders dmsguildinfo --no-blob-protection
      git reflog expire --expire=now --all && git gc --prune=now --aggressive
      git push --force origin main
      ```
* [ ] Invalidate downstream clones: open an issue/notice advising collaborators to re-clone.
* [ ] (Optional) Temporarily disable GitHub Pages until rewrite is complete, then re-enable.

### Licensing & Policy

* [ ] Add a permissive license for code (e.g., **MIT**), or "public domain"-style (**Unlicense** or **CC0**) if preferred.
* [ ] Add a short **Data Handling Policy** in README explaining that raw third-party HTML is not published; real snapshots live in `private-fixtures`.

---

## Future Enhancements

* [ ] **Feature discoverability ("What's New")** — tracked as [#6](https://github.com/hoshisabi/al_adventure_catalog/issues/6). Users may not notice new UI additions (e.g. the new parchment/night-sky theme toggle button) since nothing calls attention to them.
    * Idea: a small "new" badge/dot on newly-added controls for first-time visitors, cleared via localStorage once the control is seen/used.
    * Idea: a dismissible "What's New" toast/banner that summarizes recent changes and links to a changelog.
    * Open question: is there an existing changelog to point to, or does this require starting one (`CHANGELOG.md` / "what's new" page, maintained manually or generated from commit/PR history)?
* [ ] **"Created with AI tools" filter** — DM's Guild exposes an "AI tools" filter on product listings.
    * **Investigation: DONE.** Each product page has a `<p data-codeid="creationMethod">` row in the details table. Confirmed three possible values across sample HTML:
        * `<i class="fas fa-robot"></i>Contains AI-Generated Content` → `ai_content = true`
        * `<i class="fas fa-user-friends"></i>Human-Created Without AI` → `ai_content = false`
        * `Creation Method Not Chosen By Publisher` (no icon) → `ai_content = null` (unknown)
        * Field absent entirely (pre-feature pages) → `ai_content = null` (unknown)
    * **Caveat**: pre-disclosure-requirement listings were bulk-backfilled by DM's Guild to "Human-Created Without AI" regardless of actual content (confirmed via the user's own Icewind Dale product, which used AI but is labeled "Human-Created Without AI"). So `ai_content = false` on old/unrefreshed pages isn't fully trustworthy — frame the live filter as "self-disclosed AI content", not "verified human-made".
    * **Decisions**:
        * `_dc/*.json` gets a new field `"ai_content": true|false|null`.
        * `catalog.json` gets a new optional field `"ac"`: `1` = human-created/no AI, `2` = contains AI, omitted = unknown. Document in `CATALOG_FORMAT.md`.
        * One-time back-propagation pass over the ~81 local HTML files in `maintaindb/dmsguildinfo/processed/` modified in the last 30 days — re-extract `creationMethod` and merge `ai_content` into the matching `_dc/*.json` (careful mode: only fill `ai_content`, don't touch other fields). Sample check already found 3 real "Contains AI-Generated Content" hits: `561552` (FR-DC-LCO-04), `568545` (FR-DC-LCO-05), `562730` (FR-DC-F&ADDM-LES4).
        * Going forward: extract `creationMethod` automatically for every newly-ingested HTML download. RSS ingestion has no HTML, so `ai_content` stays `null` for RSS-only entries until an HTML download happens.
    * **Implementation steps:**
        1. [x] `adventure.py`: add `_extract_creation_method_from_html()` following the pattern of `_extract_authors_from_html()` (find `<p data-codeid="creationMethod">`, get parent `<tr>`, read the second `<td>` text/icon class). Wire into `extract_raw_data_from_html` (`raw_data["creation_method_raw"]`) and `_normalize_and_convert_data` (`processed_data["ai_content"]`). Add unit tests covering all raw values + absent field.
        2. [x] `DungeonCraft`: add `ai_content` param/attribute; include in `to_json()` only if not `None`. Update `process_downloads.py` constructor call (`data.get("ai_content")`).
        3. [x] `aggregator.py` + `CATALOG_FORMAT.md`: add `ac` field to `create_catalog_entry` (1/2/omitted per above).
        4. [x] `index.html` + `filter.js`: add a 3-state "AI Content" filter (Any / Hide flagged / Flagged only), following the existing `ccOnly` pattern (URL param, reset, filter logic on `adv.ac`).
        5. [x] Back-propagation pass: re-run extraction against the ~81 recently-touched HTML files in `dmsguildinfo/processed/`, merge `ai_content` into matching `_dc/*.json` (careful mode), regenerate `catalog.json`.
        6. [x] Spot-check results (especially the 3 known "Contains AI-Generated Content" hits above) and confirm the filter works end-to-end in the browser.
    * Note: any re-downloading of old product pages beyond this is intentionally manual (existing "DMS Guild Scrape" bookmarklet, ctrl-click per page) — both because the backfilled data isn't trustworthy (see above) and out of courtesy to DM's Guild's Cloudflare-protected site (no automated bulk scraping).
* [ ] **"Format" field extraction (Roll20 VTT detection)** — tracked in [#10](https://github.com/hoshisabi/al_adventure_catalog/issues/10). DM's Guild product pages have a `<p data-codeid="format">` row in the details table (sibling to `creationMethod`), with values seen so far: `PDF`, `Watermarked PDF`, `Multiple Formats`, `Roll20 VTT`.
    * **Discovery context (2026-06-11 ingest)**: `466325` ("A Pirate's Life for Me") and `466083` are the same adventure (`PO-BK-3-01`) listed as two separate DMsGuild products — `466325` is the Roll20 VTT-only conversion, `466083` is the PDF. Manually fixed this round: `466325` → `is_adventure: false` + `"format": "Roll20 VTT"`; `466083` got the missing `hours`/`tiers`/`level_range`/`community_content`/`dungeoncraft`/`salvage_mission` copied over from `466325`.
    * **Follow-up**: implement `_extract_format_from_html()` (same pattern as `_extract_creation_method_from_html`), store as `"format"` on every `_dc/*.json`, and treat `format == "Roll20 VTT"` as `is_adventure: false` during normalization (a VTT-only module isn't a standalone PDF adventure for catalog purposes). Then do a backfill pass over `dmsguildinfo/processed/` to catch other Roll20-VTT-only listings currently mismarked `is_adventure: true`.
* [ ] **CGB ("Chaotic Good Brewing") series legality review** — Davestar Gaming's CGB series has inconsistent self-titling: episodes 1-3 (`460572`/`464041`/`464414`) start their title with `FR-DC-CGB-0X`, so they're auto-recognized (`is_adventure: true`); episodes CGB1-04/CGB1-12/CGB2-01/CGB2-02 (`465282`/`465385`/`468498`/`471962`) lack the `FR-DC-` prefix and are auto-excluded (`is_adventure: false`).
    * **Decision (2026-06-11)**: CGB1-04 ("Hareowing Times", `465282`) has a kidnapping/trafficking content warning and is not AL-legal. Going forward, any CGB entry without a literal `FR-DC-` prefix in its title is treated as homebrew/non-adventure — current auto-detection already matches this rule, no `_dc` edits needed.
* [ ] Convert `season` to a tag-based system — tracked in [#12](https://github.com/hoshisabi/al_adventure_catalog/issues/12).
* [ ] Add richer stats (e.g., adventures per year, adventures per publisher) and explore alternate visualizations (e.g., search facets, tag clouds) — tracked in [#11](https://github.com/hoshisabi/al_adventure_catalog/issues/11).
* [ ] Consider basic test coverage for `aggregator.py` functions.
* [ ] Consider adding optional CV-style auto-generated thumbnails (stretch goal).
* [ ] **Hardcover / D&D Beyond coverage review (2026-10-24)** — prompted by player feedback (ttrpger) and checked against DigitalMatt's [AL-Legal Hardcovers](https://www.adventurersleague.info/al-legal-hardcovers/) list.
    * **Decisions:**
        * Books marked "Not AL-Legal" on that list are out of scope. None were in the catalog at review time (Borderlands Quest: Goblin Trouble, `BQGT`, is one; Dagger Danger, `BQDD`, isn't on the list and is also left out).
        * DigitalMatt's list is an unofficial checklist (it applies the ALAG/ALPG rules itself). Use it to find gaps, not as an authority.
        * New codes use `DDHC-<DDB source abbreviation>` (e.g. `DDHC-AUD`). Exception: Hold Back the Dead is `DDHC-HBD`, to match Warhorn (2027-01-01). Source IDs come from `https://www.dndbeyond.com/api/config/json` (`sources[]`); rows are `SRC-<id padded to 5>`. Marketplace `category/SRC-…` URLs 404 for newer IDs, so those rows use `/sources/dnd/<abbr>`.
        * Project_Lamordia (`SRC-00270`) is AL-legal per official AL guidance on Discord (2026-10): it is an official D&D product, so the ALPG adventure/campaign rules apply (Ravenloft). It contains three standalone adventures, listed as `SRC-00270-01..03`.
        * Only anthology books (independent adventures, e.g. Candlekeep Mysteries, Dragon Delves, Project_Lamordia) are split into component rows. Campaign books (Curse of Strahd, Descent into Avernus, Tomb of Annihilation, Dragon Heist, Light of Xaryxis, and the rest of ttrpger's list) stay as one row each.
        * A one-shot or single-session adventure with no stated runtime gets `hours: "3"`. Campaign-length books (including Heroes of the Borderlands and Deadfall) leave `hours` null, since runtime varies too widely.
        * Heroes of the Borderlands (`SRC-00199`) stays one row (2026-10-25). Its three areas (Caves of Chaos, Keep, Wilderness) and the 11 caves (60–90 min each, levels 1+ to 3) are connected parts of one sandbox, not standalone adventures.
    * **Done:** DDAL00-11a–f split out of Pipyap's Guide (`288447-1..6`, data from the Season 0 rewards CSV). Added Deadfall, Heroes of the Borderlands, Hold Back the Dead, Fated Flight of the Recluse (level 3, 3 hours), Project_Lamordia (published 2026-10-13).
    * **Open:**
        * FFotR date (20251125) is approximate (DDB avatar upload date; released late Nov / early Dec 2025). HotB levels 1-3 confirmed from the book (2026-10-25).
        * Adventures in Faerûn: player count is 52 chapters, likely mostly short encounters. Needs the book to decide what (if anything) to list beyond `DDHC-AiF-1/2`.

---

## Aggregator.py – Parsing & Validation Roadmap

> Goal: make the generator tolerant to messy, human-entered data and emit normalized, validated outputs.

### 1) Canonical Schema (target fields)

* `code: string` (uppercased, trimmed)
* `title: string`
* `campaign: string` (normalized via synonyms map)
* `tier: integer` in {1,2,3,4}
* `hours: string` (original), plus derived:

    * `hours_min: number`, `hours_max: number`, `hours_avg: number`
    * `hours_list: number[]` (expanded from lists/ranges)
* `season: string | null` (also mirrored in `tags: string[]`)
* `apl: number | number[]` (normalized list), plus `apl_min`, `apl_max`
* `product_id: string` (stringified)
* `tags: string[]` (lowercase kebab-case)

### 2) Normalization Rules

* **code**: remove whitespace then uppercase; map known prefixes; trim suffix junk.
* **campaign**: title-case + synonyms map `{ "DDAL": "Adventurers League", "AL": "Adventurers League", "FR": "Forgotten Realms" }` (extendable in YAML).
* **tier**: accept `"1"`, `"T1"`, `"Tier 1"` → `1` (regex friendly).
* **hours**: accept patterns → derive numbers:

    * single: `"2"`, `"2.5"`
    * range: `"2-4"` → expand to `[2,3,4]`; set min/max/avg
    * list: `"1,2-4,6"` → expand to `[1,2,3,4,6]`
    * variants: strip `hrs|hours|~|approx|about`
    * unknown tokens: keep original, set derived fields `null`, register **warning**
* **apl**: parse `"13,18"`, `"7-9"`, `"APL 5"` → list of ints; compute `apl_min`, `apl_max`.
* **season**: accept `"S9"`, `"Season 9"`, `"9"`; store canonical `S9` and add tag `season-9`.
* **product\_id**: cast to string, strip non-printing; keep leading zeros if present.
* **tags**: lowercase kebab-case; split on `[,/;]` and whitespace; de-dup.

### 3) Validation (errors vs warnings)

* **Errors** (fail item): missing `title` or `code`; invalid `tier` (not 1–4) if `is_adventure=true`.
* **Warnings** (emit but keep item): unparseable `hours`/`apl`; unknown `campaign`; duplicate `code`.
* Emit `assets/data/validation_report.json` with counts and samples per rule.

### 4) Deduplication Strategy

* Primary key: `code` when present; fallback: `(normalized_title, campaign)`.
* On conflict, prefer: newer `updated_at` > richer fields > longer description.
* Log merge decisions in the validation report (top N examples).

### 5) Output Paths

* Normalized catalog → `assets/data/catalog.json`.
* Grouped slices → `assets/data/by_campaign.json`, `by_tier.json`, `by_hours.json`.
* Stats for charts → `assets/data/stats.json`.

### 6) Tests & Fixtures

* `/tests/fixtures/*.json` for messy examples (hours ranges, lists, typos, tiers, seasons, apl formats).
* Golden tests: run aggregator, compare to snapshots.
* (Optional) Property-based tests for hours/tier parsers.

### 7) Logging & CI

* Structured logs: `INFO` normalize, `WARN` recoverable, `ERROR` drops.
* GitHub Actions: run aggregator; publish `assets/data/*`; attach `validation_report.json` artifact.
* Fail build if **error** count > 0; allow **warnings** with a summary.

### 8) Performance & Stability

* Streaming I/O for large JSON; avoid full-buffer when possible.
* Deterministic ordering (sort keys/arrays) for minimal diffs.
* Add `--dry-run` and `--only-validate` flags for safe CI runs.

