# Week 14 implementation guide

Open this folder in VS Code. Work in your existing repository, not a second weekly project.

## 1. Shared navigation
The plan specifies index.html, menu.html, locations.html and about.html. Add links for all four to the starter nav. Set aria-current="page" only on the current page. Copy the shared header and footer into each page as you create it. Use the existing skip link and main-content ID.

Example of one additional link:

```html
<li><a href="menu.html">Menu</a></li>
```

## 2. Homepage
Use the approved brand statement as the h1. Replace the instructional paragraphs with the approved company description. Link View the Menu to menu.html and Find a Location to locations.html. Remove the Production Reminder section from the public page.

## 3. Menu
Use one h1 and an h2 for each of the three approved categories. Copy the item names exactly from assets/approved-content.md. Use unordered lists. Do not add prices or descriptions.

## 4. Locations & Hours
Build the visit-information structure. Ask your instructor for the approved placeholder details. Until then, clearly identify missing details as pending rather than presenting invented addresses or hours.

## 5. About
Use the supplied About paragraph and five values. Keep the content short. Link back to visit information.

## 6. CSS practice
The starter already has a wrapping navigation and a narrow-screen header. Try a warm cream background and dark coffee-brown text, checking contrast before adopting them. For repeated menu groups, experiment with this reusable layout:

```css
.menu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
  gap: 1.5rem;
}
```

Apply the class to the parent of the menu sections. Inspect the layout at 375, 768 and 1440 pixels. Keep the navigation visible rather than adding an unnecessary JS toggle. Remove the starter script reference if no interaction is needed.

## 7. Git and publication
Suggested commit sequence (after actually completing each step):
- Build shared navigation and homepage
- Add approved menu and visit information
- Add about page and responsive styling
- Document production status and testing

Push to your existing repository. Open the actual GitHub Pages URL, test it, then update README.md with the verified URL and actual status. Submit the GitHub folder link, not this ZIP.
