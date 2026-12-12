# Better Pasay

An independent, community-led public information portal for **Pasay City, Metro Manila, Philippines**.

**Work in Progress.** The source code is public. The portal has yet to launch. You can [run it locally](#local-setup) or [help review the content](CONTRIBUTING.md).

This is the [`ui-2` design](docs/UI-2-DESIGN.md), with locally hosted Nunito, Pasay photo collages, task shortcuts and rounded service cards. [`ui-1`](https://github.com/slvdrvncntjvr/betterpasay/tree/ui-1) preserves the earlier design at `f5b3520`. [`main`](https://github.com/slvdrvncntjvr/betterpasay) and `dev` retain the [selected city palette](docs/CITY-PALETTE.md).

| Field                            | Details                                                                                                                                                                    |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Repository                       | [slvdrvncntjvr/betterpasay](https://github.com/slvdrvncntjvr/betterpasay)                                                                                                  |
| Maintainer                       | [@slvdrvncntjvr](https://github.com/slvdrvncntjvr)                                                                                                                         |
| BetterLGU directory              | [Pasay registration #319](https://github.com/jmacj/better-lgu-directory/pull/319) · [Work in Progress update #583](https://github.com/jmacj/better-lgu-directory/pull/583) |
| Public website / project socials | Not yet available                                                                                                                                                          |
| Initial source review            | 28 October 2026                                                                                                                                                            |

Better Pasay is not an official Pasay City government website. It does not claim government endorsement or formal BetterGov.ph affiliation, process applications, or collect payments.

## What works

- A searchable service directory and task shortcuts with locally hosted typography and licensed Pasay photographs.
- Twenty-two sourced service entries, including civil registry records, PWD and solo-parent IDs, health certificates and medical assistance.
- Detailed guides with selected charter-backed requirements and steps; fees, timings and source editions are included where verified.
- A searchable library of 27 official guides, forms, charter sections and public-record collections.
- City history, geography, landmarks and statistics with explicit census years.
- A searchable directory of all 201 barangays with official PSA codes and 2024 census populations.
- Government leadership, council and office information, plus source-linked emergency and city contacts.
- Search in titles, offices, summaries and English/Filipino aliases; category filters and shareable URLs.
- Static service details with original sources, review scope, dates and correction links.
- Nine transparency resources covering budgets, disclosure, procurement, legislation and service standards.
- An About page identifying the maintainer, content standards and contribution process.
- Keyboard support, a skip link, accessible disclosures, empty/error states, a 404 page and a directory usable without JavaScript.

Content retains its source and review limits. See [the research and gaps](docs/RESEARCH.md), [Pasay city sources](docs/PASAY-SOURCES.md), [document research](docs/PASAY-DOCUMENTS.md), and [service expansion](docs/SERVICE-EXPANSION.md). Five peer portals informed the [design research](docs/DESIGN-RESEARCH.md).

## Local setup

Use Node.js **24.22 or newer** and npm. Dependencies are pinned in `package-lock.json`. In Windows PowerShell, use `npm.cmd` / `npx.cmd` if execution policy blocks the `.ps1` wrappers; do not change execution policy for this project.

```sh
git clone https://github.com/slvdrvncntjvr/betterpasay.git
cd betterpasay
git switch ui-2
npm ci
npm run dev
```

Open **http://127.0.0.1:4321/**. Stop with Ctrl+C. No environment variables, API keys, database or paid services are required.

For a production build and local preview:

```sh
npm run build
npm run preview
```

Stop a dev server on port 4321 first, or pass `-- --port 4323`. Browser tests use port 4322.

See [the dev audit and peer comparison](docs/DEV-AUDIT.md) for the 29 October review, implemented improvements and remaining coverage gaps.

## Validation

```sh
npx playwright install chromium
npm run validate
```

`validate` checks formatting, runs ESLint and Astro/TypeScript checks, builds the static site, and runs content/search and desktop/mobile Playwright tests with axe accessibility checks. Browser tests use the production build. Linux may need `npx playwright install --with-deps chromium`.

Individual commands: `npm run lint`, `npm run check`, `npm test`, `npm run build`, `npm run test:e2e`. Build before running browser tests. Content tests also check generated internal links when `dist/` exists.

See the [first-version validation record](docs/VALIDATION.md) for results and manual testing limits.

```sh
npm run check:links
```

This optional network-dependent maintenance command writes `.local/link-report.json` and fails if a source is unavailable. HTTP success does not verify content or update review dates. Some official servers block automated access. Third-party sites are excluded from deterministic CI.

## Stack and content

Astro generates static HTML, TypeScript supports content helpers and search, and plain CSS defines the interface. Search runs over already-rendered entries. All three community templates were reviewed: see [the stack decision](docs/STACK.md).

- `src/data/`: source registry, services and transparency entries.
- `src/lib/`, `src/components/`, `src/layouts/`: helpers and shared UI.
- `src/pages/`, `src/styles/`, `public/`: pages, responsive CSS and original favicon.
- `tests/`, `scripts/`: validation and source availability checker.
- `docs/`: research, maintenance, stack and deployment notes.

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [content maintenance](docs/CONTENT.md). [Report a correction](https://github.com/slvdrvncntjvr/betterpasay/issues/new?template=content-correction.yml) with a public source and check date. Do not submit private records.

## Deployment

The `dist/` output is suitable for static hosting. Follow the [deployment instructions](docs/DEPLOYMENT.md) when public deployment is separately authorized. CI runs validation only. After launch, verify the public URL and [update the existing BetterLGU entry](https://lgu.bettergov.ph/contributing#updating-an-existing-entry) to Active.

## License

Original code, artwork and community summaries are under the [MIT License](LICENSE). Pasay photography is credited under CC BY-SA 4.0, PSA data under CC BY 4.0, and locally hosted Nunito, Source Sans 3 and Source Serif 4 under the SIL Open Font License. Original documents remain on their publishers’ hosts. See [reuse notes](docs/RESEARCH.md#reuse-and-attribution), [Pasay source attribution](docs/PASAY-SOURCES.md), and the website’s About page for credits.
