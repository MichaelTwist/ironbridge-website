# IronBridge Applied Solutions website

## Branches
- `main`: the **holding page** (coming soon). Vercel deploys this to production and the company domain.
- `full-site`: the full website, still in progress. Vercel builds it as a protected preview, not public. At launch, merge `full-site` into `main`.

Both are static HTML and CSS with no build step (Vercel framework preset: Other).

## Brand rules
- Logo files in `assets/` are exact copies of the master SVGs (05 Brand/01 Logo/Vector). Never edit, redraw, recolour or retype them. Dark logo on Deep Navy, at least 240 px wide.
- Montserrat, self-hosted in `assets/fonts` (SIL Open Font Licence).
- Strapline: "Artificial intelligence. Real common sense." with both full stops.
- No favicon yet (placeholder).

## Sign-up form
Posts to the CRM's Supabase function `submit_enquiry` (`assets/config.js`). Sign-ups land in the CRM enquiry inbox, marked as holding page sign-ups.
