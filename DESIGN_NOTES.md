# Buckland Analytics website: design notes

## Purpose
Five-year housing land supply (5YHLS) checks for planning agents on s78 appeals. The site is a short proof-and-contact page for cold email recipients.

## Pages
- index.html: one-line offer, three points, link to the sample.
- sample.html: example check for Rushcliffe (4 Dec 2026), condensed from the full report. Long page, uses `body.long` so the footer is not fixed.
- contact.html, login.html: plain pages. Login is a static "Client area" note, no form.
- site.css: all shared styles. Dark theme, Inter.

## Rules
- Only figures that appear in the source report. No client names, testimonials, price figures, years trading or client counts.
- No street address; location is "Manchester, UK".
- The full report PDF and workbook are not published; they are sent on request.
- Removed in Dec 2026: the old population-projection pages and data (demo.html, demo_data.json, la_boundaries.geojson).

## Deployment
GitHub Pages from master, CNAME bucklandanalytics.co.uk. No build step.
Push: `git -c http.sslBackend=schannel push origin master`
