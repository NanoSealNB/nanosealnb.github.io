# NanoSeal NB GitHub Pages landing

Public landing: https://nanosealnb.github.io/

## What’s included
- Updated branding: official NanoSeal NB logo + navy/orange palette
- Primary button: **Request a quote** links to https://nanosealnb.ca/contact/
- Contact section heading is **Contact** (removed internal markers)
- Added **Areas served** section immediately after "What we do" and before "Why" with a Leaflet map + full community list (Fredericton/Moncton/Saint John bolded)
- Added SEO metadata (meta tags, Open Graph/Twitter cards, canonical) + LocalBusiness JSON-LD
- Blog at `/blog/` with 12 paraphrased posts based on GoNano articles and a banner image stating **Proud to be GoNano partners**

## Implementation notes
- Leaflet + OpenStreetMap tiles are loaded from CDNs (no build step)
- Keep `Request a quote` and `Contact` sections pointing to nanosealnb.ca for conversions.
