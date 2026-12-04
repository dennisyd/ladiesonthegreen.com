# Ladies On The Green

React frontend + Node.js backend for `ladiesonthegreen.com`.

## Project structure

```text
client/   React + Vite frontend
server/   Express backend and production static server
```

## Local setup

```bash
npm install
npm run dev
```

This starts the Express API on `http://localhost:3000` and the React app on `http://localhost:5173`. The Vite dev server proxies `/api` calls to the backend.

## Production

```bash
npm install
npm run build
npm start
```

The Express server serves the React build from `client/dist/` and listens on `PORT` or `3000`.

## Contact form email

The "Send Inquiry" form posts to `/api/contact`. In production, configure SMTP environment variables before starting the server:

```bash
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=hello@ladiesonthegreen.com
SMTP_PASS=your_smtp_password
SMTP_FROM=hello@ladiesonthegreen.com
CONTACT_TO=hello@ladiesonthegreen.com
```

Use `SMTP_PORT=465` or `SMTP_SECURE=true` when your mail provider requires SSL.

## Digital magazine (flipbook)

- `/thecollective` — editorial magazine page. Visitors see the magazine introduction and sign-in link. Signed-in members read the current PDF in a page-turning viewer and can open past editions from the archive.
- `/admin?tab=magazine%20issues` — upload a PDF as a private draft, preview it, then explicitly publish it. Publishing a new issue archives the previous one automatically. The current issue can also be archived manually. Archived PDFs remain available to members. The older `/magazine/admin` address redirects to this dashboard tab.

Set an admin password before starting the server:

```bash
ADMIN_PASSWORD=choose_a_password
```

Uploaded PDFs are stored on disk at `server/uploads/magazine/` (gitignored) with metadata in `server/data/magazine.json` (gitignored). Both persist across deploys as long as the VPS filesystem is preserved. Back up `server/uploads/` and `server/data/` regularly. A PDF stored by the old upload page is migrated to a draft on first start and kept for preview.
The upload limit is 80 MB. Configure the Nginx HTTPS server block with `client_max_body_size 90m;` (or higher), then validate and reload Nginx so large issues can reach the app.

## Pages and menu

The main menu is one shared list in `client/src/siteNav.js`, used by every public page, so a change there changes the menu everywhere. Besides the home page, the public pages are `/about` (About Us), `/girls-on-the-green` (Young Ladies on the Green | NextGen), `/foundation`, `/thecollective`, `/shop` and `/join`. Their wording is in `client/src/AboutPage.jsx` and `client/src/GirlsOnTheGreenPage.jsx`.

## Members, payments, and admin

- `/join` — Social and Founding Prestige membership signup, with a benefits comparison and a shared contact form. New Social signups currently use the $99/year Stripe link. Set the Social offer switch in shared/membership.js to false and redeploy to restore $149/year. Founding Prestige costs $350/year. The selected tier controls the checkout summary, payment link, saved application, and follow-up email. Filling in the form does **not** create a member: the details wait in `server/data/signups.json`. Only a confirmed payment creates the member; its tier is determined by the actual Stripe payment link. Unfinished signups appear in `/admin` → Follow-ups and expire after 30 days. Prices and links live in `shared/membership.js`. `/join?tier=prestige#signup` preselects Prestige.
- `/admin` — password-protected dashboard: member list with payment status, CSV export, follow-up reminders for people who registered but didn't pay, event ticket registrations, member offers, announcement emails, and a Stripe sync.
- `/members` — member portal. A valid signed-in browser opens the portal directly (30-day session). Otherwise, members enter their email and a six-digit one-time code emailed to them, which can be read on another device. Codes expire in 10 minutes, allow five guesses, and can be used once; resending invalidates the previous code. Only active (or past-due, so they can fix their card) members get in. New emails go to `/join`; inactive memberships get an account-help message. Shows their membership, upcoming member events, offers and discount codes, and a "Manage billing" button (Stripe's customer portal).
- **Portal events** — managed in `/admin` → Portal events (stored in `server/data/events.json`, photos in `server/uploads/events/`). Each event has a date (an exact day, just a month and year, just a year, or "to be announced"), optional time, a location (or "to be determined"), description, photo and RSVP link, with a live preview. Events show to members until their date passes (to-be-announced ones stay until you give them a date, archive or delete them); **Archive** hides one but keeps it (Restore brings it back), **Delete** removes it for good.
- **Welcome email for existing members** — `/admin` → Settings lists active members who haven't been sent the welcome email yet; tick who should get it and send. Individual members can be sent or re-sent it from Members → Details.

### Member email

- **Email a member:** `/admin` → Members → Email. Pick the From address, write a subject and message; replies go to the chosen address.
- **Sender addresses:** managed in `/admin` → Settings. They must be on the site's mail domain (the domain of `SMTP_FROM`), and each should exist as a mailbox or forward at the mail host.
- **Welcome email:** edited and switched on in `/admin` → Settings. Sent once when someone first becomes an active member (Stripe payment or "Mark as paid"), never for renewals or members found by a Stripe sync more than 3 days after they joined.
- Settings are stored in `server/data/mail-settings.json`.

### Server settings

Put these in a `.env` file at the repo root on the VPS (`/var/www/ladiesonthegreen.com/.env`, gitignored) or in the PM2 environment. Variables already set in the environment take priority over the file. Restart the app after changing them (`pm2 restart ladiesonthegreen`).

```bash
ADMIN_PASSWORD=choose_a_dashboard_password      # falls back to MAGAZINE_ADMIN_PASSWORD if unset
STRIPE_SECRET_KEY=sk_live_...                    # Stripe → Developers → API keys
STRIPE_WEBHOOK_SECRET=whsec_...                  # from the webhook endpoint below
SITE_URL=https://ladiesonthegreen.com            # optional; used in emailed links
```

The SMTP settings above are also required in production: sign-in codes, reminders, and announcements are sent by email. Without SMTP (local development) those emails are printed to the server log instead. Pending sign-in challenges are stored as keyed hashes in `server/data/signin-codes.json`, so they survive a restart. Old sign-in links now ask the member to request a code.

### Stripe setup (one time)

1. **Webhook** — Stripe Dashboard → Developers → Webhooks → Add endpoint:
   - URL: `https://ladiesonthegreen.com/api/stripe/webhook`
   - Events: `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `customer.subscription.created`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.paid`, `invoice.payment_failed`
   - Copy the signing secret into `STRIPE_WEBHOOK_SECRET`.
2. **Customer portal** — Settings → Billing → Customer portal: allow updating payment methods and canceling, then **Save** (the "Manage billing" button needs this saved once).
3. In `/admin` → Settings, run **Sync now** to pull in payments made before the webhook existed.

Only purchases made through the Payment Links listed in `shared/membership.js` are tracked, so other products on the same Stripe account never appear. When you create a new Payment Link (e.g. the $149 price), add it there.

### Shop

- `/shop` — merchandise with a cart and Stripe Checkout. Shipping is one flat fee per order (US addresses only), so several items ship for the same price.
- `/admin?tab=shop` — manage products without editing code: add, edit, delete or hide products; set names, USD prices, descriptions, detail bullets, badges and stock; upload up to 12 JPG/PNG/WebP photos (5 MB each), paste image URLs, remove photos and reorder them. The first photo is the cover and customers browse the rest in a carousel. Move products Up or Down to set their order in the customer shop; the order survives server restarts. Flat cart shipping is also editable here.
- Existing products in `shared/shop.js` seed the catalog on first use. Changes are saved in `server/data/shop.json`; uploaded photos are in `server/uploads/shop/`. Back up both folders and preserve them when deploying. Deleted products stay deleted, and previous orders remain available.
- **Automatic checkout (recommended):** choose **Shop cart + automatic Stripe total** when editing a product. No individual payment link is needed. The server creates a Stripe Checkout session for each cart using saved product prices and quantities, plus one flat shipping fee for the whole order. This works for a single product, several products, or multiple quantities. The customer sees the combined total and enters her shipping address in Stripe. The server must have `STRIPE_SECRET_KEY` configured; the admin Shop page shows whether it is connected.
- Each product can have an optional Stripe Payment Link (`https://buy.stripe.com/...`). With a link, the product shows **Buy now** and opens Stripe directly. Set the price, shipping charge and shipping-address collection on that Payment Link in Stripe as well; changing the displayed price here does not change Stripe. These purchases are managed in Stripe and do not automatically appear in this shop’s orders or reduce stock. Leave the link blank to use the integrated cart, automatic order tracking and stock updates.
- Paid orders arrive through the same Stripe webhook and appear in `/admin` → Shop with the shipping address and any order note. Stock counts down as orders are paid; adjust it (or mark an item sold out) in the same tab.
- The Stripe key needs **Checkout Sessions: Write** for the shop to create checkouts (membership tracking alone only needs Read).

Run `node --test server/shop.test.js` to check product management and ordering, access protection, photo uploads, persistence, single/multiple-product checkout totals and order history with temporary data and a simulated Stripe checkout.

### Data and backups

Members, offers, event registrations, and announcement history are JSON files in `server/data/` (gitignored, alongside the magazine metadata). They persist across deploys but are not in git — back up `server/data/` regularly.

## Paid magazine subscriptions and the original interest list

- `/subscribe` sells a $19.99/year recurring digital subscription via Stripe Checkout, with three issues per year: Fall/Winter, Spring, and Summer. The price and annual renewal are disclosed before checkout. Existing club membership access is preserved; magazine subscribers do not receive club membership.
- Verified Stripe webhooks establish payment and grant access immediately (no waiting period). Both magazine metadata and published/archived PDFs enforce the same access check; no timer job is needed. The return URL alone never grants access. Subscribers sign in using a one-time code sent to their checkout email and can use Manage subscription to cancel or update billing.
- Configure `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `SITE_URL` (the public HTTPS origin), SMTP, and the Stripe Billing customer portal. The existing `/api/stripe/webhook` endpoint must receive `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.paid`, and `invoice.payment_failed`. Preserve `server/data/magazine-subscriptions.json`, `server/data/magazine-auth/`, and the existing session secret across deploys. Test a purchase and billing portal in Stripe test mode before enabling live checkout.
- Verification: `node --test server/magazine-subscriptions.test.js server/magazine-issues.test.js`. Tests use mocked Stripe and a controlled clock; no real charge is created.
- View saved entries and their Eastern Time signup dates under **Admin → Magazine list**. Each subscriber has a confirmed Delete action. Select one or more people (or Select all), compose an announcement, preview recipients and text, then confirm Send. Joining the list does not automatically start an email campaign.
- Emails use the existing SMTP settings and go individually to each selected subscriber, with a personalized greeting and unsubscribe link. Send history records per-recipient sent/failed/skipped results; progress refreshes while a batch runs. Missing SMTP blocks sending. Interrupted batches are not automatically resent after a restart; review history before sending another announcement. A successful send means the mail server accepted the message, not a guaranteed inbox delivery.
- Unsubscribe links open a confirmation page, so email-link scanners do not remove people just by opening the link. Confirming unsubscribe or deleting a subscriber excludes them from later sends. Send history remains available.
- Entries persist in `server/data/magazine-list.json` (gitignored). Preserve and back up this file with the rest of `server/data/` during deployment. The public form validates names/email, throttles attempts, and avoids duplicate email entries. List access requires admin authentication.
- Verification: `node --test server/magazine-list.test.js`.

## Magazine article submissions

- Public form: `/submission`, linked from the magazine page. Collects first/last name, email, city/state, optional Profession, Business, or Passion, article title, and either pasted article text or one Word/PDF file. Up to three optional article photos and one separate optional contributor portrait are supported.
- JPG, PNG and HEIC images are limited to 5 MB each; Word (.doc/.docx) and PDF articles are limited to 10 MB. The server enforces limits, checks file signatures, and rate limits submission attempts. Uploaded articles are private admin-only downloads and are removed with the submission. HEIC photos have a download option rather than an unsupported inline image preview.
- The form asks whether high-resolution photos are available and requires permission to review the article and contact the contributor. The exact permission statement and timestamp are recorded with the submission and shown in Admin. Publication terms are confirmed separately with selected contributors.
- Review entries in **Admin → Submissions**, or `/admin?tab=submissions`. Expand an article to read it, view/download images, and set its internal review status. Submission does not automatically publish content or email the contributor.
- Articles are stored in `server/data/submissions.json`; images are stored privately in `server/data/submission-images/`. Preserve and back up `server/data/` across deployments. Images and contributor details require admin authentication.
- Deploy both the server and client: pull changes, run `npm install` and `npm run build`, then `pm2 restart ladiesonthegreen`. Allow multipart requests of at least 35 MB for submissions; magazine PDFs require 90 MB as noted above. Validate and reload Nginx after changing its limit.
- Verification: `node --test server/submissions.test.js`.

## VPS deployment outline

1. Push this folder to GitHub.
2. On the VPS, install Node.js 20 or newer.
3. Clone your GitHub repo.
4. Run `npm install` and `npm run build`.
5. Start the app with a process manager such as PM2:

```bash
npm install -g pm2
pm2 start npm --name ladiesonthegreen -- start
pm2 save
pm2 startup
```

6. Put Nginx in front of Node and proxy traffic to port `3000`.

Example Nginx server block:

```nginx
server {
    server_name ladiesonthegreen.com www.ladiesonthegreen.com;
    client_max_body_size 90m;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

After DNS points to your VPS, use Certbot to add HTTPS:

```bash
sudo certbot --nginx -d ladiesonthegreen.com -d www.ladiesonthegreen.com
```

## Porkbun DNS

In Porkbun DNS, create:

- `A` record for `@` pointing to your VPS IPv4 address.
- `A` record for `www` pointing to your VPS IPv4 address.
- If your VPS has IPv6, add matching `AAAA` records.

DNS can take a little while to propagate. Once it resolves to your VPS, Nginx and Certbot can finish the public launch.
