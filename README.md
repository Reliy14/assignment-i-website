# Discover Nepal — Assignment I: Static Website Project

## Theme
**Travel Destination Website** — a guide to Nepal covering its geography, top destinations, culture and festivals, and practical travel planning.

## Folder Structure

```
assignment-i-website/
│
├── index.html          → Home page
├── about.html           → About Nepal (geography, people, elevation infographic)
├── destinations.html    → Top 5 destinations
├── culture.html         → Culture, festivals, food & etiquette
├── travel-tips.html     → Visas, seasons, altitude sickness, budgeting
├── gallery.html         → Photo gallery
├── resources.html       → List of official/trusted external resources
├── contact.html         → Contact / feedback form
│
├── css/
│   └── style.css        → Single external stylesheet for the whole site
│
├── images/               → (site currently uses hotlinked Wikimedia Commons
│                            images — see "Image Sourcing" below)
│
└── README.md
```

## Design Concept
The site's visual theme is built around **altitude** — Nepal spans from 60m in the Terai plains to 8,849m at the summit of Everest, and this range is used as the recurring motif: a mono-spaced "altitude ticker" in the header, elevation labels on destination cards instead of generic numbering, and an elevation-ladder infographic on the About page.

- **Colors:** deep dusk-mountain blue (`--ink`), warm snow background (`--snow`), marigold/saffron accent (`--saffron`), rhododendron red (`--rhodo`, Nepal's national flower), pine green (`--pine`).
- **Typography:** Fraunces (serif display headings), Inter (body text), JetBrains Mono (data labels, altitude figures).

## CSS Features Used
- External stylesheet (`css/style.css`), linked from every page.
- CSS custom properties (`:root` variables) for a consistent color/type system.
- CSS Grid for card layouts, destination rows, and the footer.
- Flexbox for navigation and stat rows.
- **Responsive layout** with `@media` queries at 860px and 640px breakpoints, including a mobile nav toggle.
- **CSS transitions** throughout, including:
  - Card hover lift + shadow (`.card:hover`)
  - Image zoom on hover inside cards and gallery (`transform: scale(...)`)
  - Nav link underline slide-in (`::after` width transition)
  - Button hover lift and color change
  - Form input focus glow

## Content Notes
- All written content (destinations, culture, travel tips, history) was researched and summarized in original wording for this assignment.
- Photographs are sourced from **Wikimedia Commons** under Creative Commons licenses (CC BY-SA); links to the source category are included on the Resources page.
- The "Resources" page lists official and trusted third-party organizations for further research (Nepal Tourism Board, Department of Immigration, WHO travel advice, UNESCO, etc.).
- The contact form is a front-end demo only (no backend) — it prevents default submission and shows a confirmation note, as noted on the page itself.

## How to View the Site
1. Download or clone this repository.
2. Open `index.html` directly in any web browser (double-click the file, or right-click → Open With → your browser).
3. No build step, server, or dependencies are required — this is a fully static site.
4. Navigate using the top navigation bar; on narrow screens, tap the ☰ icon to open the menu.

## Repository
`assignment-i-static-website`
