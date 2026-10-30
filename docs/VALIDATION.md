# Redesign validation

Verified locally on **28 October 2026**, Windows with Node.js 24.22.1.

| Check                     | Result                                                                                                                                 |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `npm run validate`        | Passed after contrast fixes                                                                                                            |
| Prettier and ESLint       | Passed                                                                                                                                 |
| Astro / TypeScript        | 0 errors, 0 warnings, 0 hints                                                                                                          |
| Production build          | 31 static pages generated                                                                                                              |
| Content and search tests  | 8 passed, no skips                                                                                                                     |
| Playwright                | 44 passed, no skips; Chromium desktop and iPhone-sized emulation                                                                       |
| axe accessibility         | No violations in configured WCAG A/AA checks on 12 representative routes at both tested sizes                                          |
| Additional viewport sweep | 11 representative routes at 320, 768 and 1440 px; no document-level horizontal overflow                                                |
| Visual review             | Desktop and 320 px full-page homepage screenshots; redesigned homepage opened in Orca browser                                          |
| Local response            | Homepage returned HTTP 200 at `http://127.0.0.1:4321/` during review                                                                   |
| Barangay integrity        | 201 unique numbered barangays and official PSA codes; populations sum to 453,186 for 2024 POPCEN                                       |
| Document integrity        | 25 records reference registered official sources; linked service slugs resolve                                                         |
| Source evidence           | Three Orca workers researched peer designs, official city/PSA records and selected charter sections; evidence reports are linked below |

Browser coverage includes English/Filipino search aliases, combined filters, reset/focus, shareable URLs, hostile query strings rendered as text, invalid categories, keyboard navigation, resource disclosures, no-JavaScript service fallback, initialization errors, original document/correction links, exact barangay search and empty/reset behavior, and combined document search/collection filtering.

The first browser run identified insufficient contrast in a homepage metadata label and the service source panel. Both were fixed; the full suite then passed. An import-attribute issue in the expanded browser tests was also corrected before the successful run. Visual review caught a stray text character at the homepage footer; it was removed and the production output was rebuilt with content/link checks rerun.

## Evidence and limits

- [Design research](DESIGN-RESEARCH.md): five Better LGU peer portals and directory guidance.
- [Pasay documents](PASAY-DOCUMENTS.md): official charter download, exact section pages, source links and review limits; the researcher checked 34 unique URLs successfully.
- [Service expansion](SERVICE-EXPANSION.md): 21 service entries, selected requirements/steps and 25 document records.
- [City sources](PASAY-SOURCES.md): history, leadership, emergency contacts, PSA extraction and attribution.

Checks do not establish full WCAG conformance or correct behavior on every device. Manual screen-reader testing and physical-device testing remain pre-launch work. Published phone numbers were checked against original sources; no test calls were made. Complete barangay hall contacts and zone/district mappings remain unverified and are labelled accordingly. Only selected sections of the 1,193-page charter were reviewed, and no financial dataset or project-progress tracker is claimed.

The original design was committed and pushed at `5eee77d`. The user subsequently selected the tested Pasay-palette version for both `main` and `dev`; see [palette reference and validation](CITY-PALETTE.md). Temporary preview servers were stopped after selection. No upstream directory edit or public deployment was performed. The portal uses no database, authentication, paid service or remote submission endpoint.

# Dev redesign and document audit — 29 October 2026

Validated the revised `dev` working tree after integrating the Orca workers' preserved changes and completing the remaining fixes locally.

- Astro check: **0 errors, 0 warnings, 0 hints** across 24 files.
- Production build: **32 static pages** generated successfully.
- ESLint: passed.
- Content tests: **8 passed**, including source references, census totals and generated internal links/assets.
- Playwright: **51 passed, 1 intentionally skipped** in 52 desktop/mobile cases. The skipped case is the mobile-only menu test under the desktop project.
- Browser coverage includes 12 routes with axe WCAG A/AA checks and overflow detection, service search/filter/reset, hostile query handling, document query reload/history restoration, failed-search fallback, no-JavaScript access, keyboard navigation and named mobile hotline access.
- Visual review: homepage, document library and lost senior-ID guide captured at 1440 × 1000 and 390 × 844. Screenshots are local review artifacts under `.local/final-*.png`.
- Corrected failures found during integration: low contrast on the service source-panel note, dark photo-caption text, unnamed mobile hotline link, and an outdated test that did not account for valid document-entry anchors.

The first test run used an older build while content records were being edited and had inventory-count mismatches; the final run above used the rebuilt output. Checks were run using the local Node CLI entrypoints because earlier npm-wrapped jobs stalled. Full-repository formatting was also checked; pre-existing formatting in the palette document and ESLint config was normalized.

Source checks were targeted, as recorded in [PASAY-DOCUMENTS.md](PASAY-DOCUMENTS.md). No real applications, payments, test phone calls, screen-reader user study, comprehensive external-link crawl or exhaustive charter review was performed. The [dev audit](DEV-AUDIT.md) records the remaining content gaps.

---

## Typography and layout refinement — 30 October 2026

The previous design repeated rounded cards, slogan headings, badges and photo overlays. This pass replaces those with a quieter reading layout: locally hosted Source Serif 4 headings, Source Sans 3 body text, a plain wordmark, ruled service lists, direct labels and a compact document introduction. Homepage search comes before decorative content. Pasay records and their source disclosures are retained.

Validation on the final build:

- Production build: 32 static pages.
- Astro: 0 errors, warnings or hints across 24 files.
- ESLint and repository formatting: passed.
- Content tests: 8 passed.
- Playwright: 51 passed, 1 intentional skip (mobile menu under desktop).
- Additional font-loading and overflow checks: homepage, services and documents at 320, 390, 768 and 1440px; all 12 checks passed.
- Final screenshots: `.local/refined-home-1440.png`, `.local/refined-home-390.png` and matching services/documents captures.

The Orca typography, copy and review worker attempts were blocked by account usage limits or a missing Claude runtime. The coordinator completed and checked this refinement locally; these are not independent worker review results. No commit, push or deployment was performed during this refinement.
