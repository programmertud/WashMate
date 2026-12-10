# Website Structure: WashMate

## 1. Folder Organization
```text
WashMate/
├── index.html                  # Homepage (Hero, Promo, Benefits, Services Overview, Care Tips, FAQ)
├── pages/
│   ├── about.html              # Business Background, Mission, Vision, Objectives, Target Customers
│   ├── services.html           # 6 Detailed Laundry Service Cards
│   ├── pricing.html            # 4 Pricing Packages, Delivery Fees, Add-ons, Special Offers
│   ├── how-it-works.html       # 6-Step Process Timeline & Service Blueprint Table
│   ├── why-choose-us.html      # 8 Competitive Advantages & SERVQUAL 5 Dimensions
│   ├── gallery.html            # CSS Grid Gallery across 6 Service Categories
│   ├── booking.html            # Sample Laundry Reservation Form (HTML5 Validation + Demo Notice)
│   ├── tracking.html           # Simulated Order Tracking Timeline (WM-2026-001)
│   ├── testimonials.html       # Fictional Customer Testimonials & Sample Feedback Form
│   └── contact.html            # Fictional Contact Info, Sample Inquiry Form & Full FAQ
├── css/
│   ├── style.css               # Design Tokens (:root), Reset, Typography, Grid, Header, Footer
│   ├── components.css          # Buttons, Cards, Badges, Timelines, Forms, Tables, Accordions
│   └── responsive.css          # Media Queries & CSS-Only Mobile Hamburger Navigation
├── assets/
│   ├── images/                 # Logo, Hero Image, Service Images, Gallery, Icons, Backgrounds
│   └── fonts/                  # Local font asset directory (Poppins & Nunito loaded via CSS)
├── documentation/              # Service Management Academic Documentation
└── README.md                   # Project Setup, Customization & Overview
```

## 2. Website Navigation Structure
Every page shares a consistent sticky header featuring:
- **Brand Logo & Tagline:** Links back to `index.html`.
- **Primary Links:** Home, About Us, Services, Pricing, How It Works, Gallery, Booking, Track Order, Contact Us.
- **Primary CTA Button:** "Book a Pickup" linking directly to `pages/booking.html`.
- **Mobile Navigation:** Implemented using a pure CSS checkbox hack (`.nav-toggle:checked ~ .nav-menu`) with zero JavaScript.
- **Footer Links:** Quick access to all pages including `why-choose-us.html` and `testimonials.html`, plus fictional contact details.

## 3. System Features (HTML5 & CSS3 Only)
- **CSS-Only Responsive Menu:** Hamburger drawer on screens `<= 960px`.
- **CSS-Only FAQ Accordion:** Native HTML5 `<details>` and `<summary>` elements styled with CSS.
- **CSS-Only Form Confirmation Banners:** Uses `:target` pseudo-class (`#demo-confirmation:target`) to display a clear academic demonstration notice upon valid form submission.
- **Simulated Order Tracker:** Highlights the active processing stage (`Washing and Drying`) using semantic classes (`.tracking-step--done`, `.tracking-step--active`, `.tracking-step--pending`).
