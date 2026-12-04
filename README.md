# plusableeb-releases
# plusableeb-licensing


## Admin tools and payment safety (v1.1)

- **System page** (`/admin` > System): live checks for database, Paystack key (test/live), SMTP, sender address, download link and undelivered licence emails; a *Send test email* box; *Check pending payments*; *Send undelivered licences*; and the exact **webhook URL** to paste into Paystack (Settings > API Keys & Webhooks).
- **Paystack handling**: reads are retried with backoff, failures are explained in plain English in the audit log (`payment_init_failed`), the admin gets one alert email per 30 minutes for a rejected key or an amount mismatch, pending orders are re-verified automatically every 10 minutes (and orders unpaid after 48 hours are closed), a *failed* order can be re-checked if Paystack says it was paid, and `refund.processed` webhooks mark orders refunded. Admin refunds can also **refund through Paystack** (tick the box) and only mark the order refunded if Paystack accepts it.
- **Admin**: Customers page (orders + licences per email), licence notes, create/edit plans (price, duration, site licence), searchable audit log, failed-order count on the dashboard.
- **Errors**: unexpected server errors return a short `ref` that matches the log line; `/api/health` checks the database (use it as Render's *Health Check Path*); the process logs instead of crashing on stray promise errors.
- **Mobile**: the admin and public pages are responsive. On phones the admin tables become stacked cards and dialogs become bottom sheets.

Build tools (`typescript`, `@types/*`) live in `dependencies`, so `npm install && npm run build` works even when Render sets `NODE_ENV=production`.

### Licence shown before it is emailed
After a successful payment the success page shows the licence details (plan, edition, computer, expiry, licence ID, key) with a "Save your licence now" box, **Copy**, **Download .lic** and **Print / save as PDF** buttons. The email follows after `EMAIL_DELAY_SECONDS` (default 120; `0` = immediately). The customer can press **Email it to me now** at any time. If they close the page, the email still goes out after the delay (a 10-minute server sweep is the backup), and only one email is ever sent.

### Email on Render (important)
Render's **free plan blocks SMTP ports 25/465/587**, so Gmail/Zoho/Brevo-SMTP time out (`ETIMEDOUT ... command: CONN`). Use an email **API** over HTTPS instead: set `MAIL_PROVIDER` (`brevo`, `mailjet` or `resend`), `MAIL_API_KEY` (and `MAIL_API_SECRET` for Mailjet) and a `MAIL_FROM` that you verified with that provider. SMTP still works on paid Render plans and locally.

### Installable phone remote (v1.2)
The desktop app (PlusableEB 3.2) links to this server so the phone remote can be an **installable web app** (PWA) served over HTTPS at `/remote`:
- `public/remote.html`, `assets/remote.js|css`, `manifest.webmanifest`, `sw.js` and the icons are the installable app (Chrome: menu > Install app; iPhone: Share > Add to Home Screen).
- `src/remote.ts` relays state and commands between the desktop app and the phone (in memory; a restart just makes both sides reconnect). Only a valid, active **Pro/Business** licence for that PC can host a session; phones join with an 8-digit code (rate limited).
- Endpoints: `POST /api/remote/host/start|sync|stop` (desktop), `POST /api/remote/join`, `GET /api/remote/state`, `POST /api/remote/cmd` (phone).
- The desktop pushes its state about once per second while the remote is on; this keeps a free Render service awake during an event.

### Offline Wi-Fi control (v1.3)
The installed phone app also works with **no internet**: its join screen has a *Wi-Fi mode* card. The page is cached by the service worker, so it opens offline; Wi-Fi mode then opens the computer's own page (`http://<pc-ip>:8765/?pin=...`) over the local network (a normal page navigation, which browsers allow even from an https app). The desktop app shows a QR code for it, so no typing is needed. If the internet relay is unreachable and a Wi-Fi address was used before, the app suggests it automatically.

### Branding and install buttons (v1.4)
- New PlusableEB | EB | Errand Boyz Technologies logo in the website header, admin, favicon, phone-app icons, and the Windows app (window icon, About box, `.exe` icon).
- Home page has a **Get the phone remote app** section with an *Install phone app* button and a QR code (`/api/remote/qr.svg`); the phone app's *Use it like an app* card always shows an install button (one-tap install on Android Chrome, step-by-step help elsewhere).
- The Wi-Fi remote page has a **Full screen** mode that hides the browser bar (close button and address).

### Services page and updated terms (v1.5)
- `/services` (`public/services.html`, `assets/services.js`): Business Development, Software Development, Mobile App Solutions, Cloud Solutions, IT Consulting & Support, each with its own anchor (`/services#cloud-solutions`, ...). The footer's "We specialise in" list now links to them.
- Enquiry form -> `POST /api/enquiry` (5 per hour per IP, hidden-field bot trap). It emails `ADMIN_NOTIFY_EMAIL` (or the support address) with Reply-To set to the visitor, and keeps a copy in the audit log so nothing is lost if email is down.
- `public/policy.html`: rewritten Terms, refunds & privacy (contents list, plain-English summary, NDPA 2023 wording); `assets/policy.js` fills the Contact section from the server settings.

### Version control, update alerts and installed apps (v1.6)
- **Run `supabase/migration-v1.6.sql` once** in the Supabase SQL Editor (adds the `releases` and `installations` tables).
- Admin -> **Releases**: publish each version with notes and Windows/Mac download links (see `RELEASING.md`).
- Admin -> **Installed apps**: every computer that checks for updates (version, system, edition, licence holder, last seen) plus version statistics.
- `POST /api/app/update` is what the desktop app calls; `GET /api/releases` feeds the public `/download` page.


# Changelog

## Server / website
- **v1.6** Version control: Releases page in the admin, update checks from the app, Installed apps records, Download page with version history and Mac downloads. Run `supabase/migration-v1.6.sql` once.
- **v1.5** Services page and enquiry form, rewritten Terms, refunds and privacy.
- **v1.4** New logo and icons, phone-app install buttons, full-screen Wi-Fi remote.
- **v1.3** Offline Wi-Fi mode for the phone app, QR codes.
- **v1.2** Installable phone remote (internet relay).
- **v1.1** Admin tools, Paystack recovery, licence shown before it is emailed, HTTPS email providers.

## Desktop app
- **3.3** Update alerts, installed-copy records, macOS version, cross-platform fonts and paths.
- **3.2** Window fits any screen, scrolling control panel, compact default size, QR codes, phone-app link.
- **3.1** First release with licensing.
