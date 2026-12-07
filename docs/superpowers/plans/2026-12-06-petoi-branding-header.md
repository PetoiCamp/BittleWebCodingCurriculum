# Petoi Branding Header Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Every page of the Bittle X curriculum shows the Petoi logo and links back to petoi.com and learning.petoi.com.

**Architecture:** The site is a Notion HTML export (24 HTML pages) served by Cloudflare Pages. `functions/_middleware.js` already rewrites every `text/html` response with `HTMLRewriter` to add the GA tag. We extend that same rewriter to `prepend` a small header bar to `<body>`, so no exported HTML file is touched and future Notion re-exports keep the branding automatically.

**Tech Stack:** Cloudflare Pages Functions, HTMLRewriter, wrangler (local verification).

**Decisions:**
- Logo = the Petoi cat-head mark from `PetoiWebCoding/assets/logo.svg` (same mark Petoi's web coding app uses), plus the word "Petoi".
- Logo is embedded as a base64 `data:` URI in the middleware: no path problems for pages at different depths or behind the `/bittle-x/` rewrite, and the SVG's own `.cls-*` styles stay isolated inside the `<img>`.
- Header styles are inline and set `white-space: normal`, because the Notion export sets `body { white-space: pre-wrap }`. The injected HTML has no whitespace between tags.
- Links: logo + "Petoi" → https://www.petoi.com, "Learning Center" → https://learning.petoi.com, "Petoi.com" → https://www.petoi.com. External links open in the same tab (no tracking params).

---

### Task 1: Inject header via middleware

**Files:**
- Modify: `bittle-x-web-block-coding-curriculum/functions/_middleware.js`

- [ ] Add `const PETOI_LOGO = "data:image/svg+xml;base64,<base64 of logo.svg>"` and a `HEADER` HTML string:
  `<header id="petoi-brand-header" style="display:flex;align-items:center;justify-content:space-between;gap:1em;padding:0 0 .75em;margin-bottom:1.5em;border-bottom:1px solid rgba(55,53,47,.09);white-space:normal;font-size:.95rem"><a href="https://www.petoi.com" style="display:flex;align-items:center;gap:.5em;text-decoration:none;font-weight:700;font-size:1.25rem"><img src="${PETOI_LOGO}" alt="Petoi" width="36" height="31">Petoi</a><nav style="display:flex;gap:1.25em"><a href="https://learning.petoi.com">Learning Center</a><a href="https://www.petoi.com">Petoi.com</a></nav></header>`
- [ ] Add `.on("body", { element(el) { el.prepend(HEADER, { html: true }); } })` to the existing rewriter chain.

### Task 2: Verify through the real consumer (Cloudflare Pages runtime)

- [ ] Run `npx wrangler pages dev bittle-x-web-block-coding-curriculum --port 8788`.
- [ ] `curl -s localhost:8788/ | grep -c petoi-brand-header` → `1`; same for one sub-page (URL-encoded path) → `1`.
- [ ] Both pages still contain `G-B9KY23201Y` (GA not regressed).
- [ ] Screenshot index + one sub-page in a browser; logo renders, links point to the right URLs.

### Task 3: Commit

- [ ] `git add bittle-x-web-block-coding-curriculum/functions/_middleware.js && git commit -m "Add Petoi logo header linking to petoi.com and learning.petoi.com"`
