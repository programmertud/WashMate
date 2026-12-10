# WashMate – Laundry Pickup and Delivery Reservation System

**Tagline:** *Fresh Clothes. Less Hassle.*

WashMate is a complete, responsive, multi-page front-end website created for an academic **Service Management Final Project**. It demonstrates an online laundry pickup and delivery reservation platform built strictly with **HTML5 and CSS3 only** (no JavaScript, no CSS frameworks, and no backend services).

---

## Technologies Used
- **HTML5:** Semantic elements (`header`, `nav`, `main`, `section`, `article`, `fieldset`, `details`, `summary`, `footer`) and native form validation attributes.
- **CSS3:** Custom properties (`:root` design tokens), CSS Grid, CSS Flexbox, smooth transitions, `:target` demonstration banners, checkbox-based mobile navigation, and responsive media queries.

---

## Folder Structure
```text
WashMate/
├── index.html
├── pages/
│   ├── about.html
│   ├── services.html
│   ├── pricing.html
│   ├── how-it-works.html
│   ├── why-choose-us.html
│   ├── gallery.html
│   ├── booking.html
│   ├── tracking.html
│   ├── testimonials.html
│   └── contact.html
├── css/
│   ├── style.css
│   ├── components.css
│   └── responsive.css
├── assets/
│   ├── images/
│   │   ├── logo.png
│   │   ├── hero-laundry.jpg
│   │   ├── laundry-service-1.jpg
│   │   ├── laundry-service-2.jpg
│   │   ├── laundry-service-3.jpg
│   │   ├── laundry-gallery/
│   │   ├── icons/
│   │   └── backgrounds/
│   └── fonts/
├── documentation/
│   ├── project-overview.md
│   ├── service-management-plan.md
│   ├── service-blueprint.md
│   └── website-structure.md
└── README.md
```

---

## How to Open and Run Locally
1. Download or extract the `WashMate` folder to your computer.
2. Open `WashMate/index.html` directly in any modern web browser (Chrome, Edge, Firefox, or Safari).
3. Use the navigation bar and footer links to explore all 11 pages. No local server or build step is required.

---

## How to Replace Images
All images are stored in `WashMate/assets/images/`:
- **Logo:** Replace `assets/images/logo.png`.
- **Homepage Hero:** Replace `assets/images/hero-laundry.jpg`.
- **Service Photos:** Replace `laundry-service-1.jpg`, `laundry-service-2.jpg`, and `laundry-service-3.jpg`.
- **Gallery Photos:** Replace any of the 6 files inside `assets/images/laundry-gallery/`.

If you use different filenames, update the corresponding `<img src="...">` attribute in the HTML files.

---

## How to Customize Colors and Content
- **Brand Colors & Fonts:** Open `WashMate/css/style.css` and edit the CSS custom properties inside `:root` (`--color-mint`, `--color-teal`, `--color-powder-blue`, `--color-cream`, `--color-coral`, `--color-yellow`, `--color-charcoal`).
- **Prices & Text:** Edit the HTML files directly to update package rates (currently illustrative ₱ amounts), business hours, or fictional contact information.

---

## Academic Simulation Notice
Because JavaScript, databases, and backend processors are prohibited for this project:
- The **Booking**, **Feedback**, and **Contact** forms use HTML5 validation and a CSS `:target` banner to simulate submission without transmitting or storing real data.
- The **Track Order** page (`WM-2026-001`) displays a static, illustrative order progress timeline.
- All **Testimonials**, **Special Offers**, and **Contact Details** are fictional.
