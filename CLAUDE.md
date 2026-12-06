# Fabrixa (Fashion and Sourcing)

- What: one-page company site for Fabrixa, an apparel sourcing company in Dhaka. Vanilla HTML/CSS/JS in `index.html`, no build step. Served by GitHub Pages.
- Layout modelled on padmatextiles.com (structure and feel only): full-bleed split hero, two-column intro, MISSION/VISION outlined vertical words with red rules, product-type word wall, process steps, compliance list, connect + map, photo footer. All copy and images are our own; never copy Padma text, logos or client lists.
- Brand: red accent #bb1623 (sampled from the logo); logo files img/logo.png, img/logo-white.png (footer), img/favicon.png, cream #fffbf5, Nunito Sans 900 headings, Oswald for the logo wordmark.
- EN/Bengali toggle: `data-i` keys, Bengali strings in the `BN` object.
- Facebook: `FB_ID` (61587824068787). Every contact/enquiry button opens the Facebook page directly (Sami: not Messenger).
- Images: `img/mb/<mondaybd product id>.jpg`, all mondaybd.com products incl. brand/character prints (Sami decided 2026-12-06 after trademark warning). No stock/internet photos. Caps from Sami: img/mb/cap1-7.webp. `PRODUCTS` = one entry per category with an `imgs` array (card rotates photos, modal shows gallery).
