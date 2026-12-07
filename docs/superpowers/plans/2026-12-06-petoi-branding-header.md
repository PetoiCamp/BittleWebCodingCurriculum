# Petoi Branding Header Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Every page of the Bittle X curriculum shows the Petoi logo and links back to petoi.com and learning.petoi.com.

**Architecture:** The site is a Notion HTML export (24 HTML pages) served by Cloudflare Pages. `functions/_middleware.js` already rewrites every `text/html` response with `HTMLRewriter` to add the GA tag. We extend that same rewriter to `prepend` a small header bar to `<body>`, so no exported HTML file is touched and future Notion re-exports keep the branding automatically.

**Tech Stack:** Cloudflare Pages Functions, HTMLRewriter, wrangler (local verification).

**Decisions:**
- Logo = the Petoi cat-head mark from `PetoiWebCoding/assets/logo.svg` (same mark Petoi's web coding app uses), plus the word "Petoi".
- Logo is embedded as a base64 `data:` URI in the middleware: no path problems for pages at different depths or behind the `/bittle-x/` rewrite, and the SVG's own `.cls-*` styles stay isolated inside the `<img>`.
- Header CSS goes in a `<style>` block appended to `<head>` (alongside GA), scoped to `#petoi-brand-header`. It sets `white-space: normal` (Notion sets `body { white-space: pre-wrap }`) and Notion's sans-serif font stack (Notion only sets the font on `.page-body`, so the header otherwise renders in Times — found in preview). The injected HTML has no whitespace between tags.
- Narrow screens (found in preview): `flex-wrap: wrap`, and `@media (max-width: 940px)` adds 1em side padding so links don't run off the edge.
- Links: logo + "Petoi" → https://www.petoi.com, "Learning Center" → https://learning.petoi.com, "Petoi.com" → https://www.petoi.com. External links open in the same tab (no tracking params).

---

### Task 1: Inject header via middleware

**Files:**
- Modify: `bittle-x-web-block-coding-curriculum/functions/_middleware.js`

- [ ] Add `PETOI_LOGO` (base64 `data:` URI of logo.svg), `HEADER_CSS` (`<style>` scoped to `#petoi-brand-header`, incl. font stack, `white-space:normal`, `flex-wrap:wrap`, and the 940px media query), and `HEADER` (`<header id="petoi-brand-header"><a class="petoi-brand" href="https://www.petoi.com"><img src="${PETOI_LOGO}" alt="Petoi" width="36" height="31">Petoi</a><nav><a href="https://learning.petoi.com">Learning Center</a><a href="https://www.petoi.com">Petoi.com</a></nav></header>`).
- [ ] Append `HEADER_CSS` in the existing `head` handler; add `.on("body", { element(el) { el.prepend(HEADER, { html: true }); } })`.

### Task 2: Verify through the real consumer (Cloudflare Pages runtime)

- [ ] Run `npx wrangler pages dev bittle-x-web-block-coding-curriculum --port 8788`.
- [ ] `curl -s localhost:8788/ | grep -c petoi-brand-header` → `1`; same for one sub-page (URL-encoded path) → `1`.
- [ ] Both pages still contain `G-B9KY23201Y` (GA not regressed).
- [ ] Screenshot index + one sub-page in a browser; logo renders, links point to the right URLs.

### Task 3: Commit

- [ ] `git add bittle-x-web-block-coding-curriculum/functions/_middleware.js && git commit -m "Add Petoi logo header linking to petoi.com and learning.petoi.com"`
