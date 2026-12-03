# HavenKey Realty — Real Estate Listing Platform

## Project Title & Theme
- **Project:** Web Dev Lab Assignment 5 — Capstone Responsive Website Project
- **Theme:** Real Estate Listing Platform (`HavenKey Realty`)

## Implemented Sections
1. **Header & Navigation:** Sticky navigation bar with brand logo, internal section links (`Properties`, `Gallery`, `Agents`, `Why Us`, `Contact`), and an accessible "Skip to main content" link.
2. **Hero Banner:** Full-width banner featuring headline, tagline, call-to-action button, and entrance keyframe animation (`heroFadeUp`).
3. **Property Search & Filter Controls:** Top search bar (location, price range, bedrooms, property type) paired with a sidebar filter panel (listing status, amenities, floor area).
4. **Property Listings Grid:** Responsive CSS Grid displaying 6 featured property cards (`<article>`) with `For Sale` / `For Rent` badges, pricing, addresses, and room specs.
5. **Property Interior Gallery:** Asymmetric image gallery showcasing living rooms, kitchens, bedrooms, bathrooms, and patio spaces with captions.
6. **Featured Agents:** Agent profile cards with portraits, titles, bios, sales records, and tour scheduling links.
7. **Why Choose Us & Agency Stats:** Three value-proposition cards followed by a 4-column agency statistics bar.
8. **Tour Inquiry Form & Footer:** Validated inquiry form with `<label>` elements and a footer containing quick links, inline SVG social icons, and copyright details.

## Layout Techniques & Breakpoints
- **CSS Variables (`:root`):** Custom properties for colors, fonts, border radius, shadows, and root font sizing (`rem`).
- **Flexbox & CSS Grid:** Flexbox handles header alignment, card metadata rows, and footer layout; CSS Grid manages the search filter bar, sidebar-to-listings layout, property grid, interior gallery, and agent cards.
- **Responsive Breakpoints:**
  - **Desktop (`> 1024px`):** 3-column property grid alongside a 250px filter sidebar.
  - **Tablet (`<= 1024px`):** 2-column property grid with horizontal filter controls.
  - **Small Tablet / Large Mobile (`<= 768px`):** Stacked navigation bar and single-column grids.
  - **Mobile (`<= 480px`):** Single-column search bar, gallery, and stats layout.

## How to Run Locally & Live Demo
1. Clone or download this repository (`capstone-yourname-lab5`).
2. Open `index.html` directly in any web browser (Chrome, Firefox, Edge, or Safari), or launch it using VS Code Live Server.
3. **Live Site (Netlify):** *(Paste your Netlify URL here after deploying)*
4.