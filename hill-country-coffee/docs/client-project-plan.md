# Hill Country Coffee — Client Project Plan

**WebWorks Studio**  
**Week 13: Kick Off the Client Project — Discovery & Planning**

**Student:** [Your Name]  
**Date:** November 28, 2026

> This is a discovery and planning document. It uses only the supplied client brief, personas, approved content, and asset notes. Missing client facts are recorded as dependencies, assumptions, or open questions, not invented.

---

# 1. Client & Project Summary

Hill Country Coffee is an independent regional coffee company in Central Texas. It serves espresso drinks, brewed coffee, cold beverages, teas, and rotating café food in welcoming, neighborhood-style cafés. Its current web presence has grown inconsistently: key information is hard to scan on a phone, the visual presentation is uneven, and customers sometimes struggle to find basic details quickly. The new site serves local regulars, people searching for a coffee stop while out in the area, Hill Country visitors, and customers who want to review drinks and food before visiting. The central problem is making practical visit information (location, hours, menu) fast to find and easy to scan on mobile, while expressing a warm, relaxed, local brand. The site must also stay realistic to complete and maintain.

---

# 2. Prioritized Business Goals

## Goal 1 — Highest Priority

**Goal:**  
Make café location and hours information quick to find and easy to use on a mobile device.

**Why it matters:**  
Practical visit information is what turns a site visit into a café visit. The client's most frequent users are often on a phone while already out.

**Evidence from the brief:**  
The brief lists "quickly find café/location information" as a site goal and "mobile usability is important" and "location and hours information should be easy to find" as known priorities. It also says important information is "difficult to scan on a phone." Maya's goals center on hours and nearest café information.

## Goal 2

**Goal:**  
Help customers explore and scan the coffee, tea, and food offerings before they visit.

**Why it matters:**  
Customers want to confirm that a familiar drink or food item is available, or decide whether the café fits their plans, without calling.

**Evidence:**  
The brief says the site should help customers "explore coffee and food offerings," and "the menu should be easy to scan." Maya wants to check availability, and Renee wants to review menu categories and plan without calling. The approved content lists three menu categories (prices and descriptions are not yet supplied).

## Goal 3

**Goal:**  
Communicate what makes Hill Country Coffee distinctive, including its welcoming character and connection to the local community and Texas Hill Country, without getting in the user's way.

**Why it matters:**  
First-time visitors need quick context to decide whether the café fits their plans, and the brand is warm, local, and handcrafted rather than corporate.

**Evidence:**  
The brief asks the site to help customers "understand what makes Hill Country Coffee distinctive" and the "connection to local community and the Texas Hill Country," and says the site should communicate the brand "without getting in the user's way." Daniel has never visited and wants to know what kind of place it is. The approved content supplies the company description, brand statement, and values.

---

# 3. Target Users & User Needs

## Maya — Mobile Regular

**Context:**  
Lives in the area, stops for coffee several times a month, and usually visits the site from her phone while already out.

**Primary goal:**  
Get the specific information she needs (hours, nearest café, drink/food availability) with minimal navigation.

**Important information/tasks:**  
Confirm opening hours; find nearest café information; check whether a familiar drink or food option is available.

**Likely friction:**  
Buried hours, vague navigation labels, large amounts of promotional material before useful information, and menus that are hard to scan on a small screen.

**Design/accessibility implication:**  
Hours and location must be reachable from every page in one step. Navigation labels must be plain. Layouts need clear hierarchy, touch-friendly controls, and readable text at phone size.

## Daniel — Hill Country Visitor

**Context:**  
Visiting Central Texas and planning a day trip. Has never visited. May arrive from a search engine on any page, using both phone and laptop.

**Primary goal:**  
Decide whether Hill Country Coffee fits his plans and find where it is.

**Important information/tasks:**  
Understand what kind of place it is; find location information with context; understand the general menu; feel confident the information is current.

**Likely friction:**  
Sites that assume prior knowledge, location information without context, unclear navigation labels, and important information that appears only inside images.

**Design/accessibility implication:**  
Every page must make sense as an entry point (clear page titles, consistent navigation, brief brand context). Use familiar labels (Menu, Locations, About, Hours). All important information must be real text, not text in images.

## Renee — Deliberate Planner

**Context:**  
Likes meeting friends at local cafés but reviews options first. Uses desktop and mobile, reads headings and details, and may zoom text or enlarge browser text.

**Primary goal:**  
Review the menu and atmosphere and plan a visit without calling the café.

**Important information/tasks:**  
Review menu categories; identify food and beverage choices; understand the atmosphere and values; share useful information with a friend.

**Likely friction:**  
Small or low-contrast text, layouts that break when text is enlarged, menus in tiny PDFs or images, and non-descriptive links such as "click here."

**Design/accessibility implication:**  
Menu content must be real, structured HTML text with meaningful headings. Contrast must be strong, layouts must reflow at 200% zoom/enlarged text, and link text must be descriptive. Pages should be easy to share by their own URLs.

---

# 4. User-Need Statements

## Maya

Maya needs a way to find café hours, location, and menu availability in a few taps on her phone so that she can decide quickly whether to stop without hunting through pages.

## Daniel

Daniel needs a way to understand what Hill Country Coffee is and where it is from whichever page he lands on so that he can confidently decide whether it fits his Hill Country plans.

## Renee

Renee needs a way to read clear, well-organized menu and café information that remains readable when text is enlarged so that she can plan a visit with friends without calling.

---

# 5. Priority User Tasks

| Priority | User Task | Primary Persona(s) | Why It Matters |
|---|---|---|---|
| 1 | Find café location and confirm hours on a phone | Maya, Daniel | Highest-frequency practical need and the client's top priority; all three goals depend on it |
| 2 | Scan the menu categories and items | Maya, Renee, Daniel | Customers want to check availability and plan before visiting; the menu must be scannable on small screens |
| 3 | Understand what kind of place Hill Country Coffee is | Daniel, Renee | Helps first-time visitors decide; supports brand and local-connection goals |
| 4 | Navigate between key pages predictably from any entry page | Daniel, Maya | Visitors may land anywhere; vague or inconsistent navigation is a stated friction |
| 5 | Read and share information comfortably with enlarged text or on different devices | Renee | Supports readability and reflow needs, and sharing with a friend |

---

# 6. Content Inventory & Organization

| Content / Proposed Section | Primary Purpose | Primary User Task | Supplied Content / Assets | Missing / Needed | MVP or Future |
|---|---|---|---|---|---|
| Home / introductory content | Orient visitors quickly, state what the café is, and route them to hours/location and menu | Understand the place; reach location and menu in one step | Company description; brand statement ("Coffee Made for the Pace of the Hill Country"); approved calls to action (View the Menu, Find a Location, Plan Your Visit) | Final photography; logo; confirmed hours and location summary | MVP |
| Menu | Let visitors scan coffee, tea, and food offerings | Check availability; review options | Three approved menu categories: Espresso & Coffee, Tea & Other Drinks, Café Food, with item names | Prices; product descriptions; dietary/allergen information; menu imagery | MVP (categories and item names; no invented prices or descriptions) |
| Locations & Hours (Plan Your Visit) | Give practical visit information | Find location; confirm hours | Instructor-approved placeholder location information is promised "during production" | Street address, phone, business hours, number of locations, map/directions approach | MVP (structure now; content is a dependency) |
| About | Communicate values and local connection briefly | Understand atmosphere and values | About paragraph; values: quality, hospitality, community, simplicity, local connection | Photography; any team/story content (not requested) | MVP |
| Footer (site-wide) | Provide consistent access to key information | Reach hours/location and navigation from any page | Navigation labels; calls to action | Final contact details, social links | MVP (navigation and location/hours link); social links are future |
| Imagery & logo | Convey the warm, local brand | Evaluate an unfamiliar place | None supplied yet; asset-notes say instructor-supplied logo, photos, location images, and icons may come later | Logo, photography, icons; alt-text decisions | MVP (needed for the finished site); not selected in Week 13 |
| Newsletter, social, ordering, accounts, reservations | Extended customer features | N/A | None; the brief states none are requested | Client requirements for each | Future / out of scope |

## Content Grouping Notes

Content falls into four groups tied to user tasks: **visit information** (location, hours), **offerings** (menu categories and items), **brand/story** (company description, brand statement, values), and **site-wide support** (navigation, footer, calls to action). Visit information is separate and prominent because it is the top priority and the top friction point for Maya and Daniel. Menu items are grouped by the client's three approved categories so they can be scanned or compared. Brand content is short and split across Home (summary) and About (values) so visitors who want to act are not slowed down.

---

# 7. Functional Requirements

Each requirement traces to a client brief item (CB), persona (P), accessibility need (A), or course constraint (C).

1. The site must provide primary navigation on every page with the labels Home, Menu, Locations & Hours, and About, in the same order and location on every page. (CB: predictable navigation; P: Maya, Daniel)
2. The site must make café location and hours information reachable from the Home page and from the navigation in one step, and display it as real text. (CB: priority 2; P: Maya, Daniel)
3. The site must present all approved menu categories (Espresso & Coffee, Tea & Other Drinks, Café Food) and their listed items as scannable, real-text content, not as an image or PDF. (CB: priority 3; P: Renee)
4. The site must not display prices, hours, addresses, phone numbers, or product descriptions until the client or instructor supplies them; any placeholders must be clearly identified as placeholders. (CB: do not invent facts)
5. The site must communicate what Hill Country Coffee is, its brand statement, and its values using the approved content, so a first-time visitor on any page can understand the business. (CB: distinctiveness, community; P: Daniel)
6. The site must adapt to phone, tablet, and desktop widths without horizontal scrolling or overlapping content. (CB: mobile usability; C: responsive)
7. The site must use descriptive link and button labels, such as the approved calls to action (View the Menu, Find a Location, Plan Your Visit), and not phrases like "click here." (P: Renee; A)
8. The site must have working internal links, with no broken links across all MVP pages. (C: links tested)
9. The site must give each page a unique, descriptive title and a single main heading so visitors arriving from search understand where they are. (P: Daniel; A)
10. The site must remain usable when text is enlarged to 200% or the browser is zoomed, with no loss of content or function. (P: Renee; A)
11. The site must place hours/location content high on mobile pages where it is relevant, before promotional material. (P: Maya)
12. The site must keep content in HTML files that can be edited in VS Code and maintained without special tooling. (CB: maintainable; C)

---

# 8. Accessibility Requirements

Accessibility is a quality requirement for every sprint. It is planned from design, not saved for the end.

## Semantic Structure

Use semantic HTML5 landmarks (`header`, `nav`, `main`, `footer`) on every page, with `section`, `ul`/`ol`, and `address` (when real address content is supplied) used where they match the content. Do not use `div`s for navigation or buttons.

## Heading Structure

Each page has one `h1`, with `h2`/`h3` used in order without skipping levels. Headings describe content (for example, menu category names), not styling.

## Keyboard Access

All links, buttons, and any interactive component must be reachable and operable by keyboard in a logical order. A "Skip to main content" link will be provided if navigation precedes main content.

## Visible Focus

Every interactive element must show a clearly visible focus indicator that is never removed without a replacement.

## Color Contrast

Body text must meet at least 4.5:1 contrast against its background (3:1 for large text and UI components), including any text placed over imagery. Contrast will be checked with a contrast tool on the palette chosen in Week 14.

## Images / Alternative Text

Meaningful images get concise, descriptive alt text. Decorative images use empty alt text. Hours, address, menu items, and other important information must never appear only inside an image.

## Links & Buttons

Link and button text must make sense out of context and match the destination or action. Links that open outside the site, if any, are identified. Touch targets must be large enough to tap comfortably on a phone.

## Responsive Reflow / Zoom

Layouts must reflow to a single column at narrow widths and remain usable at 200% text/zoom with no horizontal scrolling (aside from content such as wide tables, if any) and no clipped content.

## Interactive Components / Forms

No forms are in the MVP (no ordering, reservations, accounts, or newsletter). If a narrow-screen navigation toggle is used, it must be keyboard operable and expose its state with `aria-expanded`. Any form or component added later must have labels, error messaging, and keyboard support before it ships.

## Accessibility QA

Before delivery, the team will: (1) keyboard-test every page, including tabbing order and focus visibility; (2) check heading order and landmarks; (3) check contrast with a contrast checker; (4) review all alt text; (5) test at 200% zoom and at narrow and wide widths; (6) run an automated checker (such as Lighthouse or WAVE) and fix the issues it finds, while recognizing that automated tools do not catch everything. Results are recorded in Week 15 and re-checked in Week 16.

---

# 9. MVP — Must Ship

- [ ] **Home** page with brand summary, clear routes to hours/location and menu, and approved calls to action
- [ ] **Menu** page with the three approved categories and item names as scannable real text
- [ ] **Locations & Hours** page with structure ready for instructor-approved location and hours (clearly marked placeholders until supplied)
- [ ] **About** page with the approved description, values, and local-connection message
- [ ] **Shared navigation and footer** on every page, responsive from phone to desktop
- [ ] **Accessibility requirements** met and checked, plus a public GitHub repository with README and documentation

The MVP is a small four-page site that directly serves the three goals: visit information, menu exploration, and brand. It needs no back end, accounts, or integrations, which the client has not requested. It relies only on supplied content and technologies the team can explain and maintain, so it is achievable in Weeks 14–16 with time left for QA.

---

# 10. Future / Out of Scope

| Idea | Why It Is Not in the MVP |
|---|---|
| Online ordering / e-commerce | Not requested; adds payment, inventory, and legal complexity beyond course scope |
| Customer accounts / loyalty program | Not requested; requires back-end systems and a client program that is not defined |
| Online table reservations | Not requested; requires a booking system and operational decisions |
| Live inventory or "today's availability" | Requires a data source the client has not supplied |
| Newsletter signup | No platform identified; would add a form and data-handling needs |
| Social media API feeds / embeds | No client requirement; third-party scripts add performance and accessibility risk |
| Interactive map or embedded third-party map | Optional enhancement; address data is not yet supplied, and plain text plus a directions link may meet the need |
| Menu search or filtering | Menu is small; categories already support scanning; adds JavaScript beyond the demonstrated need |
| Individual pages per menu item | Descriptions and prices are not supplied; adds content that cannot be verified |
| Blog / news / events | Not in the brief; would need ongoing content and a maintenance plan |

---

# 11. Sitemap / Information Architecture

## Proposed Sitemap

```text
Home (/)
├── Menu
│   ├── Espresso & Coffee      (section on Menu page)
│   ├── Tea & Other Drinks     (section on Menu page)
│   └── Café Food              (section on Menu page)
├── Locations & Hours          (call to action: "Plan Your Visit" / "Find a Location")
└── About                      (values and local connection)

Site-wide on every page:
├── Primary navigation: Home | Menu | Locations & Hours | About
└── Footer: navigation links + location/hours link (final contact details pending)
```

```mermaid
flowchart TD
    H["Home"]
    M["Menu"]
    L["Locations & Hours"]
    A["About"]
    M1["Espresso & Coffee"]
    M2["Tea & Other Drinks"]
    M3["Café Food"]
    N["Primary navigation (every page):<br/>Home | Menu | Locations & Hours | About"]
    F["Footer (every page)"]

    H --> M
    H --> L
    H --> A
    M --> M1
    M --> M2
    M --> M3
    N -.-> H
    N -.-> M
    N -.-> L
    N -.-> A
    F -.-> L
    H -. "View the Menu" .-> M
    H -. "Find a Location" .-> L
    A -. "Plan Your Visit" .-> L
```

## Information Architecture Rationale

The structure is flat, with only four top-level pages, so every priority task is one step from any page. The two highest-priority tasks, finding location/hours and scanning the menu, each have a dedicated, plainly labeled page, using the familiar names (Menu, Locations, Hours, About) Daniel looks for. The menu's three categories are sections of one page, not separate pages, so Maya and Renee can scan or compare without extra taps or page loads. Shared navigation and a footer link to hours/location make every page a usable entry point for visitors arriving from search. The calls to action (View the Menu, Find a Location, Plan Your Visit) connect brand content on Home and About to the practical pages. Whether "Locations" should be singular or plural depends on how many cafés exist (see Open Questions).

---

# 12. Technical Approach

## HTML

**Approach:**  
Hand-written semantic HTML5, one file per page (`index.html`, `menu.html`, `locations.html`, `about.html`), with shared structure repeated across the four pages.

**Reason:**  
Four static pages need no templating system. Semantic HTML directly supports the accessibility requirements, is easy to review in VS Code, and is maintainable by a small team.

## CSS

**Approach / framework, if any:**  
Plain, mobile-first CSS in a single stylesheet using custom properties (variables) for color, type, and spacing, with Flexbox/Grid and relative units (rem, %) for layout. No framework.

**Reason:**  
The site is small and the brand is custom (warm, not corporate), so a framework would add unused code and make overriding defaults harder. Custom properties keep the palette and spacing consistent and easy to adjust. Relative units support zoom and enlarged text for Renee.

## JavaScript

**Needed?** Limited (possibly none)

**Planned use:**  
No JavaScript is needed for the content or MVP tasks. If the four-item navigation cannot stay usable at phone width without a collapse, a small vanilla JS toggle with `aria-expanded` may be added in Week 14.

**Reason:**  
Every priority task is reading and navigating, which HTML and CSS handle reliably and quickly. Avoiding JavaScript reduces accessibility risk and testing time.

## Libraries / Components

**Needed?** No

**If yes, what and why?**  
No third-party libraries are planned. Any library proposed later must be justified by a documented user need.

## GitHub / Deployment

**Approach:**  
All work stays in the single `hill-country-coffee/` folder in the public `webworks-studio` repository, using VS Code and frequent commits with meaningful messages. Deployment will use the course-approved workflow, with the specific hosting method to be confirmed with the instructor (see Open Questions).

## Technologies Considered but Not Selected

- **React / a JavaScript framework:** unnecessary for four mostly static pages; adds build tooling and complexity.
- **WordPress / CMS:** no requirement for non-developer editing was stated beyond "not overly complicated to maintain," and a CMS adds hosting and setup beyond a course-scale project.
- **Bootstrap / Tailwind:** a custom, uncluttered look is easier to control with plain CSS, and the site is too small to need a utility or component framework.
- **Embedded maps, social feeds, ordering widgets:** no requirement; they add third-party scripts and accessibility risk.

---

# 13. Production Milestones

| Milestone | What Should Be True at This Point | Key Dependency |
|---|---|---|
| Production ready (end of Week 13) | Plan, sitemap, requirements, and scope are complete and pushed; README links the plan | Supplied client package; instructor feedback |
| Core site built (Week 14, Production) | All four MVP pages are built in semantic HTML/CSS with shared navigation and footer; responsive from phone to desktop; supplied content is in place; placeholders for missing facts are clearly marked | Instructor-approved location/hours placeholder content; supplied logo and imagery |
| QA / refinement ready (Week 15, QA & Refinement) | Site is tested against functional and accessibility requirements, at multiple viewports and with keyboard; issues are logged, fixed, and re-tested | Completed Week 14 build; accessibility checklist |
| Final delivery ready (Week 16, Delivery & Portfolio) | Final site is deployed and linked; README and documentation are complete; presentation and portfolio/case-study evidence are prepared; all links work | Deployment method confirmed; Week 15 fixes complete |

---

# 14. Risks & Dependencies

| Risk / Dependency | Impact | Likelihood | Response / Mitigation |
|---|---|---|---|
| **Location, hours, and contact details are not supplied** (the brief says they are a dependency until supplied), yet they are the top-priority content | High | High | Build the Locations & Hours page and footer structure with clearly labeled placeholders; request the instructor-approved details at the start of Week 14; never invent facts; confirm real content before Week 16 |
| **Menu content is incomplete** (no prices, descriptions, or allergen information), which could leave the Menu page thin or tempt invented content | Medium | High | Build the Menu from the approved categories and item names only; structure it so prices and descriptions can be added later; record the gap in the README; ask the client/instructor about descriptions and allergen notes |
| **Imagery, logo, and brand assets have not been supplied or selected**, which could delay the build or lead to unapproved images and contrast/alt-text problems | Medium | Medium | Confirm when assets arrive; design layouts that work text-first; use only supplied assets; plan alt text and check contrast for any text over images in Week 15 |

---

# 15. Prioritized Sprint Backlog

| Task | Priority | Effort | Dependency | Status |
|---|---|---|---|---|
| Confirm placeholder location, hours, and contact content with instructor | High | Small | Instructor response | To Do |
| Set up project files (four HTML pages, one CSS file, assets folder) in `hill-country-coffee/` | High | Small | Approved plan | To Do |
| Define palette, type, and spacing with accessible contrast (Week 14 design decisions) | High | Medium | Brand direction in brief | To Do |
| Build shared header, navigation, and footer (responsive; keyboard operable) | High | Medium | Sitemap | To Do |
| Build Home page with brand summary and calls to action | High | Medium | Approved content; assets | To Do |
| Build Locations & Hours page with placeholder structure | High | Medium | Location content (dependency) | To Do |
| Build Menu page with three approved categories | High | Medium | Approved content | To Do |
| Build About page with values and local connection | Medium | Small | Approved content | To Do |
| Add supplied logo/imagery with alt text | Medium | Medium | Assets supplied | To Do |
| Test responsiveness at narrow, mid, and wide widths and at 200% zoom | High | Medium | Core site built | To Do |
| Run keyboard, heading, contrast, and alt-text accessibility checks | High | Medium | Core site built | To Do |
| Test all links and fix issues found in QA | High | Small | QA results | To Do |
| Deploy via the course workflow and verify the live site | High | Small | Deployment method confirmed | To Do |
| Finish README, documentation, and final push | Medium | Small | Final site | To Do |
| Prepare presentation and portfolio/case-study evidence | Medium | Medium | Final site | To Do |

---

# 16. Definition of Done

Before Hill Country Coffee can be considered complete:

## Content

- [ ] Required MVP content is present.
- [ ] Client facts have not been invented.
- [ ] Content has been proofread.
- [ ] Any placeholder location/hours content is clearly identified, or has been replaced with approved content.

## Responsive Design

- [ ] Required pages work at narrow and wide viewport sizes.
- [ ] Content reflows without horizontal scrolling caused by the layout.
- [ ] Hours/location access is easy to reach on a phone-sized screen.

## Functionality

- [ ] Navigation works.
- [ ] Required interactive components work (if any are added).
- [ ] Links are tested.
- [ ] The navigation and footer are consistent on all four pages.

## Accessibility

- [ ] Semantic HTML has been reviewed.
- [ ] Heading structure is logical.
- [ ] Keyboard access has been tested.
- [ ] Visible focus is present.
- [ ] Color contrast has been checked.
- [ ] Meaningful images have appropriate alternative text.
- [ ] Links/buttons have understandable labels.
- [ ] Responsive reflow/zoom has been checked.
- [ ] Menu, hours, and location information is real text, not only in images.

## QA

- [ ] Required pages have been tested.
- [ ] More than one viewport size has been tested.
- [ ] At least two browsers and one real phone or phone emulator have been checked.

## GitHub & Handoff

- [ ] Current source files are pushed to GitHub.
- [ ] README documentation is complete.
- [ ] Final project link works.
- [ ] Repository is public and everything lives in `hill-country-coffee/`.

---

# 17. Open Questions / Assumptions

1. **Locations:** Does Hill Country Coffee have one café or several? This determines whether the page is "Location & Hours" or "Locations & Hours" and whether a location chooser is needed. *Assumption for planning:* the navigation label is "Locations & Hours" because the approved content refers to "cafés," pending confirmation.
2. **Hours and address:** When will the instructor-approved placeholder location information, hours, and contact details be supplied, and in what format? *Assumption:* they arrive at the start of Week 14; until then they are marked placeholders.
3. **Menu detail and assets:** Will the client provide prices, descriptions, and dietary/allergen information, and will the logo and photography be instructor-supplied? *Assumption:* the MVP uses category and item names only, and uses only supplied assets.
4. **Deployment:** Which hosting method is the course-approved workflow for the final site? *Assumption:* the instructor will specify it; the plan does not depend on any one host.

Unanswered questions are not turned into invented facts.

---

# Final Planning Check

- [x] I used the supplied client brief.
- [x] I used all required personas.
- [x] I identified three prioritized business goals.
- [x] I wrote one user-need statement per persona.
- [x] I prioritized user tasks.
- [x] I completed the content inventory and explained how related content should be organized.
- [x] I wrote testable functional requirements.
- [x] I planned accessibility requirements.
- [x] I clearly separated MVP from future/out-of-scope ideas.
- [x] I created a sitemap / information architecture based on user tasks and content organization.
- [x] I justified my technical approach.
- [x] I identified production milestones.
- [x] I identified at least three risks/dependencies.
- [x] I created a prioritized backlog.
- [x] I created a Definition of Done.
- [x] I documented open questions instead of inventing answers.

- [x] I stopped at planning: I did not create Week 14 interface or production work.
