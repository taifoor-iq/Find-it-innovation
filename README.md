# FindIt — Campus Lost & Found

FindIt is a responsive, front-end prototype for a campus lost-and-found platform. It gives students one organized place to report missing belongings, browse found items, search by keyword and category, and submit claim requests.

## Assignment

**Course:** Innovation & Entrepreneurship  
**Assignment:** 1 — Innovation Pitch Landing Page  
**Project concept:** FindIt — Campus Lost & Found

## Features

- Responsive home page with startup pitch and clear calls to action.
- Separate Lost Items and Found Items views.
- Keyword search, category filters and date sorting.
- Report Lost / Report Found form with required-field and email validation.
- Item detail modal and claim request form for found items.
- My Reports dashboard with personal report and claim counts.
- CSV export of reports submitted in the current browser.
- How It Works page with a three-step user journey.
- Investor pitch section containing How / Why / What, the 3-I model, innovation-type tabs, founder profile, revenue model and waitlist form.
- Browser LocalStorage for demo persistence.
- Mobile navigation and responsive layouts for phones, tablets and laptops.

## Technology

- HTML5
- CSS3 (responsive media queries)
- Vanilla JavaScript
- Browser LocalStorage (no backend)
- Google Fonts (DM Sans and Manrope; system fallback is provided)

## Run locally

1. Download or clone this repository.
2. Open the project folder.
3. Double-click `index.html`, or use VS Code Live Server.
4. No package installation or build step is required.

## Deploy with GitHub Pages

1. Create a GitHub repository and upload `index.html`, `styles.css`, `app.js` and this README.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. Wait for GitHub Pages to publish the site. Copy the generated live URL for submission.

## Demo data and testing

The app includes sample lost/found listings so the interface is populated on first launch. To test:
1. Open **Report an item** and submit a Lost or Found report.
2. Open **My reports** to see the saved report.
3. Open **Found items**, select a card and submit a claim request.
4. Return to **My reports** to see your claim request.
5. Test keyword search, category filters, sorting and CSV export.
6. Join the waitlist from **About** and verify the displayed count.

## Important prototype limitation

This is a **front-end assignment prototype**, not a production multi-user service. Reports, claim requests and waitlist entries are stored in the browser's LocalStorage on the device that created them. They are not uploaded to a central database and are not visible to other users or devices. A real university deployment would need a secure backend, authentication, staff moderation and a verified handover process.

The 30% reduction in time spent locating lost items is a **proposed pilot target**, not a measured result. It should be evaluated through a baseline and follow-up student survey during a campus pilot.

## Innovation classification

FindIt is positioned as **architectural innovation**: it recombines familiar elements (item reporting, searchable listings and claim requests) into a coordinated service for a defined campus community.

## Suggested 2-minute demo flow

- 0:00–0:15 — Introduce the campus problem and FindIt promise.
- 0:15–0:35 — Show the home page, categories and recent reports.
- 0:35–0:55 — Demonstrate search and category filters.
- 0:55–1:15 — Submit a lost/found report and show My Reports.
- 1:15–1:30 — Open a found item and submit a claim request.
- 1:30–1:50 — Show the How It Works and investor pitch sections.
- 1:50–2:00 — Finish with the revenue model and waitlist.
