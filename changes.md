# Changes

This document summarizes the changes made to the extension so far, what changed, and why those changes work.

## 1. Added sitemap-direct scan mode

### What changed

The popup scan flow in `hreflang-pro/popup.js` was split into two paths:

- `runPageScan(tab)` for normal HTML page auditing
- `runSitemapScan(tab, sitemapProbe)` for XML sitemap auditing

The top-level `runScan()` function now:

- checks the active tab URL
- detects whether it looks like a sitemap URL
- tries sitemap parsing first for XML sitemap tabs
- otherwise falls back to the original page-based scan path

### Why this works

The old extension assumed the active tab was a page that should be inspected via DOM extraction and optional page fetching. That model does not fit XML sitemaps. Splitting the flow means sitemap tabs can be treated as structured XML datasets instead of HTML documents.

## 2. Direct sitemap fetching from the active sitemap URL

### What changed

In `hreflang-pro/background.js`, the `FETCH_SITEMAP` message now supports a `direct` flag:

- `direct: true` means fetch the exact sitemap URL currently open
- `direct: false` keeps the old behavior of deriving `origin + /sitemap.xml`

### Why this works

When a user opens a sitemap directly, the extension should validate that actual sitemap file, not always force `https://example.com/sitemap.xml`. The direct mode makes sitemap tabs auditable as-is.

## 3. Recursive sitemap index support

### What changed

The original background sitemap fetcher only parsed a single XML file. It was expanded with:

- `parseSitemapXml(xml)`
- `fetchSitemapRecursive(sitemapUrl, visited, stats)`

This now supports:

- sitemap indexes
- child sitemap discovery
- merged results from nested sitemap files
- a cap on the number of sitemap files scanned

### Why this works

Many sites use a sitemap index rather than one flat sitemap. Without recursive traversal, the extension would miss most URLs and hreflang annotations. The recursive fetcher follows linked sitemap files and merges their `<url>` entries into one dataset.

## 4. Sitemap cluster building without page GET requests

### What changed

In `hreflang-pro/popup.js`, sitemap mode uses:

- `buildSitemapCluster(entries)`

This transforms sitemap XML entries into the same internal `clusterData` shape already used by the UI.

Each sitemap URL entry becomes a cluster node with:

- its own URL
- its hreflang targets
- synthetic metadata showing it came from a sitemap rather than a fetched page

If a sitemap references a URL that does not exist as its own `<url><loc>` entry, a synthetic placeholder node is created for that missing target.

### Why this works

The extension already had rendering, scoring, export, and issue UI built around `clusterData`. By translating sitemap XML into that same structure, the extension can reuse the existing visualization system instead of needing an entirely separate UI layer.

This also satisfies the requirement to avoid GET requests to every page when working from a sitemap.

## 5. Sitemap-specific validation engine

### What changed

A sitemap-only validation path was added in `hreflang-pro/popup.js`:

- `validateSitemapCluster(clusterData, auditedSitemapUrl, sitemapData)`

This checks:

- invalid hreflang codes
- likely hreflang typos
- duplicate hreflang values
- missing self-referencing alternates
- missing reciprocal return tags
- inconsistent alternate counts
- missing hreflang entries
- missing `x-default`
- URLs referenced by hreflang that do not exist as their own sitemap entry
- partial sitemap-index scans when limits are hit

### Why this works

These checks are based on the structure of hreflang relationships, not on page HTML. That means they can be validated entirely from sitemap data alone. This is the correct audit model when the goal is to compare the sitemap URLs against each other without crawling each page.

## 6. Reused existing visual issue/detail UI for sitemap errors

### What changed

The render pipeline was updated so `renderResults(...)` and `renderPageDetails(...)` understand scan mode:

- page mode still behaves as before
- sitemap mode relabels the audit banner to `Audited Sitemap:`
- sitemap detail rows show reference counts
- missing `<url><loc>` entries render as error-state rows
- sitemap entries still appear in the matrix and details views
- HTML-specific “copy fix code” generation is disabled in sitemap mode

### Why this works

The user wanted the extension to keep the existing visual style for non-reciprocal or mismatched hreflang relationships. Reusing the current issue cards, matrix, and detail rows preserves the extension’s behavior and presentation while adapting the underlying data source.

## 7. Removed silent fallback when sitemap parsing fails

### What changed

Initially, if sitemap parsing failed, the popup would silently fall back to page mode. That was changed so that sitemap-looking URLs now show a real error message if parsing fails.

### Why this works

Without this change, an XML sitemap could appear to “do nothing” because the popup was pretending it was a normal page. Explicit failure reporting makes the behavior understandable and debuggable.

## 8. Improved responsiveness for large sitemap audits

### What changed

Large sitemap mode could stall because the popup tried to render too much data at once. Two changes were made in `hreflang-pro/popup.js`:

- `pauseForPaint()` yields to the UI before heavy validation
- `selectDisplayClusterData(clusterData, issues, scanMode)` keeps the full dataset for scoring/issues but only renders a focused subset when the sitemap is large

A note was also added in `hreflang-pro/popup.css` to explain when the rendered detail list is truncated for responsiveness.

### Why this works

The expensive part was not only parsing, but also rendering a very large matrix and detail list in a popup-sized UI. Keeping the full audit data while trimming the rendered subset reduces UI lockups without discarding issue detection.

## 9. Multi-sitemap support for page-based scans

### What changed

For normal HTML page scans, the popup logic was expanded to discover more than one sitemap source:

- collect the page URL origin
- collect origins from the merged hreflang target URLs
- request `/sitemap.xml` for each discovered origin
- merge the resulting sitemap datasets

Supporting helpers added in `hreflang-pro/popup.js`:

- `getOrigin(url)`
- `combineSitemapResults(results)`
- `fetchSitemapsForUrls(urls, loadingLabel)`

### Why this works

Some hreflang clusters span subdomains or related domains. Looking at only one origin’s sitemap can miss valid alternate relationships. By probing each unique origin involved in the cluster, the scan can detect sitemap relationships across multi-site setups.

## 10. Multi-site expansion for sitemap-direct scans

### What changed

Sitemap-direct mode was extended so that it does not stay limited to the single opened sitemap file. In `hreflang-pro/popup.js`, the following were added:

- `collectOriginsFromSitemapEntries(entries)`
- `expandSitemapResultAcrossOrigins(seedSitemapResult, loadingLabel)`

This means sitemap mode now:

- parses the opened sitemap
- extracts origins from both `<loc>` entries and hreflang target URLs
- probes `/sitemap.xml` on discovered origins and subdomains
- merges those sitemap datasets into one combined audit

The expansion is capped so it does not recurse across too many hosts in the popup.

### Why this works

This is what makes sitemap-direct mode work for multi-site and cross-subdomain hreflang setups. If the sitemap references pages on `in.example.com`, `www.example.com`, and another related host, the audit can now discover those hosts and include their sitemap datasets in the same validation pass.

## 11. Broken-URLs-first sitemap detail output

### What changed

The sitemap detail view in `hreflang-pro/popup.js` was made more actionable:

- `getSitemapDiagnostics(normUrl, data, clusterData)` computes URL-level sitemap problems
- individual hreflang rows now show whether they are OK or broken
- broken rows now explain why, for example:
  - missing return tag
  - missing sitemap `<url><loc>` entry
  - duplicate hreflang value
  - invalid or likely typo hreflang code
- missing self-references are shown as their own explicit row
- summary chips are shown above each expanded URL block so the user can see the main failure reasons quickly

Related styling was added in `hreflang-pro/popup.css`.

### Why this works

The earlier output told the user that a URL was involved in a warning, but not exactly which alternate targets were wrong. The new diagnostics make the expanded rows actionable by tying failures to specific hreflang references.

## 12. Multi-sitemap audit banner

### What changed

The audit banner in `hreflang-pro/popup.js` and `hreflang-pro/popup.css` was updated so sitemap mode can show:

- a single audited sitemap URL when one sitemap was used
- a list of audited sitemap URLs when the audit merged more than one sitemap

### Why this works

Once sitemap mode began expanding across related origins and subdomains, a single banner URL became misleading. Showing the audited sitemap list makes it clear which XML files were actually used to build the combined audit.

## 13. Manual pasted sitemap list input

### What changed

A manual sitemap input panel was added in `hreflang-pro/popup.html`, `hreflang-pro/popup.css`, and `hreflang-pro/popup.js`.

This adds:

- a header button to open the panel
- a textarea where users can paste sitemap URLs
- support for one URL per line or comma-separated URLs
- direct fetching of the pasted sitemap files
- merging of those pasted files into one seed sitemap dataset
- reuse of the existing sitemap expansion logic so linked origins and subdomains can still be discovered after the pasted files are loaded
- local storage of the last pasted sitemap list for convenience

### Why this works

Not every site exposes the right sitemap through a page URL or a simple `origin/sitemap.xml` assumption. Allowing users to paste exact sitemap URLs gives them a deterministic way to audit a multi-site or custom sitemap setup directly.

## 14. Preserved existing page-based functionality

### What changed

The original HTML page scan behavior was not removed. It still:

- extracts hreflang tags from the active page DOM
- checks HTTP Link headers
- fetches pages in the discovered cluster
- validates canonicals, redirects, noindex, `<html lang>`, and related page-level issues

The code was reorganized, not replaced.

### Why this works

The user requirement was to add sitemap capability without breaking existing functionality. Keeping page mode intact while isolating sitemap mode into its own branch preserves backward compatibility.

## 15. Verification performed

### What changed

After the code edits, syntax validation was run with:

```bash
node --check hreflang-pro/popup.js
node --check hreflang-pro/background.js
```

### Why this works

This confirms the JavaScript parses cleanly after the refactor and feature additions. It does not replace browser testing, but it does catch broken syntax and invalid JS structure.

## Current behavior summary

The extension now supports two audit modes:

- Page mode:
  scans a live page, fetches cluster pages, and runs page-level hreflang validation

- Sitemap mode:
  parses XML sitemap data directly, can expand across related origins/subdomains, avoids per-page GET requests, and validates hreflang relationships structurally from sitemap data

## Remaining practical caveats

- Very large sitemap networks are still constrained by popup performance, so rendered output is truncated to a focused subset even though issue detection still runs across the full parsed dataset.
- Multi-origin discovery currently probes `/sitemap.xml` per origin; it does not yet infer custom sitemap paths beyond that convention unless those files are already linked through sitemap indexes.
- Real browser testing is still required to validate behavior on specific live sitemap structures.
