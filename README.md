# Weeeee! Ο πιγκουίνος

A 3D sliding game designed by a 6-year-old: push an emperor penguin off the top of a mountain
and see how far it slides.

## Play

**Online:** https://ventouris.github.io/penguin-slide/

Locally: open `index.html` in a browser (needs internet for three.js and the font).

**Controls**: tap **Σπρώξε!** when the ring is full for the strongest push. Steer by holding the
left or right side of the screen, or with the ← → keys.

**Rules**: ramps launch the penguin and fish make it faster. Rocks, ice blocks and snowmen slow
it down. When it stops, pick any of ten mountains from around the world. The best distance on
each mountain is saved in the browser (localStorage).

## Code

One self-contained `index.html`, no build step. three.js loads from jsDelivr.
