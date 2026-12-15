# Wedding_Invitation2

The same wedding invitation with a longer opening: fireworks, then an envelope that opens into the invitation card.

## What it does

- `index.html` — fireworks drawn on a canvas for about six seconds under a "lets go..." title, then a gold envelope scene. Pressing Open shakes the seal, opens the flap and reveals a glass card with the Basmala, the verse, the date 4 August 2026 and the two names, plus a "View Full Invitation" button that fades through to `main.html`. On a first visit the button also starts a 30-second automatic redirect, and `main.html` is prefetched on load.
- `main.html` — the invitation: a save-the-date card, the Henna night at ElMasjid_ElKabeer, the wedding day at Le Palace Wedding Hall, a live countdown to 4 August 2026, an "Our Moments" photo strip with click-to-enlarge, a "Leave a Message" form posting to a Google Form, and WhatsApp and map links.
- `main.js` — the countdown, scroll reveals with `IntersectionObserver`, the photo viewer, the form handling and the remembered state of the location links in `sessionStorage`.

## Files

- `index.html`, `main.html` — the opening sequence and the invitation page
- `main.js` — countdown, reveals, gallery, form and links
- `CSS/widding.css`, `CSS/display.css`, `CSS/normalize.css` — invitation styles
- `photo/` — the family photo, the gallery photos and the background

## Tech

HTML, CSS (keyframes, `backdrop-filter` glass panels, responsive rules) and vanilla JavaScript with canvas, `IntersectionObserver` and `fetch`, plus Google Fonts and Font Awesome from a CDN. No build step.

## Run it

Open `index.html`, or use the live version:
https://abdalsalam26.github.io/Wedding_Invitation2/

## Author

Mohamed Ahmed Abdelsalam Esmail — computer science student at Zagazig University, Egypt.
