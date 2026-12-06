# Hill Country Coffee — QA Report

## 1. Release Candidate Summary
- Review date: December 6, 2026
- [Current WordPress preview](https://thoughtful-shark-bread.wpcomstaging.com/?share=3eccbaa37f6013ead60e36af2da4d9b26ba9429a41c5f9377d8cfa8441a03aaf)
- Candidate deployment: [GitHub Pages](https://rentiewill.github.io/WebworksStudiosCourseProjects/hill-country-coffee/) (publication and browser verification pending).
- Scope: four approved MVP pages; no new features.
- Evidence: remote text/link inspection and review of supplied source and client plan. Student browser testing remains pending.

## 2. Test Environment
Remote webpage retrieval is not a browser rendering test. Record actual browser versions and results below.

| Browser | Narrow 390 × 844 | Intermediate 768 × 1024 | Wide 1440 × 900 |
|---|---|---|---|
| Chrome (version pending) | Pending | Pending | Pending |
| Edge or Firefox (version pending) | Pending | Pending | Pending |

## 3. Definition of Done Review
Reviewed [Client Project Plan](client-project-plan.md), sections 5, 7, 8, 9 and 16, and [approved content](../assets/approved-content.md). The supplied Week 14 HTML is a starter, not the deployed WordPress implementation.

| Requirement | Evidence / status |
|---|---|
| R1 shared navigation | Four correct labels on preview home; other pages unverified |
| R2 location and hours | Home CTA present; destination returned coming-soon page |
| R3 menu | Menu link present; destination could not be retrieved |
| R4 no invented facts | Home text matches supplied material; other pages pending |
| R5 brand and values | Home brand statement and description present; About unavailable publicly |
| R6 responsive | Pending browser testing |
| R7 descriptive labels | Home menu and location CTAs descriptive |
| R8 internal links | Public Locations and About access blocked; Menu inconclusive |
| R9 titles and headings | Home title and main heading present; other pages pending |
| R10 200% zoom | Pending |
| R11 mobile visit information | Pending |
| R12 maintainable HTML | Uploaded HTML is incomplete and differs from WordPress; confirm approved deployment approach |

## 4. Functional Testing
| Task | Observed result |
|---|---|
| Find location and hours | Locations link resolves to coming-soon screen without preview access; blocked |
| Scan menu | Menu destination retrieval failed; inconclusive |
| Understand brand | Home preview includes approved brand and company description; partial pass |
| Navigate between pages | Home navigation labels present; About and Locations blocked for public visitor |
| Read/share enlarged text | Pending |

No custom interaction required by plan; verify any WordPress mobile menu actually used.

## 5. Responsive Testing
At each viewport in section 2, check all four pages for navigation, overflow, clipping, content order, buttons and images. Record actual observations. Pending.

## 6. Cross-Browser Testing
Repeat navigation and primary tasks in two browsers. Record versions, differences and results. Pending.

## 7. Accessibility Testing
- Tool-assisted: run axe DevTools or Lighthouse Accessibility on each published page; record findings and date. Pending.
- Keyboard: Tab, Shift+Tab, Enter, Space where applicable; check focus visibility/order and mobile menu. Pending.
- Headings/landmarks: one main heading observed in home text extraction; full DOM review pending.
- Alternative text: inspect meaningful images and decorative image treatment. Pending.
- Links/buttons: home CTA labels are descriptive; full review pending.
- Contrast: measure text/background pairs; pending.
- Reflow: test 200% zoom and narrow layout; pending.

## 8. Content & Link Review
Home preview uses approved brand statement and company description. No unapproved prices or addresses observed on home. Menu, About, location details, assets, footer consistency and metadata require full review. Approved location details were not included in supplied materials; do not invent them.

## 9. Defect Log
| ID | Severity | Location / reproduction | Expected | Actual | Status / resolution |
|---|---|---|---|---|---|
| QA-01 | Critical | Open shared home; follow Locations or About without preview token | Public visitor can access required pages | Coming-soon page with login; home also identifies itself as preview | Open; publish public site and retest all pages |
| QA-02 | High | Extract uploaded project; open index.html and inspect navigation/files | Repository contains current four-page release source | Starter instructional text, Home-only navigation, no other HTML pages | Open; synchronize actual production source or confirm instructor-approved WordPress workflow |

Menu retrieval failure is inconclusive, not independently classified as a defect until reproduced in a browser.

## 9a. Export inspection and candidate corrections (December 6, 2026)
The supplied Simply Static export contains all four approved pages. Source inspection confirmed that all visible internal links resolve to included page files, each page has one H1, skip links resolve to an existing target, and the shared stylesheet is included. The old starter homepage is replaced in this package. Unneeded preview scripts, WordPress-only discovery links and unused plugin assets were excluded; canonical URLs point to the intended GitHub Pages site. These are source-level checks, not live browser tests.

QA-02: correction packaged; deployment and live retest pending. QA-01: static candidate prepared; public retest pending. Location and hours remain explicitly pending approved client information. No addresses or hours were invented.

## 10. Retest Record
No fixes have been verified. Repeat QA-01 and QA-02 reproduction steps after correction; record date, browser, URL, commit and result. Do not mark Verified Fixed until confirmed.

## 11. Regression Check
Pending: after publication and source synchronization, repeat Home → Menu, Home → Locations, About → Home, shared navigation, keyboard and responsive checks.

## 12. Final Defect Summary
| Severity | Open | Verified fixed |
|---|---:|---:|
| Critical | 1 | 0 |
| High | 1 | 0 |
| Medium | 0 recorded | 0 |
| Low | 0 recorded | 0 |

Counts reflect only findings so far, not completed testing.

## 13. Release Readiness
**Not ready.** Public access is blocked, repository source does not match the preview, and required browser/accessibility tests remain outstanding. Release status must be reassessed after fixes, publication and student verification.

## 14. Remaining Issues
Public URL, production source, confirmed location content (or approved placeholders), browser testing, accessibility audit, retests and GitHub deployment verification remain pending.

## Final QA Handoff Check
- [x] Client plan reviewed
- [x] Initial defects recorded
- [ ] Public release verified
- [ ] Two browsers and three viewports tested
- [ ] Automated and manual accessibility checks complete
- [ ] Required defects fixed and retested
- [ ] Regression checks complete
- [ ] README and report link to verified public release
- [ ] GitHub commit pushed and direct report link submitted
