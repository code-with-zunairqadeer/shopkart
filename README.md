# ShopKart — Everyday shopping, made simple.

A working mobile e-commerce web app built for the HCI and Computer Graphics Practical
lab task **"Implementing UI Design Patterns"** (GCU Lahore).

## Live demo

https://code-with-zunairqadeer.github.io/shopkart/

Open it on your phone or in a desktop browser — the app is a mobile frame (max 400px)
with a bottom navigation bar.

## What it is

ShopKart is a small online store. You can search and filter products, open a product to
see its details, create an account with a live password-strength meter, and place an
order with Cash on Delivery. Every screen is a real working interaction, not a mockup.

## UI Design Patterns implemented (6)

| Pattern | Where | What it does |
|---|---|---|
| Carousel | Home | Featured-product banners with previous/next arrows and dots |
| Accordion Menu | Categories | Category / Price / Brand filter groups that expand, collapse and filter |
| Breadcrumbs | Product details | Home › Category › Product — every level is tappable |
| Password Strength Meter | Sign-up | Updates on every keystroke: Too short / Weak / Fair / Good / Strong |
| Input Feedback | Sign-up, Checkout | Inline errors under bad fields, clear success on valid submit |
| Home Link | Sign-up | The ShopKart logo returns to Home |

No Captcha on sign-up: the lecture's Captcha use case is anonymous posting and spam,
which does not apply to creating an account.

## Products

8 products in 3 categories (Electronics, Fashion, Home), prices in Pakistani Rupees,
Cash on Delivery available, free delivery over Rs. 2,000.

## Run locally

Open `index.html` in any browser. No build step, no framework, no server needed.

## Deep links (shareable states)

The app reads the URL hash (or `?s=`) on load, so any screen state can be
linked to directly — handy for sharing a product or a screenshot:

| Link | Opens |
|---|---|
| `#product/1` | Product page (breadcrumbs) for Wireless Earbuds |
| `#product/1/cart` | Same, with the item added to the cart |
| `#categories` | Categories screen, all groups closed |
| `#categories/Electronics` | Categories with Electronics selected |
| `#search/watch` | Home filtered to “watch” |
| `#search/zzz` | Home with the “No products found” state |
| `#slide/2` | Home with carousel on slide 2 |
| `#signup/weak` | Sign-up with a Weak password typed |
| `#signup/strong` | Sign-up with a Strong password typed |
| `#signup/error` | Sign-up submitted with a bad email |
| `#signup/success` | Sign-up success screen |
| `#checkout/error` | Checkout submitted empty (inline errors) |
| `#checkout/success` | Order success screen with order number |

## Run the tests

```bash
cd test && npm install && node test.js            # 54 interaction tests
node test-deeplinks.js                              # 23 deep-link tests
```

## Files

- `index.html` — the whole app (HTML + CSS + JS in one file)
