Berrywell

Berrywell is a single-page, responsive product showcase for a fictional smoothie-bowl brand. The page presents a full-screen product hero with bold typography, a colorful background, and bowl photography. Its design matches the Berry Bowl / Ruby screen shown in the project reference.

## Features

- Five flavor slides with coordinated color themes: raspberry açai, peach mango, ube taro, matcha kiwi, and blue spirulina.
- Animated transitions between products, with automatic rotation and navigation by pointer swipe/drag or mouse wheel.
- Responsive layouts and support for the system's reduced-motion preference.
- A quantity selector that ranges from 1 to 9.
- Locally bundled fonts and image assets for the type and some bowl flavors.

## Run locally

This is a static website. It has no package manager, build step, or server-side application. Open `index.html` in a modern browser, or serve the project directory with any static web server. For example, if Python is installed:

```sh
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Project files

- `index.html` — page markup, styles, product data, and interaction code.
- `fonts/` — the League Gothic, Manrope, and Kaushan Script web fonts used by the page.
- `images/matcha-bowl.png` and `images/blue-bowl.png` — locally stored product imagery.

The raspberry, peach, and ube bowl imagery is loaded from an external image sprite sheet configured in `index.html`. Viewing those slides requires an internet connection and access to that image host.

## Current scope

This project is a visual front-end prototype. The navigation links are placeholders, and the account, basket, and “Buy Now” controls are not connected to a store, checkout, or backend. The quantity selector and product carousel work in the browser.
