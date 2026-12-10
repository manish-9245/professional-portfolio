---
title: "CSD Buddy"
title_accent: "Buddy"
kicker: "Project · Browser Extension"
tagline: "A free browser extension that adds search, filters, sorting and a clear \"you can buy this\" label to the CSD AFD portal, so you stop paging through twelve products at a time."
description: "CSD Buddy reads every page of an AFD portal listing once and shows it as one fast, filterable table with eligibility first, CSV export, no permissions and no tracking."
role: "Solo builder"
status: "Live"
type: "Browser extension"
tags: "Browser Extension, JavaScript, Open Source"
date: "2026-12-06"
image: "/image/optimized/csdbuddy-1.webp"
gallery: "/image/optimized/csdbuddy-1.webp, /image/optimized/csdbuddy-2.webp, /image/optimized/csdbuddy-3.webp, /image/optimized/csdbuddy-4.webp"
repo: "https://github.com/manish-9245/csdbuddy"
links: "Live site|https://csdbuddy.buildwithmanish.com/; Firefox add-on|https://addons.mozilla.org/en-US/firefox/addon/csd-buddy/"
tech: "Extension|Manifest V3, content script, no permissions; Language|Vanilla JavaScript, no build step; UI|Shadow DOM; Hosting|Cloudflare (static site); Browsers|Chrome, Edge, Brave, Opera, Firefox"
application_category: "BrowserApplication"
operating_system: "Chrome, Edge, Brave, Opera, Firefox"
---
The AFD portal shows twelve products per page, and whether you are allowed to buy an item is hidden behind a hover message. Finding your options means paging through every result and hovering over each card. CSD Buddy is an unofficial extension that does that work once and gives you a table you can search, filter and sort.

## What it does

- **Eligibility first.** The default view shows only what you can buy. Switch to Above limit or All, and hover to see the portal's own reason for an item you cannot buy.
- **Search the way you think.** Type `nexon amt` and every word has to match name, SKU or category, with the matches highlighted.
- **Filters worked out from the data.** Category, brand, keywords found in product names and price ranges come from the products on the page, so nothing is hard-coded to cars and it works for bikes and appliances too. Counts update live, and every filter is a removable chip.
- **Sort and export.** Sort by price or name and export the exact view you are looking at as CSV.
- **Remembers you.** Filters and sort stay between visits, with light and dark themes and keyboard shortcuts.

## How it works

A content script runs on portal pages that contain a product list. When you open it, it reads the last page number from the pagination and fetches every page of the same listing, four in parallel with one retry, then caches the result in your browser for 12 hours. Each product card is parsed for name, price, SKU, link, category and eligibility. A product counts as buyable when its card has no `.eligible-msg` notice, which is the portal's own marker for items above your ceiling limit.

Brand is the first word of the name, and keywords are words that appear in at least three product names but fewer than 60% of them, so they actually split the list. The whole interface renders inside a Shadow DOM, so the portal's styles cannot affect it and it cannot affect the portal.

## Meet Tagi

The logo is a price tag whose tick is a smile, and it reacts to what you are doing. It blinks and follows your cursor when idle, rocks while reading the portal, hops when it finds products, and frowns when a filter matches nothing. It stops moving when your system asks for reduced motion.

## Privacy

Nothing leaves your browser. The extension makes requests only to `afd.csdindia.gov.in`, using your existing logged-in session, and it requests no extension permissions. There are no accounts, analytics or third-party servers, and it never places orders or fills in forms. This is an independent project and is not made or endorsed by the Canteen Stores Department or the Government of India.

## Known limits

It depends on the portal's page structure, so a markup change may need an update. Brand and keywords are heuristics, and eligibility is whatever the portal tells your logged-in account. It reads listings only, not individual product pages. Chrome has no free one-click store, so it ships as a download you load once through Developer mode. Install steps are on the [CSD Buddy site](https://csdbuddy.buildwithmanish.com/), and the code is MIT licensed on [GitHub](https://github.com/manish-9245/csdbuddy).
