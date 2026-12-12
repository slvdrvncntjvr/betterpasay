# ui-2: a friendlier Better Pasay

This design experiment began on 30 October 2026. [`ui-1`](https://github.com/slvdrvncntjvr/betterpasay/tree/ui-1) preserves the starting portal at `f5b3520`. [`ui-2`](https://github.com/slvdrvncntjvr/betterpasay/tree/ui-2) branches directly from that checkpoint.

## Direction

“A little help. A better Pasay.” A welcoming neighborhood guide, with cream backgrounds, berry pink, sunny yellow, mint, lilac and peach. Rounded Nunito typography, an original sun wordmark, historic Pasay photo collages, and conversational task names establish a distinct identity while retaining the original sourced service data.

The homepage starts with a labelled service search, common queries and three practical resource shortcuts. Six topic cards lead to real service filters, barangays and contacts. An everyday errand list links directly to existing guides. Public records, official documents and government offices retain a prominent section. Census figures retain their year and source, and emergency telephone links retain their recorded verification date.

The shared navigation, service directory, detail pages, About page and footer use the new font and visual language. The existing data, search/filter behavior, mobile menu, keyboard access, correction links, source disclosures and JavaScript-free fallbacks remain available.

## BetterLGU research

Public pages and GitHub repositories reviewed on 30 October 2026. These are design observations, not measured usability results or claims of formal affiliation. No peer portal source code, logos, locality data, phone numbers or financial figures were copied.

| Primary source                                                                                                                                             | Useful pattern applied here                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [BetterLGU directory on GitHub](https://github.com/jmacj/better-lgu-directory) and [starting guide](https://lgu.bettergov.ph/GUIDE)                        | Independent community identity; accessible public information; budgets, officials, documents and contacts; a clear route to contribute.                                                                      |
| [Better Solano](https://bettersolano.org/) and [repository](https://github.com/BetterSolano/bettersolano)                                                  | Service search, familiar task shortcuts, distinct family assistance routes, and city context after practical resident tasks.                                                                                 |
| [Better Los Baños repository](https://github.com/BetterLosBanos/betterlb) and its [README](https://github.com/BetterLosBanos/betterlb/blob/main/README.md) | Public services, transparency, legislative records and office information belong together. Filipino labels can help residents recognize categories. Full-page translation is outside this design experiment. |
| [Better Las Piñas](https://betterlaspinas.org/) and [repository](https://github.com/betterlaspinas/betterlaspinas)                                         | Make search, certificates, permits and contact information easy to reach; expose community participation in the footer.                                                                                      |
| [BetterGov project directory](https://about.bettergov.ph/projects/)                                                                                        | Present the wider civic ecosystem through useful links and clear public purpose.                                                                                                                             |

The Los Baños homepage did not expose readable content through the text browser during this review; current observations above rely on its repository documentation. The prior [five-portal visual research](DESIGN-RESEARCH.md) remains a separate dated record.

## Assets and implementation

- Nunito Latin variable WOFF2 is locally served from `public/fonts/nunito-latin.woff2`, downloaded through the Google Fonts CSS API. Its [upstream source](https://github.com/google/fonts/tree/main/ofl/nunito) and `public/fonts/NUNITO-OFL.txt` record provenance and licensing. No runtime font requests go to Google.
- Existing Pasay and Manila Bay photos retain their historical dates, credits and CC BY-SA 4.0 licenses on `/about/#credits`.
- `src/styles/typography.css` owns the Nunito font, size scale, weights, line heights and heading spacing for the entire portal. Body text uses 16 px, supporting text 14 px and captions at least 12 px; search inputs stay at 16 px on phones. Heading sizes respond to the viewport through shared values.
- `src/styles/ui-2.css` supplies the experiment’s theme after the shared stylesheet; `src/pages/index.astro` supplies the new homepage. Page-specific styles use the same typography values, including the document library, city profile, government directory, barangays, contacts and service guides. Existing routes, content records and directory scripts are retained.
- Responsive layouts cover narrow phones, tablets and desktops. Hover movement respects reduced-motion preferences.

## Verification

Typography pass, 14 November 2026: the rendered font audit passed on 11 routes at 320, 390 and 1440 px (33 combinations), with one Nunito family, consistent main heading weights, no text below 12 px and no horizontal overflow. The 24 existing desktop/mobile accessibility and layout checks passed, along with formatting, the 32-page production build and all 8 content/internal-link tests. Astro reported zero errors, warnings or hints.

- Formatting check: passed across the repository.
- Astro check: 24 files, zero errors, warnings or hints.
- Production build: 32 static pages generated successfully.
- Content/search/internal-link tests: all 8 passed.
- Existing Playwright suite: 51 passed; one intentional desktop skip for the mobile-only menu test. This includes axe WCAG A/AA checks for the homepage, directories, details and error page, plus search, filters, keyboard navigation, source links and JavaScript-free behavior.
- After the final disclosure/caption adjustments, desktop/mobile search and the mobile menu were checked again: 3 passed, one intentional desktop skip.
- Final homepage axe checks at 390 and 1440 px: zero WCAG A/AA violations.
- An additional browser inspection covered 11 routes at 320, 390, 768, 1024 and 1440 px: no horizontal overflow, failed images or unexpected response codes. Lazy images were explicitly loaded before inspection. Desktop/mobile homepage, service and document screenshots were saved under the ignored `.local/` directory.

On 12 December 2026, `npm run validate` passed again on the typography changes. It built 32 pages and passed 8 content and internal-link tests and 51 browser tests. The mobile menu test skips desktop by design. All 36 source entries responded to the link checker. These availability checks leave the content review dates unchanged. Resident usability testing remains open.
