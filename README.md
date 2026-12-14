# SeatAI Enterprise — Seat Mapping Demo

Browser-based prototype that digitises venue seating plans into interactive vector seat maps. Upload a seating plan as a PDF, image (PNG/JPG/WEBP) or structured text; the demo detects seat and stage geometry, reconstructs the layout as an interactive SVG map, and lets an organiser assign sections, ticket categories and pricing tiers, validate the geometry, and run multi-seat booking.

**Live demo:** https://mslabba.github.io/seat-mapping/

## Files

- `index.html` — application shell, layout and views (setup wizard, seat map, booking, analytics)
- `pdf-reconstructor.js` — seating-plan recognition and SVG reconstruction engine
- `script.js` — UI controller, booking state and persistence (browser localStorage)

Runs entirely client-side. Chart.js and PDF.js load from CDN; no build step — open `index.html` or serve the folder as static files.
