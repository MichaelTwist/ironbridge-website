# IronBridge Applied Solutions website

Prototype website for IronBridge Applied Solutions Limited. Static HTML and CSS, no build step, so it can be opened locally or deployed to Vercel as-is (framework preset: Other).

## Brand rules
- Logo files in `assets/` are exact copies of the master SVGs (05 Brand/01 Logo/Vector). Never edit, redraw, recolour or retype them.
- Light logo on light backgrounds, dark logo on Deep Navy. Minimum 240 px wide, at least half an X of clear space.
- Text font: Montserrat (headings 600, body 400), self-hosted in `assets/fonts` (SIL Open Font Licence) so no visitor data goes to Google.
- Strapline: "Artificial intelligence. Real common sense." with both full stops.
- No favicon yet (placeholder in `index.html`).

## Content
Copy comes from the marketing workstream: `06 Marketing and sales/01 Website content/IronBridge website copy v0.1.md` in the project files. Audience: all businesses, smaller businesses first. Client wording says "trial", never "pilot". No prices until the service ladder is approved.

## Enquiry form
Posts to the CRM's Supabase function `submit_enquiry` (see `assets/config.js`). Enquiries land in the CRM enquiry inbox.

## Status
Draft wording for review; the About section and privacy notice have items for Mike to confirm.
