# COSMISTE — Fashion Shopping PWA

A responsive, front-end fashion shopping demo built with HTML, CSS and vanilla JavaScript.

## Run locally
1. Extract the ZIP.
2. Open the folder in VS Code.
3. Start a local static server (for example, VS Code Live Server) or run `npx serve .`.
4. Visit the local URL shown by the server.

Service workers do not work from `file://`; use localhost or HTTPS.

## GitHub Pages
1. Create a GitHub repository named `cosmiste` (or any name).
2. Upload **all files and folders** from this project to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site.
6. Open the published HTTPS URL in Chrome on Android. Use the browser menu → **Install app** / **Add to Home screen**.

The manifest, icon and service-worker paths are relative, so the project works when published under a GitHub Pages repository subpath.

## Demo limitations — please read
- This is a front-end prototype. Login/signup records, profile, cart, wishlist, coupons and demo orders are stored in the current browser's localStorage. They are not secure authentication and do not sync between devices.
- Checkout is simulated. No real payment is processed and no real order is sent to a retailer.
- Product catalogue, prices, ratings and availability are illustrative.
- Fashion photos and individual brand marks are loaded from Unsplash and Simple Icons. The service worker attempts to cache images after they load while online; the first image load requires internet. They are not bundled as local photo files in this ZIP.
- The uploaded COSMISTE wordmark and spin-wheel promotional reference are included locally. The wheel is recreated as an interactive CSS wheel inspired by the red/white/gold wheel visible in the reference image; it is not a pixel-exact extraction of the wheel from the full promotional scene.
- Discount wheel is a free demo coupon interaction; it does not use money, points or purchases.

## Files
- `index.html` — app shell and authentication screen
- `style.css` — responsive design and themes
- `script.js` — app state and interactions
- `manifest.json` — install metadata and icon declarations
- `service-worker.js` — shell and runtime image caching
- `offline.html` — simple offline information page
- `assets/` — supplied logo/reference and generated icons

## Branding
The supplied logo is used in the sign-in screen and app shell. The app icons are generated from the supplied COSMISTE wordmark.
