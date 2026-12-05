# Slapz

![Slapz preview](slapz-thumbnail.png)

A front-end prototype of an online sticker shop, built as a single HTML file with plain HTML, CSS and JavaScript (no frameworks, no build step).

**Live demo:** https://slapz-store.vercel.app

## Features

- Product grid with search, categories and subcategories
- Sticker size picker with per-size pricing (prices in DT)
- Shopping cart that persists between visits
- Checkout form with validation and Tunisian governorate / city selects
- Admin dashboard to add, edit and delete categories and products, protected by an access code
- Light and dark themes, keyboard-friendly focus handling and reduced-motion support

## Run it

Download `index.html` and open it in a browser. Nothing needs to be installed.

## Deployment

The live demo is hosted on [Vercel](https://vercel.com) and connected to this repository, so every commit to the main branch is deployed automatically. There is no build step: Vercel serves `index.html` as it is.

## Admin dashboard (demo)

Open the admin button and enter the demo code: `slapz-demo`.

The code is stored only as a salted PBKDF2-SHA256 hash (200,000 iterations), checked with the browser's Web Crypto API. If you reuse this project, generate your own salt and hash and replace `ADMIN_CODE_SALT` and `ADMIN_CODE_HASH` in `index.html`.

## Limitations

This is a prototype, not a production shop.

- There is no backend. The catalog, cart and orders are stored in the browser's `localStorage`, so orders are never sent to a server or to the shop owner.
- The admin check runs in the browser. It keeps casual visitors out but cannot be enforced like a server-side login.
- Product photos added through the dashboard are kept in `localStorage`, which has a small storage quota.

## What I would add next

A small backend (for example Python with a SQL database) to store orders and products, server-side admin login, and real payment and delivery handling.

## Author

Ahmed El Barez, 2026.

## License

Released under the [MIT License](LICENSE.txt). You are free to use, modify and share it, as long as the copyright notice is kept.

Contributions and suggestions are welcome: open an issue or a pull request.
