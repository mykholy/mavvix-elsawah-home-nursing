# Khaled Elsawah Home Nursing — V3
Production-oriented bilingual React/Next.js App Router, Node 22.13+ SQLite, Lucide icons and CMS. Scope: Dakahlia only, home nursing requests (not an emergency or medical record system).

## Local startup
```bash
npm install
npm run password
npm test
npm run dev
```
Routes: /ar, /en, /ar/admin, /en/admin. No default admin password. Set a unique password of at least 14 characters, in a private terminal. The password prompt is visible. Use a fresh V3 data directory; the schema differs from V2. Never commit SQLite, media uploads, .env or secrets.

## Production
Set SITE_URL to the actual HTTPS origin (no trailing slash), DATA_DIR to an absolute persistent directory outside the repo, SECURE_COOKIE=1, NODE_ENV=production. Keep these environment variables consistent across password, build and start processes. Run npm install, npm test, npm run build, npm start. Use a single persistent Node process behind HTTPS; do not deploy to ephemeral serverless storage. Without SITE_URL the public pages are noindex. No account is preconfigured and no fake booking data is seeded. Reverse proxy must set trusted X-Forwarded-For and enforce request size/rate limits. Back up the data directory and test restore before launch.

## What is included
- Bilingual RTL/LTR top bar, sticky navigation, 3 slides, 9 reorderable home sections, seven service detail routes, plans, searchable coverage, FAQ, articles and generic custom pages, contact, mobile call/booking bar and WhatsApp.
- Three-step request with service, duration, district, preferred date/time, contact, address and consent. Reference number plus phone verification for status tracking; not automatic confirmation.
- Admin: 16 modules, real request counts/search/filter/status/delete, media upload, bilingual CRUD for content collections, section order/visibility, custom pages, branding/contact, website copy and SEO, work days/windows, audit log, revision conflict protection.
- SSR page metadata, canonical/hreflang, sitemap, robots, OpenGraph, local structured data. Service/area availability and quote confirmed by operator.
- Password scrypt, hashed sessions, HttpOnly cookies, origin checks, request validation, rate limits, protected mutations and basic upload signature validation.

## Known limitations and delivery gates
This is a new V3 implementation using V2's supplied business content, not a byte-for-byte upload of the V2 ZIP. The original raster assets were not transferred by the text-only repository workflow; the included vector branding and illustrations are functional visual assets, not verified staff photos. Upload rights-approved images through CMS and select them for slides/services. Confirm logo, actual team qualifications, prices, service coverage (district list is proposed), phone/WhatsApp, legal privacy and retention policies with the operator. Articles are organizational guidance and need operator approval; no clinical claims or fake testimonials. Some interface labels, navigation structure, process steps and layouts remain code-defined; there is no freeform drag-and-drop builder. Schedule controls preferred request windows, not staffing capacity. One administrator account, no staff assignment directory, no payment or automatic notifications. The public repository contains code and public business information only; change to private if desired. Before production: dependency lockfile, successful Next.js build, browser E2E (both locales and mobile), security review, backup/restore, HTTPS and actual server deployment. Do not accept clinical records or sensitive images through this site.

## Optional approved image import
The original V2 asset directory contains hero.webp, elderly.webp, care.webp and home.webp. After verifying rights and operator approval, extract the V2 archive locally and run `npm run import-media -- /absolute/path/to/public/images --approved`. The importer copies only these named WebP assets into persistent storage and assigns them to empty matching slide, service and about image fields; existing custom images are preserved. Alternatively upload originals directly via the CMS. No remote stock photos are downloaded and private records must never be uploaded.

Service detail bodies, navigation labels, process steps, hero eyebrow and quotation text are now editable in the bilingual CMS.

## V3.1 — First-run seeder and delivery tools
`npm run seed` initializes business profile, bilingual content, initial service catalog, care durations, request windows and the proposed Dakahlia district list on a fresh database. Existing content and bookings are preserved. No patient, review, fabricated statistics, password or confirmed visit is seeded. Set ADMIN_INITIAL_PASSWORD through the server secret environment only for initial setup, or run npm run password first. Remove the initial secret after setup. For approved V2 images, run `npm run seed -- /absolute/path/to/public/images --approved`. Existing image selections are preserved. The vector artwork is a provisional logo.
Admin delivery tools export private bookings as CSV (formula cells escaped), export/import content JSON (same media storage required), reload current data and change the administrator password (all sessions revoked). Media library supports upload, download, rename and deletion of unreferenced images. Export is not a full backup; stop the process and securely back up the persistent data directory including SQLite WAL/SHM and media. Restore only to a protected server. Review published content and areas with the owner before launch.


## V3.2 Premium design studio
Self-hosted IBM Plex Sans Arabic and Tajawal; Manrope Variable and Plus Jakarta Sans Variable. Change Arabic and English fonts independently in Design Studio. Real platform icons for Facebook/WhatsApp/Instagram/TikTok/YouTube/LinkedIn/X/Telegram, with optional official URLs and display controls. Direct image upload/thumbnail selection in every collection editor, distinct header/footer logos, fallback hero, internal page covers, booking sidebar, social share image and favicon. Uploads preserve other unsaved content edits; click Save changes to publish the assignment. Visual icon picker and bilingual alt text. Fresh databases seed 11 home sections and 5 practical articles; existing databases keep all edits and can opt in to adding missing default items in Design Studio. No fake reviews, medical claims or invented social links. The interface remains a structured CMS, not a freeform page builder. The site requires approved photos and final operator approval before live delivery.


## V3.3 Rich pages and care tools
Page section builder supports bilingual text, split imagery, cards, call-to-action, map, contact and care tool blocks. Individual service, article and page layouts can be edited, reordered, hidden or extended. Rich text toolbar uses server-side allowlist sanitization; no raw executable HTML. Map displays the published address on request and can be configured with verified coordinates. Four tools support request preparation, duration comparison, checklist and WhatsApp enquiry, not clinical advice. Animated booking receipt retains the reference and copy action; reduced motion is respected. Existing customer data stays intact. Use Add missing content to add the new homepage module to existing installations. Import AI illustrative WebP pack only after approval with npm run seed -- /absolute/path/to/elsawah-v33-media --approved. The external image pack is not included in the git tree; existing image selections are retained. Approve all imagery, exact map pin, privacy and content before publication.

## V3.3.1 Bundled images (supersedes the separate ZIP instructions)
The four WebP files now live directly in `assets/seed-media/` and are tracked by Git. `npm run seed` imports them once into persistent storage and populates only empty configured image slots. `npm start` and `npm run dev` automatically run `seed:media` first (no password reset). A database seed marker prevents later runs from restoring intentionally deleted images or overriding custom choices. No external download or unzip is required. The first import fills empty slots; previously selected nonempty images remain untouched. The two generated images are illustrative, not actual staff or patients; the two supplied artworks need publication-rights confirmation. Keep the persistent DATA_DIR across deploys.
