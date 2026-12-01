# Ruyton XI Towns Store

A click & collect website prototype for the village shop on Church Street in Ruyton-XI-Towns, Shropshire (UK). Customers browse local meat, cheese and bundles from named suppliers, order and pay through the shop's SumUp store, and collect in person. This gives a small independent shop online ordering without a custom backend.

**Live:** https://sp1zy.github.io/ruytonstore/

![Home page](docs/home.webp)

| Shop with category filters and sorting | Mobile |
|---|---|
| ![Shop page](docs/shop.webp) | ![Mobile home page](docs/mobile.webp) |

## Features

- **One product list.** [`js/products.js`](js/products.js) holds the products, categories, shop link and opening hours. The shop owner only edits this one file: adding an object adds a card to the shop (and to the home page if `featured: true`).
- **Shop page with filters and sorting.** Filter by Butchery, Deli & Cheese or Bundles, and sort by name or price. The chosen category is kept in the URL (`shop.html#bundles`), so the "Bundles" menu item and shared links open the right view.
- **"Open now" status.** Calculated live from the opening hours ("Open now · until 20:00" / "Closed · opens 07:30 tomorrow"), with today's row highlighted in the hours table.
- **Checkout handled by SumUp.** Every "Order" and "Basket" button links to the shop's SumUp store, so card payments and the basket stay with a PCI-compliant provider and the site itself needs no server or database. Products fall back to the store's product list until their exact SumUp URLs are filled in.
- **Responsive and accessible.** Mobile menu with `aria-expanded`, `aria-current` on the active page, screen-reader text on the "Order" buttons, explicit image sizes to avoid layout shift, and lazy-loaded product photos.

## Built with

HTML, CSS and vanilla JavaScript. No framework and no build step; hosted on GitHub Pages.

```
index.html   shop.html   about.html
css/style.css
js/products.js   products, categories, SumUp link, opening hours (the file to edit)
js/main.js       shared behaviour: mobile menu, open-now status, product cards, filters and sorting
assets/img/      logo and product photos
```

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Credits

Product photos and supplier names belong to the shop and its suppliers. Design and code by [Christian Stråhle](https://github.com/Sp1zy).
