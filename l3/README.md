# Roast & Ritual — Pour-Over Coffee Gear

A responsive one-page ecommerce storefront for a coffee-gear brand called Roast & Ritual, built with HTML, CSS, and Bootstrap 5. It features a hero banner, a six-item product grid, and a CSS-only cart drawer.

## Features

- Sticky navigation bar with brand, section links, search field, and cart button with item count
- Hero banner with headline, call-to-action button, and coffee cup illustration
- Six-item product grid with illustrations, prices, "Low stock" badge, and Add to Cart buttons
- CSS-only off-canvas cart drawer (hidden checkbox + label toggle, no JavaScript) with cart items, subtotal, and checkout button
- Dark footer with Shop/Help links and a newsletter signup form
- Reusable SVG icon sprite for product and hero illustrations
- Fully responsive layout (desktop, tablet, and mobile)

## Screenshots

### Home / Hero Section

![Screenshot 1](s1.png)

### Product Grid & Footer

![Screenshot 2](s2.png)

## Files

| File | Description |
|---|---|
| `index.html` | Main storefront markup (includes inlined Bootstrap 5.3.3) |
| `style.css` | Custom theme styles (colors, typography, cards, and cart drawer) |
| `s1.png` | Screenshot of the home/hero section |
| `s2.png` | Screenshot of the product grid and footer |

## Usage

1. Place `index.html`, `style.css`, `s1.png`, and `s2.png` all in the same folder.
2. Open `index.html` in any modern web browser.
3. Click the shopping bag icon in the navbar to open or close the cart drawer.

## Tech Stack

- HTML5
- CSS3 (Bootstrap 5.3.3 + custom styles)
- Google Fonts (Fraunces & Inter)
- No JavaScript (cart drawer is toggled with a hidden checkbox and labels)
