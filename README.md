# PlayBox Rental

A complete, responsive rental website for **PlayBox Rental** — a portable PlayStation rental service in Makassar, Indonesia. The project includes a public marketing site, a working booking flow, and a full admin dashboard, all built with plain HTML, CSS, and JavaScript.

No frameworks, no npm, no build step. Open `index.html` or deploy the folder as a static site.

---

## Demo

- **Public website:** `index.html`
- **Admin dashboard:** `admin.html`
- **Admin username:** `admin`
- **Admin password:** `playbox123`

All booking, product, customer, article, and settings data is stored in the browser's `localStorage`. The admin login is a demonstration only and is **not production-secure** — see [Security notes](#security-notes).

> Contact details, packages, games, prices, and testimonials are demonstration content. Replace them through **Admin → Settings** and **Admin → Products** before using the site for a real business. The sample testimonials are clearly labelled on the website and are not verified customer reviews.

---

## Features

### Public website

- Sticky, responsive navigation with a mobile drawer
- Hero section with product imagery, price, and rental highlights
- Rental package cards with availability status, package contents, games, and booking CTA
- Four-step “How it works” section
- About section with lifestyle imagery and feature checklist
- “Why PlayBox” feature grid
- PlayBox Journal (microblog) with article detail modals
- Customer testimonials, clearly marked as sample content
- FAQ accordion with editable answers
- Contact section and footer with WhatsApp, Instagram, email, address, and hours
- Floating WhatsApp button
- Scroll reveal animations, hover states, and `prefers-reduced-motion` support
- Semantic HTML, keyboard-accessible modals, focus management, and visible focus states

### Booking system

- Select a rental package
- Pick a start date and time
- Automatic 24-hour rental window and return time
- Live availability check with overlap prevention
- Customer name, WhatsApp, optional email
- Pickup or delivery, with a delivery address field
- Booking summary with package, dates, delivery method, and total
- Booking request stored as **pending**
- Confirmation screen with booking code
- Prefilled WhatsApp message containing the full rental summary
- Double-booking protection across pending, confirmed, and active rentals

### Admin dashboard

- **Overview:** product counts, availability, bookings, pending requests, completed rentals, estimated revenue, 7-day revenue chart, recent bookings, and activity feed
- **Products:** add, edit, and delete rental packages; upload or link images; manage prices, contents, games, duration, featured status, and availability
- **Bookings:** search and filter; view customer details; confirm, reject, start, complete, cancel, or reopen rentals; edit dates, price, payment method, and customer information; delete bookings
- **Customers:** automatic customer records from bookings; add, edit, delete, search; booking count and spend
- **Availability:** 14-day calendar per product; manual status controls; booked days block online requests
- **Microblog:** create, edit, publish, unpublish, and delete articles with cover images
- **Transactions:** completed and active rental history, revenue summary, and CSV export
- **Settings:** business profile, WhatsApp and Instagram links, address, hours, default pricing, rental duration, admin credentials, FAQ editor, and demo data reset

---

## Technology

- HTML5
- CSS3 (custom properties, grid, flexbox, animations)
- Vanilla JavaScript (ES6+)
- [Google Fonts](https://fonts.googleapis.com) for Poppins and Inter, with system-font fallbacks
- Browser `localStorage` for demonstration data
- Generated product and lifestyle imagery (WebP), stored locally in `assets/images/`

Three.js is intentionally not used. The visual effects are lightweight CSS transitions and animations, which keeps the site fast and avoids a WebGL dependency. All motion respects `prefers-reduced-motion`.

---

## Project structure

```text
playbox-rental/
├── index.html              # Public website
├── admin.html              # Admin dashboard and demo login
├── css/
│   └── style.css           # Design system, public site, and admin styles
├── js/
│   ├── booking.js          # Shared data layer, seed data, availability engine
│   ├── main.js             # Public website rendering and booking flow
│   └── admin.js            # Admin authentication, routing, and CRUD
├── assets/
│   └── images/
│       ├── favicon.svg
│       ├── hero-product.webp
│       ├── product-main.webp
│       ├── product-duo.webp
│       ├── lifestyle.webp
│       ├── blog-tips.webp
│       ├── blog-news.webp
│       └── og-image.jpg
├── README.md
├── vercel.json
├── netlify.toml
├── robots.txt
└── .nojekyll
```

---

## Run locally

The site is fully static. Any local web server works.

### Python

```bash
cd playbox-rental
python3 -m http.server 8080
```

Open <http://localhost:8080>.

### Node.js

```bash
npx serve playbox-rental
```

You can also open `index.html` directly in a browser. A local server is recommended so that browser storage and relative asset paths behave the same as production.

---

## Deployment

The ZIP is ready to extract and push to a GitHub repository. No build command is required.

### GitHub Pages

1. Create a new GitHub repository (for example `playbox-rental`).
2. Extract the ZIP and copy **all files**, including `.nojekyll`, into the repository root.
3. Commit and push to the `main` branch.
4. In GitHub, open **Settings → Pages**.
5. Set **Source** to **Deploy from a branch**, choose `main`, and select `/ (root)`.
6. Save. GitHub will publish the site at `https://<username>.github.io/<repository>/`.

`.nojekyll` is included so GitHub Pages serves the files as-is.

### Vercel

1. Push the project to GitHub, GitLab, or Bitbucket.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Vercel detects a static project. Leave **Framework Preset** as **Other** and do not add a build command.
4. Set the output directory to `.` if it is not detected automatically.
5. Deploy.

`vercel.json` is included with clean URLs enabled.

### Netlify

**Option A — drag and drop**

1. Extract the ZIP.
2. Open Netlify and drag the `playbox-rental` folder into the deploy area.

**Option B — Git**

1. Push the project to a Git provider.
2. In Netlify, choose **Add new site → Import an existing project**.
3. Select the repository.
4. Leave the build command empty and set the publish directory to `.`.
5. Deploy.

`netlify.toml` is included with the publish directory and security headers.

---

## Configuration

### Business details, contact links, and FAQs

Open `admin.html`, sign in with the demo credentials, and go to **Settings**.

Editable fields include:

- Business name and tagline
- WhatsApp number and display format
- Instagram URL and handle
- Email address
- Operating hours
- Studio address and location label
- Default rental price and rental duration
- Admin username and password
- FAQ questions and answers

Changes are saved to `localStorage` and are reflected on the public website immediately.

### Products and packages

Go to **Products** in the admin dashboard to:

- Add or remove rental packages
- Change names, taglines, descriptions, and prices
- Edit the package contents list and game collection
- Upload a product image (resized and stored in the browser) or paste an image URL
- Set manual availability: Available, Rented, or Maintenance
- Feature a package on the homepage

> Uploaded images are stored as data URLs in `localStorage`. Keep uploads small; very large images can exceed the browser storage quota.

### Seed data

The initial products, bookings, customers, articles, and FAQs live in `js/booking.js` inside the `seed()` function. Edit those values to change the default demonstration data for every new visitor. Existing visitors keep their own `localStorage` copy until they reset it.

To restore the original demo data, use **Admin → Settings → Reset demo data**.

### Design tokens

Colors, fonts, radii, and shadows are defined at the top of `css/style.css`:

```css
:root {
  --navy-900: #101827;
  --navy-800: #19263A;
  --blue: #3478F6;
  --blue-300: #8CC8FF;
  --font-head: 'Poppins', ...;
  --font-body: 'Inter', ...;
}
```

---

## Booking and availability logic

- Every rental lasts 24 hours by default. The duration is configurable per product and in Settings.
- A new booking is blocked when its `[start, end)` window overlaps any **pending**, **confirmed**, or **active** booking for the same product.
- A product manually set to **Rented** or **Maintenance** blocks all new online bookings until an admin changes it.
- The availability calendar in the admin dashboard shows the next 14 days. Booked days are marked per product.
- Completing a rental records the return time. Starting a rental records the start time.
- The dashboard revenue estimate includes completed and active rentals.

---

## Security notes

This project is a **front-end demonstration**:

- The admin login checks credentials stored in `localStorage` and uses `sessionStorage` for the session flag. Anyone with browser access can inspect or change them.
- All data is stored in the visitor's browser. It is not shared between devices or browsers, and clearing site data removes it.
- There is no server, database, payment processing, or real authentication.
- Do not reuse a real password in the demo settings.

For production, replace the demo layer with:

- A server-side API and database
- Secure password hashing and session management (or an auth provider)
- HTTPS
- Server-side booking validation and availability locking
- A real payment or deposit flow
- Rate limiting and spam protection on booking requests
- Privacy policy and terms for customer data

---

## Browser support

Current versions of Chrome, Edge, Firefox, and Safari are supported. The site uses CSS grid, custom properties, `localStorage`, `IntersectionObserver`, and native `<details>` elements. Google Fonts load from a CDN; if unavailable, the layout falls back to system fonts.

---

## Testing checklist

- [ ] Home page renders on desktop, tablet, and mobile
- [ ] Mobile navigation opens and closes
- [ ] Package cards show current availability
- [ ] Booking form calculates the return time
- [ ] Overlapping dates are rejected with a clear message
- [ ] A successful booking shows a code and a prefilled WhatsApp link
- [ ] Admin login works with the demo credentials
- [ ] Products, bookings, customers, articles, and FAQs can be created, edited, and deleted
- [ ] Availability calendar reflects bookings and manual status
- [ ] Transactions export as CSV
- [ ] Reset demo data restores the original state
- [ ] Animations are disabled when `prefers-reduced-motion` is enabled
- [ ] All images load with relative paths on GitHub Pages, Vercel, and Netlify

---

## Credits

- Product, lifestyle, and journal imagery: generated for this demonstration project.
- Fonts: Poppins and Inter via Google Fonts (SIL Open Font License).
- Icons: inline SVG, no icon library dependency.

PlayBox Rental is a demonstration brand. Replace the placeholder business details, packages, prices, and policies before any commercial use.
