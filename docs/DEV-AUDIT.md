# Better Pasay dev audit — 29 October 2026

## Assessment

The starting version had a credible information foundation, but its presentation lagged behind the strongest sampled BetterLGU portals. It already contained 21 services, 25 document entries, all 201 barangays, leadership, history, contacts and transparency sources. The main weakness was how quickly a resident could reach useful information: a large introductory hero delayed search, important supporting text was very small, and document discovery lacked shareable state and clear links back to service instructions.

The revised version is substantially closer in everyday service discovery, mobile navigation and document provenance. It is not yet equivalent to the broader civic coverage visible on BetterMakati. Pasay still needs deeper independently reviewed budget analysis, project tracking, individual ordinance summaries and broader service coverage. A polished interface does not establish content completeness.

## Evidence and scope

- Reviewed the existing README, research, design, source, document and content-maintenance notes against the Astro implementation and JSON inventories on `dev`.
- Used Orca orchestration for separate design, content and peer-review workers. They produced changes and early findings but reached their provider usage limit before completion. The coordinator completed integration, corrections, this report and validation; worker completion is not claimed.
- Opened the local site and peer pages in Orca's embedded browser. Read rendered page text from Las Piñas, Los Baños and Makati. The initial audit worker measured the local search position at 978 × 752 and 390 × 844. The coordinator visually inspected revised desktop/mobile screenshots at 1440 × 1000 and 390 × 844 using Playwright when an Orca screenshot returned a blank image.
- Rechecked the directory's [starting guide](https://github.com/jmacj/better-lgu-directory/blob/main/GUIDE.md). Its purpose includes accessible local budgets, projects, officials, ordinances and contact information; directory membership alone is not a quality certification.
- This was a sampled peer comparison, not a crawl or accessibility certification of every directory entry. Peer descriptions below concern observed homepage content and navigation; their underlying data accuracy was not audited.

## Peer comparison

| Reference                                       | Observed strengths                                                                                                                                                                                             | Pasay response and remaining gap                                                                                                                                                                                                                        |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Better Las Piñas](https://betterlaspinas.org/) | Prominent service search, popular certificate/permit shortcuts, city facts, leadership, contacts, map and weather.                                                                                             | Search now sits in Pasay's opening layout with quick routes to services, barangays and documents. Existing Pasay facts and contacts remain source-linked. No third-party weather widget was added merely to match a feature count.                      |
| [Better Los Baños](https://betterlb.org/)       | Service search alongside quick access to financial reports, infrastructure, legislation and statistics; broad service categories and a city-history section.                                                   | Pasay exposes services and public records as separate destinations, retains city history and improves document categories. Its service taxonomy remains smaller and has no reviewed project-tracking dataset.                                           |
| [Better Makati](https://bettermakati.org/)      | Clear task entry point; separate accountability, projects/budget and public-record routes; participation, exploration, transport and reports/insights. Coverage limitations and correction routes are visible. | Pasay now offers a clearer task entry point and stronger links between guides and original records. It remains behind in civic analysis, participation tools, mobility and project-level evidence. Those need Pasay research, not copied Makati claims. |

## Findings and implemented changes

### 1. Search and navigation

The audit worker measured search beginning near y758 at 978 × 752 and y780 at 390 × 844 in the initial layout. It was effectively below the first screen. The new split hero places the task heading and service search before the photo on phones; the reviewed 390 × 844 screenshot shows the search box beginning around y475. Desktop pairs the search with licensed Pasay photography instead of putting both beneath a large decorative introduction.

Added a compact mobile menu with expanded-state semantics, Escape-to-close and focus return. Without JavaScript, the links stay available. The former icon-only mobile hotline had no accessible name; it now has an explicit label. The opening section retains the independent-community notice.

### 2. Readability and visual hierarchy

Preserved Pasay's rose/berry/green identity while introducing a light opening background, a framed city photograph, stronger section headings, more readable service cards and a direct three-destination task strip. Raised small text in document, city, government, contact and barangay pages. Search inputs use a readable 16px size. Corrected dark text on the photo caption and a low-contrast explanatory note in the official-source panel, found during visual/accessibility checks.

The result is a cohesive civic guide. Further aesthetic judgment should come from resident feedback, especially older readers and people using small phones; passing automated accessibility checks is not a substitute for that feedback.

### 3. Document library

The inventory now has 27 entries. Added the lost senior-ID guide and the September appropriations/allotments/obligations/balances statement already identified in the research notes. Corrected the combined civil-record entry's birth-only description.

Entries identify document kind, responsible office where known, original title, source and review limitations. Added searchable service keywords/Filipino terms, entry anchors, query/collection URLs, reload restoration and history-state restoration. A failed search initialization exposes the complete library. Service pages link to the relevant library entries.

Five blank procurement templates remain distinguishable from resident service instructions. A charter section still opens the full approximately 28.5 MB PDF, with its size and page-link limitation disclosed. An upload-folder date is not silently promoted to a publication date.

### 4. Pasay content

The inventory now has 22 services. Added a separate lost senior-ID/booklet replacement guide and expanded new senior-ID, property-tax and cremation checklists and steps. Added Administrator, Legal and Planning office entries from the official directory and a route to the city's map resources. The existing 201-barangay dataset and its census total remain intact.

See [document evidence](PASAY-DOCUMENTS.md) and [city source evidence](PASAY-SOURCES.md) for links, dates and review scope. The coordinator independently re-opened the [four-page OSCA guide](https://pasay.gov.ph/wp-content/uploads/2026/02/pasay-city-external-service-application-senior-citizens-card.pdf) and checked the new/replacement branches. Existing charter review dates were not advanced without a fresh review.

## Coverage still requiring work

1. **Charter breadth:** only selected sections of the 1,193-page charter have been reviewed. Prioritize remaining resident tasks, preserve applicant-specific branches and verify fees/timings individually.
2. **Financial interpretation:** the added statement is a source link with metadata, not an audited financial analysis. Numerical tables require transcription, reconciliation and a second review before charts or conclusions.
3. **Projects and legislation:** links to official gateways do not equal a maintained project register or a searchable collection of individual ordinances.
4. **Resident forms:** the inspected forms index exposes procurement templates. Do not label service-guide PDFs as downloadable blank resident applications.
5. **Barangay usability:** all barangays have sourced identifiers/populations, but that does not establish current barangay contacts, officials or street boundaries.
6. **Maintenance and launch:** current contacts and eligibility details need recurring review. The public directory listing and deployment were not changed by this work; Work in Progress remains appropriate until launch.

## Acceptance criteria

- A resident can search from the opening phone screen, reach a guide, identify the office and open the original source.
- Document filters and shared URLs preserve intent; invalid categories fall back safely; the complete inventory remains usable without JavaScript.
- Main navigation is keyboard-operable and hotline links have accessible names.
- Desktop/mobile pages fit the viewport, internal links resolve, content references remain valid and automated WCAG checks pass for sampled routes.
- Sources, partial-review limits and the independent project identity remain visible.

The final command results and browser coverage are recorded in [VALIDATION.md](VALIDATION.md). No claim of exhaustive document review or full parity with every BetterLGU portal is made.

## Orchestration accounting

| Task                                | Worker outcome                                                                                            | Completed result                                                                                         |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Design (`task_5fd75c1e3aab`)        | Stopped after explicit provider usage-limit errors; edits preserved.                                      | Coordinator reviewed desktop/mobile screenshots, fixed caption/hotline issues and passed browser checks. |
| Pasay content (`task_f3750eb90a49`) | Stopped after explicit provider usage-limit errors; edits and source notes preserved.                     | Coordinator reviewed additions, completed search recovery/history and passed content/build checks.       |
| Peer audit (`task_7fe3a05d83a8`)    | Stopped after explicit provider usage-limit errors; early findings available, final report not delivered. | Coordinator read the rendered peer homepages and completed this report.                                  |

All three replacement worker terminals were stopped and released. Three older failed attempts from the previous runtime still report `release_unknown`: their terminal handles no longer resolve. Inspection and a fresh release retry returned the same result. No broad terminal cleanup was attempted; this Orca bookkeeping limitation does not affect the repository changes or validation.
