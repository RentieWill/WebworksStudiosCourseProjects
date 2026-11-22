# Week 10: Meet React — Component-Based Web Development

## Project Overview

**Role:** Junior Front-End Developer  
**Project:** Community Connect React Service Directory

For this project, I updated the supplied Community Connect page so the service cards are created with React instead of writing the same card markup over and over. I kept the original design and service information, then added category filters so visitors can choose which resources they want to see.

---

# React Decisions

## Decision 1

**React Concept:** Reusable component and props

**Used For:** I made `ServiceCard.jsx` a component that receives the category, title, description, and detail as props from `App.jsx`.

**Why It Helps:** The same card layout can display different services without copying the HTML each time. If I need to change the card layout later, I only have to update it in one place.

## Decision 2

**React Concept:** Array `map()` and stable keys

**Used For:** I used `filteredServices.map()` to create a ServiceCard for each service object and used `service.id` for its key.

**Why It Helps:** The cards come from the supplied data, so the content is easier to update. The IDs give React a consistent way to keep track of each card when the list changes.

## Decision 3

**React Concept:** `useState()` and event handling

**Used For:** I used `useState()` to store the selected category. Each filter button uses an `onClick` event to update that value, and the displayed list is filtered based on it.

**Why It Helps:** The page updates when someone chooses a filter without manually changing the page elements. The `aria-pressed` value also tells assistive technology which filter is selected.

---

# React Reflection

In Week 8, I used JavaScript to find elements and change the DOM directly. React feels more organized because I can make one component and reuse it with different information. State also makes the filter buttons easier because React updates the cards when the selected category changes. One thing that took some getting used to was understanding props, state, and how React renders the page. I think this approach is useful for professional websites that have repeated sections and interactive features that need to stay organized.

---

# Testing Notes

- [x] `npm install` completed successfully
- [x] `npm run dev` checked in a browser
- [x] ServiceCard is reusable
- [x] Services render from the supplied array
- [x] Every rendered service uses a stable key
- [x] All filter is implemented
- [x] Health filter is implemented
- [x] Housing filter is implemented
- [x] Community filter is implemented
- [x] Active filter is visually clear through the supplied CSS
- [x] Active filter uses an accessible `aria-pressed` state
- [x] Native buttons support keyboard interaction
- [x] Supplied responsive layout is preserved
- [x] Browser console checked in a browser
- [x] `npm run build` completed successfully

---

# Final Handoff Check

- [x] My project folder is named `week10-react`
- [x] I used the supplied React/Vite project
- [x] `ServiceCard.jsx` exists
- [x] I used props
- [x] I used `map()`
- [x] I used stable keys
- [x] I used `useState()`
- [x] I used React event handling
- [x] I used native buttons for filters
- [x] `node_modules` is not included in the project
- [x] `dist` is not included in the project
- [x] My README is complete
- [x] I committed and pushed the completed project




