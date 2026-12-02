# Aryan Realty — Real Estate Listing Platform

A responsive, semantic HTML5 and CSS3 real estate listing interface built for Web Dev I Lab Assignment 5.

## Theme & Features
- **Theme:** Real Estate Listing Platform (`Aryan Realty`)
- **Sections Implemented:**
  - Accessible skip link, sticky header with brand mark, internal navigation links, and call-to-action button
  - Full-width hero banner with entrance animation (`@keyframes heroReveal`) and quick property search bar
  - Property catalog with a visual filter sidebar (listing status, bedrooms, price ceiling, and amenities) and a responsive property card grid
  - "Why Choose Us" value cards and key platform metrics
  - Featured real estate agents section
  - Property viewing & inquiry form with associated labels and required fields
  - Footer with navigation links, contact details, SVG social icons, and copyright

## Layout & Breakpoints
- **Layout Techniques:** CSS Flexbox for header and footer alignment; CSS Grid for the search bar, filter sidebar, property listings, feature cards, agent cards, and inquiry layout; CSS custom properties (`:root`) and relative units (`rem`, `%`).
- **Breakpoints:**
  - Desktop (`>= 1024px`)
  - Tablet (`<= 900px` and `<= 768px`, stacking header items and switching grids to single-column at `<= 768px`)
  - Mobile (`<= 480px`)

## How to Open Locally
1. Clone or download the repository folder (`capstone-Aryan-Choudhary-lab5`).
2. Ensure `index.html`, `style.css`, and the `images/` folder are in the same root directory.
3. Open `index.html` in any modern web browser (or run a local preview server such as VS Code Live Server).