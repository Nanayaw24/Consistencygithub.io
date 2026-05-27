# FreshHarvest — Fruit Shop App

A multi-page fruit storefront built with HTML, CSS, and JavaScript.

## Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Hero, featured fruits, benefits |
| Shop | `products.html` | Full catalog with category filters |
| About | `about.html` | Company story and team |
| Contact | `contact.html` | Contact form and store info |
| Cart | `cart.html` | Shopping cart with quantity controls |

## Features

- 12 Ghanaian local fruits with photos, descriptions, and prices (GH₵)
- Add to cart from Home and Shop pages
- Cart saved in browser `localStorage`
- Category filters on the Shop page
- Responsive layout for mobile and desktop

## How to Run

1. Open `index.html` in your web browser (double-click the file).
2. Or use a local server, for example:
   ```bash
   npx serve .
   ```

## Project Structure

```
fruit app/
├── index.html
├── products.html
├── about.html
├── contact.html
├── cart.html
├── css/
│   └── styles.css
└── js/
    ├── app.js        # Products data, cart logic, navigation
    ├── home.js       # Featured products on home page
    ├── products.js   # Shop page rendering and filters
    ├── cart-page.js  # Cart page rendering
    └── contact.js    # Contact form handler
```

Add your own fruit photos to the `images/` folder (see `images/README.txt` for filenames). Use clear pictures of each fruit only — the app is built to showcase your produce.

## Contact

- **Email:** fruits@fruitapp.com  
- **Tel:** 02462xxxxxx  
- **Location:** Kasoa
