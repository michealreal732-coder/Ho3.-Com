# Ho3 Hair Salon — static site (HTML / CSS / JS)

A plain static build of the Ho3 Hair Salon website: no build step, no server, no database.
Upload the **contents of this folder** to a GitHub repository and turn on GitHub Pages.

## Publish on GitHub Pages

1. Create a new repository on GitHub (e.g. `ho3-hair-salon`).
2. Upload **everything inside this folder** so that `index.html` sits at the repository root
   (not inside a sub-folder). You can drag-and-drop the files in the GitHub web UI, or:
   ```
   git init
   git add .
   git commit -m "Ho3 Hair Salon static site"
   git branch -M main
   git remote add origin https://github.com/<your-user>/<your-repo>.git
   git push -u origin main
   ```
3. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   Branch: **main**, folder: **/(root)**, then **Save**.
4. After a minute the site is live at `https://<your-user>.github.io/<your-repo>/`.

The `.nojekyll` file is included so GitHub serves the files as-is.

## Editing content

- Products, services, prices, descriptions and images: `assets/js/data.js`.
- Images: `assets/img/` (replace a file with the same name to swap a photo).
- Colours, fonts and animations: `assets/css/style.css`.
- The owner-editable popup: open `admin.html` in the browser (it saves settings in that
  browser's localStorage) — or edit `DEFAULT_POPUP` in `assets/js/data.js` to change the
  default announcement for all visitors.

## Important notes

- **Serve over http(s), not `file://`.** The pages use ES modules, which browsers block when
  opened directly from disk. GitHub Pages works; to preview locally run
  `python3 -m http.server 8000` in this folder and open `http://localhost:8000/`.
- **No backend.** This static version has no accounts, no database and no server-side admin.
  The cart is stored in the visitor's browser (localStorage). Checkout and appointment
  booking save the order/booking in the browser and show a confirmation with a WhatsApp
  link — the salon receives the details when the customer messages on WhatsApp
  (0802 883 1679). The owner dashboard (`admin.html`) manages the popup and shows orders
  and bookings saved in that same browser only.
- The "Made with Teamily" badge does not exist in this build — it was added by the
  Teamily hosting platform, not by the site code.

## Files

```
index.html      Home (3D hero, featured products, services, story, testimonials)
shop.html       Shop with search, filter and sort
product.html    Product / service detail (?slug=...)
cart.html       Cart
checkout.html   Checkout form
order.html      Order confirmation (?no=...)
book.html       Appointment booking
booking.html    Booking confirmation (?ref=...)
about.html      About the salon
admin.html      Owner dashboard (popup editor, orders, bookings)
assets/css/style.css
assets/js/data.js     catalogue + popup defaults
assets/js/app.js      shared runtime (cart, header/footer, popup, reveal, tilt)
assets/js/hero3d.js   Three.js hero scene (loaded from CDN, CSS 3D fallback)
assets/img/           photos
```
