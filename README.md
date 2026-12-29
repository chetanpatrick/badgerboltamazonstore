# BADGER BOLT store (frontend)

HTML5, CSS3, Bootstrap 5.3, vanilla JavaScript. No build step.

## Open with VS Code Live Server
1. Unzip, then in VS Code choose File > Open Folder and pick `badger-bolt-store`.
2. Install the "Live Server" extension (by Ritwick Dey).
3. Right-click `index.html` > Open with Live Server.

Internet access is needed for Bootstrap, Bootstrap Icons and Poppins (CDN).

## Structure
- Root: home, categories, products, search, best sellers, new arrivals, about, contact, cart, wishlist, privacy, terms
- `categories/` 10 category pages, `subcategories/` 35 pages, `products/product-detail.html`
- `assets/css`, `assets/js`, `assets/images/{logo,banners,products,icons}`

## Editing
| What | Where |
|---|---|
| Add more products | `MY_PRODUCTS` in `assets/js/products.js` |
| Categories and names | `assets/js/categories.js` |
| Phone, email, address, social, form endpoint, video | top of `assets/js/main.js` (contact page panel is in `contact.html`) |

Renaming a subcategory: change its name in `categories.js` and in the `<title>` of its page. Changing its slug also means renaming its page and image.

## Images
Product and category photos come from your store (see "Store products and photos" below). `assets/images/products/` holds low-resolution reference crops, used only if a store photo fails to load.
The logo is a redrawn SVG: replace `assets/images/logo/badger-bolt.svg` with the original artwork.

## Placeholders to complete before launch
Ratings, availability, SKUs, specifications, features, applications, company story, email, address, social links, video, privacy and terms text. Best Sellers and New Arrivals are hand-picked (edit BEST and NEW in `assets/js/products.js`).

## Backend and payment integration needed
| Feature | Now | Needed |
|---|---|---|
| Cart, wishlist | localStorage, one browser | server-side carts linked to accounts |
| Checkout | "Request a Quote" fills the contact form | orders, tax, shipping, payment gateway |
| Contact form | validates only; does not send | endpoint in `formEndpoint` (server validation, spam protection) |
| My Account | information popup | authentication and order history |
| Catalogue and search | JavaScript data file | product API (your Magento store could provide it) |

Pages are rendered by JavaScript. For search engine ranking, serve real product and category pages from the backend.

## Store products and photos
`assets/js/catalog.js` holds product names, prices and photo paths copied from www.badgerbolt.com. It is a snapshot: prices and stock do not update by themselves.
Photos load from the store's media server. Before launch, copy them into `assets/images/` or keep the server public. The home page no longer uses `hero-products.jpg`.
