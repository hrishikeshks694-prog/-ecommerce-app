# ShopEase — E-Commerce Web App (GitHub Pages Edition)

A fully working online store — product catalog, cart, checkout, order tracking, login with Admin/User roles — that runs **entirely on GitHub, with no other service needed.**

**How it works:** instead of a server + database, this version uses the browser's own storage (`localStorage`) as the "database." All the same features work (browse, add to cart, checkout, place orders, admin can manage products/orders) — the only difference from a real backend is that data is saved per-browser, not shared across different visitors/devices.

## Go Live — 2 Steps

### 1. Push to GitHub
Unzip this project, then in that folder run:
```bash
git init
git add .
git commit -m "ShopEase e-commerce app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ecommerce-app.git
git push -u origin main
```

### 2. Turn on GitHub Pages
1. On GitHub, open your repo → **Settings** → **Pages** (left sidebar).
2. Under "Build and deployment" → Source: **Deploy from a branch**.
3. Branch: **main**, folder: **/ (root)** → **Save**.
4. Wait ~1 minute. GitHub will show your live link at the top of that page:
   `https://YOUR_USERNAME.github.io/ecommerce-app/`

That's it — open that link and your store is live for anyone to visit.

## Using the app
- Click **Register** to create an account. The **first account created becomes Admin** automatically.
- As Admin, go to the **Admin** tab to add products, edit stock, delete products, and update order statuses.
- As any user, browse products, add to cart, check out, and track orders under **My Orders**.

## Important limitation (read this)
Because there's no real server or shared database, **each visitor's browser has its own separate data.** If you register as Admin on your laptop, someone visiting the same link on their phone won't see your products or orders — they'll get their own fresh copy of the demo store. This is great for demos, learning, and showing off the UI/UX and feature set, but it is **not** how a real production store would share data between users.

If later you want real shared data (one product catalog and order list everyone sees), that requires a real backend + database — happy to set that up when you're ready.

## Project structure
```
ecommerce-static/
├── index.html        # Product catalog
├── login.html / register.html
├── cart.html / checkout.html
├── orders.html        # Order tracking (per user)
├── admin.html          # Admin: manage products & orders
├── css/style.css
└── js/
    ├── db.js          # "Database" — localStorage-based products/users/orders
    └── app.js         # Cart logic + navbar rendering
```
