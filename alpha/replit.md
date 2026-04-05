# ALPHA Ontario Construction Website

## Overview
A modern, professional multi-page website for ALPHA Ontario Construction — a building and structure restoration company with 14+ years of experience in Ontario.

## Pages
- `index.html` — Home page with hero, services preview, about section, gallery, CTA
- `services.html` — Detailed services (5 services with images and bullet points)
- `projects.html` — Portfolio/gallery of 18 real project photos
- `about.html` — Company story, values, stats, and why choose us
- `contact.html` — Contact form with emergency CTA and business info
- `invoice.html` — Interactive invoice/billing form with auto-calculations

## Structure
```
/
├── index.html
├── services.html
├── projects.html
├── about.html
├── contact.html
├── invoice.html
├── server.py          # Python HTTP server on port 5000
├── css/style.css      # All styles (responsive, custom properties)
├── js/main.js         # Navbar, lightbox, form, invoice calculator
├── images/            # 29 real project photos + hero background
└── work/              # Original uploaded WhatsApp images
```

## Design
- Colors: Red (#E53935), Navy (#1E2A38), White
- Font: Segoe UI system font
- Fully responsive (mobile + desktop)
- Sticky navbar, mobile call button, lightbox gallery, scroll animations

## Server
- Python `http.server` on port 5000
- Workflow: "Serve static" → `python3 server.py`

## Contact Info
- Phone: (437) 60 30 48
- Email: info@alphaontarioconstruction.ca
