# woodford-construction

Sample website for **Woodford Construction & Excavating Co.**, a family-owned general contractor in Whitehall / Columbus, Ohio.

Live URL (planned): https://woodford-construction.apps.airoxlab.com/

## Business

- Name: Woodford Construction & Excavating Co. (Ohio LLC: The Woodford Construction & Excavating Co. Ltd)
- Owner / permit applicant: Anthony L. Woodford
- Phone: (614) 206-3842 (listed as mobile on Facebook): `tel:+16142063842` / `sms:+16142063842`
- Office: 4270 E Main St #202, Whitehall, OH 43213 (family office building, shared with Woodford Contemporary Real Estate)
- Hours: Mon–Fri 8 AM–6 PM, closed Sat & Sun (Google Business Profile)
- Facebook: https://www.facebook.com/woodfordconstruction/
- Old website woodfordconstructioncolumbus.com no longer resolves.

## Sources

- Google Business Profile (name, address, phone, hours)
- Facebook page (description, "Mobile" phone label)
- City of Columbus Building & Zoning Services building-permit open data (services and permit figures, retrieved 2026-12-11): https://opendata.columbus.gov/
- OpenCorporates (legal entity)
- Photos: two Unsplash stock images (Troy Mortier, Toolmash Expo), credited in the footer. No photos of their own were found online.

Full research notes, with a source for each fact and the open questions, are in `FACTS.md`. It is git-ignored.

## Files

- `index.html`: a single self-contained page (inline CSS and JS, Google Fonts)
- `img/`: WebP images, plus `og.jpg` for link previews

## Deploy

Static site with no build step. Serve the folder as-is (GitHub Pages from `main` / root, or the airoxlab apps host) at `woodford-construction.apps.airoxlab.com`. The canonical and Open Graph URLs already point there. The estimate form opens the visitor's texting app (`sms:`); there is no server-side form handling. Sendra tracking is included (`smb.airoxlab.com/api/t/script`).
