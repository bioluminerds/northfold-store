# Northfold store

- What: single-page clothing store (vanilla HTML/CSS/JS in `index.html`, no build step). Products in the `P` array; cart and wishlist in localStorage (`nf_` keys).
- Style: warm off-white, big bold display type, glassy cards, rounded photos; light/dark tokens on `:root`; works at 390px with no horizontal scroll.
- Done: hero collage, virtual fitting room (coverflow cards, tap to swap the model photo with a scan-line wipe, full-look strip), category tiles, filters/sort/search, product modal, bag and wishlist drawers, 29 products.
- Fitting room shows each item's own model photo; models differ per item, it does not composite garments onto one body.
- Images: `img/p<n>.webp` (800px, q74), all from Unsplash under the Unsplash License (free commercial use, no attribution required). Photo IDs per product are in `CREDITS.md`.
- Avoid branded/logo items when replacing photos.
