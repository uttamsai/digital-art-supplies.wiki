# Mobile Ready Demo

Digital Art Supplies is responsive via Bootstrap 5's grid and navbar components, verified using Chrome/Opera DevTools' device toolbar (Ctrl+Shift+M).

## Desktop (≥992px)

<img width="1244" height="632" alt="01-desktop-home" src="https://github.com/user-attachments/assets/8caf4533-aaef-415b-b147-c341f14df5a6" />

Full navbar, hero banner, and a 4-column product grid on Home/Shop.

<img width="1241" height="632" alt="02-desktop-shop" src="https://github.com/user-attachments/assets/ccd0a1cd-eeb1-478a-861d-9cb8d9aa2585" />

## Mobile (<992px)

The navbar uses Bootstrap's `navbar-expand-lg` class, which collapses the nav links into a hamburger toggle below the `lg` breakpoint.

<img width="1240" height="623" alt="03-mobile-nav-collapsed" src="https://github.com/user-attachments/assets/ddfc0232-ee2b-47c5-b8c1-9d6b25331bc8" />

Tapping the hamburger expands a vertical nav menu (Bootstrap's `Collapse` component):

<img width="305" height="581" alt="04-mobile-nav-expanded-shop" src="https://github.com/user-attachments/assets/b1d1a614-2db6-4cb1-afd6-3ab9f3cb985c" />

The product grid uses Bootstrap's responsive `row-cols-*` classes (`row-cols-1 row-cols-md-2 row-cols-lg-4`), so it reflows from 4 columns down to a single column as the viewport narrows — visible in the screenshot above.

## How it works

- `src/components/NavBar.jsx` — `navbar navbar-expand-lg` + a `navbar-toggler` button wired to Bootstrap's `Collapse` behavior; also auto-closes the expanded menu when a nav link is tapped.
- `src/components/ProductList.jsx` — renders the grid with responsive `row-cols-*` classes so card count per row scales with viewport width.
- No custom media queries were needed for the core layout — Bootstrap's grid breakpoints handle it; `src/styles/index.css` only adds cosmetic tweaks on top.