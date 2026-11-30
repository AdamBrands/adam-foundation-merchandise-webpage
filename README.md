# Adam Foundation: connect page (merchandise QR landing page)

Permanent address: https://connect.adamfoundation.com/ (currently served at business.adamfoundation.com until the domain is switched).

The page is static HTML and CSS with no framework or build step. A few Vercel Functions sit beside it:

- `/q/<code>` records a QR scan.
- `/api/book-request` stores an Adhkar book request and emails the book.
- `/report` shows scans, requests and opt-ins by QR code.
- `/donate`, `/masjids`, `/bottle` and `/ourplanet` (the Corporate page, formerly `/corporate`, which now redirects there) are the Kawthar campaign pages. `/api/kawthar` receives their forms (see [Kawthar pages](#kawthar-pages)). Opened directly, each one redirects (307, `?src=` kept) to its copy on the main site, for example https://adamfoundation.com/donate/. The redirect is skipped when the page is in a frame (`?embed=` or `Sec-Fetch-Dest: iframe`) and when Stripe returns a donor with `?donation=`, so embeds and in-flight donations still work. The rules are in `vercel.json`.

Data is held in Supabase. Email is sent through Mandrill (Mailchimp Transactional), using the Foundation's existing account.

## Files

- `index.html`: the page. Includes the Adhkar book form (`#adhkar-book`).
- `assets/css/styles.css`: responsive styles scoped to `#af-discover`.
- `assets/js/book.js`: submits the book form without leaving the page and shows the confirmation. Without JavaScript, the form posts normally.
- `assets/js/clean-url.js`: loaded by every page. Removes tracking parameters from the address bar when the page opens: Google's `_gl` (added by the Site Kit tag on adamfoundation.com to every link here) and ad click IDs such as `gclid` and `fbclid`. `?src=` and `utm_*` stay. Nothing on this site reads the removed parameters. If analytics is added to these pages, revisit the list first.
- `assets/images/`: logos, Westminster banner, Westminster skyline border and WhatsApp QR image.
- `api/scan.js`: logs a scan (code, device type, time; no IP addresses or cookies), then redirects to `/?src=<code>`. Link previews and bots are redirected but not logged, using the same rules as the RMS portal's dynamic QR counter.
- `api/visit.js`: counts a visit to a Kawthar page (page, source, device type, time; no IP addresses or cookies). Bots aren't counted.
- `api/book-request.js`: validates the email, stores the request and marketing choice, and sends the book.
- `api/report.js`: password-protected report and CSV download.
- `api/cron/weekly-report.js`: Monday email with the weekly summary and a CSV of all requests.
- `api/cron/keepalive.js`: daily query that stops the free Supabase project pausing.
- `api/_lib/`: shared code. `consent.js` holds the opt-in wording and `sources.js` holds the report names for QR codes. The underscore keeps this folder private: Vercel neither publishes it nor turns it into web addresses.
- `donate/`, `masjids/`, `bottle/`, `ourplanet/`: the Kawthar pages, each an `index.html` and its own `styles.css`.
- `kawthar/assets/`: shared by the Kawthar pages. `forms.js` holds the form fields and validation rules, used by the pages and by `api/kawthar.js`. `audience.js` runs the forms, `audience.css` styles their feedback, `form-ui.js` holds browser helpers and `motion.js` runs the illustration animations. `parent-page.js` lists the adamfoundation.com pages allowed to embed these pages (see [Embedding on adamfoundation.com](#embedding-on-adamfoundationcom)).
- `assets/js/embed.js`: loader that adamfoundation.com uses to show these pages in a frame.
- `api/kawthar.js`: validates and stores Kawthar form submissions, emails the person and the team, and starts Stripe Checkout for donations. Emails are built in `api/_lib/kawthar-email.js`.
- `api/donations.js`: the donations API that the Donate page on adamfoundation.com calls (see [Donations API](#donations-api-for-adamfoundationcom)). `api/_lib/donation.js` holds the donation steps it shares with `api/kawthar.js`, and `api/_lib/cors.js` the websites allowed to call it.
- `api/stripe-webhook.js`: confirms Kawthar donations from Stripe, then sends the receipt and team notification. It also records refunds and disputes so they are left out of Gift Aid claims. Stripe setup is in `api/_lib/stripe.js`.
- `db/schema.sql`: database tables, row-level security and the `connect_writer` role.
- `adhkar/adhkar-book.pdf`: the book ("Daily Adhkar", 82 pages), published at `/adhkar/adhkar-book.pdf`. It's a lighter copy of the designer's print file "ADHKAR BOOK (Perfect bound) version 2.pdf". Only the background images are recompressed, and the text and artwork are unchanged (23 MB instead of 27 MB).
- `vercel.json`: `/q/:code` and `/report` rewrites, the London function region, the PDF bundling and the two crons.
- `links.json`: reference list of outbound links (documentation only).
- `references/`, `docs/`: reference material. Not deployed.

## How the book request works

1. The visitor taps "Get your free Adhkar book", enters their email and can tick the marketing box. The box is optional and unticked by default.
2. Every request is stored in `book_requests` with:
   - the email
   - the marketing choice
   - the exact checkbox wording and its version
   - the source (QR code or `direct`)
   - the device type
   - the UK date and time
3. The book is emailed whatever the marketing choice, and the email confirms which choice the person made.
4. A repeat request from the same address within 10 minutes is stored as `duplicate` and not re-sent.
5. If sending fails, the row is marked `failed`. The visitor is told the book will follow, and the report flags it so staff can send it by hand.
6. A hidden "honeypot" field catches simple bots. Their submissions are not stored.

If you change the checkbox wording in `index.html`, update `api/_lib/consent.js` to match and bump `CONSENT_VERSION`.

## QR codes and reporting

The printed codes are dynamic QR codes from the RMS portal. Each one encodes an RMS short link (`qr.michalblance.com/q/…`), which counts the scan and forwards to the destination set in the portal. Set each code's destination (type "Website URL") to its own link here, for example:

```
https://connect.adamfoundation.com/q/tote
https://connect.adamfoundation.com/q/eid-dinner-2026
```

Codes are lowercase letters, numbers and hyphens, up to 40 characters. Any code works without a code change. To give one a friendly name in the report, add it to `api/_lib/sources.js`. Use `/q/test` when testing: test scans and requests are left out of the report.

The report is at `/report`, signed in with `REPORT_USER` (default `adam`) and `REPORT_PASSWORD`. It shows the following per QR code and in total:

- QR scans
- book requests
- marketing opt-ins
- scan-to-request rate
- opt-in rate

A second table, Kawthar pages, shows visits and submissions for `/donate`, `/masjids`, `/bottle` and `/ourplanet` by source and page, with the visit-to-submission rate. Submissions leave out tests, repeats within 10 minutes and unpaid donations. Visits are counted from 12 November 2026. Friendly names for `?src=` codes go in `api/_lib/sources.js` too.

It covers the last 7 days, the last 30 days, all time or a custom range, and has two CSV downloads for the period: book requests, and Kawthar submissions (every answer as its own `answer_*` column, with email, payment and source details; tests left out, repeats and unpaid donations included). The weekly email goes to `REPORT_EMAIL_TO` with both tables (Adhkar book and Kawthar pages) for the last 7 days and all time, and attaches every book request as a CSV. The free Supabase plan has no backups, so that attachment is the off-site copy.

## Services

**Supabase**

- Project: `adam-foundation-connect` (`xomihzevrziigvjxqmjk`), organisation MB Org, Free plan, London (eu-west-2).
- Tables: `scans`, `book_requests`, `kawthar_submissions` and `page_visits`. Row-level security is on, and the public API keys have no access.
- The site connects as `connect_writer` through the London pooler (transaction mode, port 6543). That role can read and add rows and update request status. It cannot delete rows.

**Mandrill**

- The sending domain is `adamfoundation.com` itself, also used by Microsoft 365. It's set up in Mandrill under Settings → Domains → Sending Domains. Its records in GoDaddy:
  - Ownership: TXT `mandrill_verify.…` on `adamfoundation.com` (in place)
  - DKIM: CNAMEs `mte1._domainkey` → `dkim1.mandrillapp.com` and `mte2._domainkey` → `dkim2.mandrillapp.com` (in place)
  - SPF: the domain must keep **one** SPF record, covering both senders: `v=spf1 include:spf.protection.outlook.com include:spf.mandrillapp.com -all`. Edit the existing record rather than adding a second. Two SPF records break the check for Microsoft 365 email too.
- Mandrill must show the domain as verified, with DKIM and SPF valid, before it will send. Mandrill's DKIM signature matches the From address, so the domain's DMARC policy (`p=quarantine`) passes.
- Open and click tracking are switched off in the code, so links stay as written.
- Emails are tagged `adhkar-book` or `weekly-report` in Mandrill's activity log.
- The book is attached from the copy deployed with the site, but only when it is 10 MB or smaller. Attachments grow by a third when sent, and many inboxes refuse emails over 20–25 MB. The current book is 23 MB, so the email carries the download link only. If the file is missing, the email still goes out with the link.

## Environment variables (Vercel project settings)

| Name | Value |
|---|---|
| `DATABASE_URL` | `connect_writer` connection string. The working value is in `.env.local` (not committed). |
| `MANDRILL_API_KEY` | Mandrill API key (Mandrill → Settings → SMTP & API Info) |
| `MAIL_FROM` | e.g. `Adam Foundation <hello@adamfoundation.com>`. Use a real or aliased Microsoft 365 address, so bounces and replies reach someone. |
| `MAIL_REPLY_TO` | A monitored Adam Foundation mailbox |
| `BOOK_PDF_URL` | Download link shown in the email: `https://connect.adamfoundation.com/adhkar/adhkar-book.pdf` |
| `BOOK_ATTACH_PDF` | `false` to send only the download link (default: attach the PDF as well) |
| `REPORT_PASSWORD` | Password for `/report` |
| `REPORT_USER` | Optional, defaults to `adam` |
| `REPORT_EMAIL_TO` | Comma-separated recipients of the weekly report |
| `KAWTHAR_NOTIFY_TO` | Optional. Who receives Kawthar form notifications, comma-separated. Defaults to `info@adamfoundation.com`. |
| `STRIPE_SECRET_KEY` | Optional. Turns on Kawthar donations. Use a restricted key (`rk_…`) with Checkout Sessions write and PaymentIntents read. Test keys go in **Preview** only, live keys in **Production**. Mark it Sensitive. |
| `DONATION_API_ORIGINS` | Optional. Extra websites allowed to call `/api/donations`, comma-separated origins such as `https://staging.adamfoundation.com`. adamfoundation.com and www.adamfoundation.com are always allowed. HTTPS only, except `http://localhost:<port>` for the website developer's local testing: set that in **Preview** only. |
| `STRIPE_WEBHOOK_SECRET` | Signing secret (`whsec_…`) of the Stripe webhook endpoint for `/api/stripe-webhook`. Needed whenever `STRIPE_SECRET_KEY` is set. Sensitive. |
| `CRON_SECRET` | Random string. Vercel sends it to the cron functions automatically. |

## Go-live checklist

1. The Adhkar PDF is at `adhkar/adhkar-book.pdf`. Set `BOOK_PDF_URL`. To replace the book later, overwrite that file and redeploy. Books over 10 MB are sent as a link only.
2. Add Mandrill to the SPF record (see Mandrill above), check that Mandrill shows `adamfoundation.com` as verified, then set the mail variables.
3. Add all environment variables in Vercel and redeploy.
4. Make `connect.adamfoundation.com` the primary domain in Vercel. Its DNS record is already in place and serves over HTTPS. Set `business.adamfoundation.com` to redirect (308) to it in Vercel's domain settings.
5. Confirm the privacy policy (https://adamfoundation.com/privacy-policy/) covers the Adhkar book requests and marketing opt-ins.
6. Test on iPhone and Android with printed samples:
   - Scan each QR code.
   - Request the book with and without the opt-in.
   - Receive the email and open the PDF.
   - Tap every social and WhatsApp link.
   - Check each scan and request appears under the right source in `/report`.
7. Delete the test rows, or leave them, since `test` is excluded from reports.

## Kawthar pages

The Kawthar campaign ("Our Earth. Our Amanah.") is the reusable bottle initiative within Our Planet, Our Responsibility, an Adam Foundation campaign inspired by Avicenna Scholars, planned to launch from COP31 with bottle distribution from January 2027 for Ramadan. It has four pages, built from the comms team's package `Kawthar_Infographic_Alternative_Package` (latest copy 9 November 2026, with the Our Planet, Our Responsibility wording). Each has its own colour palette:

| Page | Audience | Form (key) | Person receives |
|---|---|---|---|
| `/donate` | Donors and charities | Donation (`donation`) | Stripe receipt once paid. While payments are off: a copy of their pledge, saying nothing was charged and the team will be in touch. |
| `/masjids` | UK Masjids | Bottle application (`masjid`) | A copy of their application. Applications are reviewed, so there's no guaranteed allocation. |
| `/bottle` | People who scan the bottle QR | Adhkar book (`bottle`) | The Adhkar book email (same book as the connect page) |
| `/ourplanet` | Companies and organisations | Partnership enquiry (`partner`) | A copy of their enquiry |

The team gets a notification with every answer for each submission.

- The page markup is the design's, minus the reviewers' tab bar, the "preview" notes and the animation pause buttons. The pages link to each other only where the design does: Corporate links to Donate and Masjids.
- The earlier single page at `/kawthar` (5 November 2026) has been removed and that address now shows "page not found". Its stored submissions (`mosque`, `support`, `book`) stay in `kawthar_submissions`.
- Illustration animations (Donate, Masjids, Corporate) run only while on screen and the tab is visible. With "reduce motion" on, without JavaScript, or in print, the full static illustration shows instead. The animations are CSS in each page's `styles.css`; `kawthar/assets/motion.js` starts and stops them.
- Validation rules live once, in `kawthar/assets/forms.js`. The pages apply them as people type and before the review step, with an error summary and inline messages. `api/kawthar.js` applies the same rules again.
- Every valid submission is stored in `kawthar_submissions`: the answers as JSON, the marketing choice, the exact checkbox wording and its version, the source, the device and the email status. A failed email never loses the submission.
  - `sent`: both emails went.
  - `partial`: one email failed. See `email_error`.
  - `failed`: neither email went.
  - `duplicate`: same form and address within 10 minutes. Not re-sent.
- Each page keeps its design's marketing checkbox wording. The exact text (`AUDIENCE_UPDATES` in `forms.js`) is stored under `AUDIENCE_CONSENT_VERSION`. If you change the wording on a page, change it in `forms.js` to match and bump the version. The page warns in the browser console when the two differ.
- Team notifications go to `KAWTHAR_NOTIFY_TO` (default `info@adamfoundation.com`), with Reply-To set to the visitor.
- A hidden honeypot field (`nickname`) catches simple bots.
- Source: `?src=<code>` (or `?source=<code>`) is stored as the source. Without it the source is `kawthar-donate`, `kawthar-masjids`, `kawthar-bottle` or `kawthar-corporate` (the Corporate page at `/ourplanet` keeps the key `corporate` in visits, sources and the report). `?src=test` marks a submission as a test. Set the bottle QR code's destination in the RMS portal to `https://connect.adamfoundation.com/bottle?src=<code>`. (`/q/<code>` always forwards to the connect page, so it isn't used here.) The "Discover values. Get your free Adhkar book" button on the adamfoundation.com homepage (Elementor, page 10274) links to `/corporate?src=website-homepage`.
- Social links in the organisation cards (Bottle QR and Corporate) show as a row of full-colour brand logos (44px touch targets) in place of the designs' single-colour icons, and unknown channels are left out rather than shown as greyed-out placeholders. Each logo's label and tooltip still name the network and handle. Each card links to its own organisation's WhatsApp channel: Adam Foundation (https://whatsapp.com/channel/0029Vb8pdwN4yltJIP9Axv1n), Community Exchange Hub (https://whatsapp.com/channel/0029Vb7BONn3WHTONBo2CO2A), Avicenna Foundation (https://whatsapp.com/channel/0029Vb8HokpDTkJxtRKjJe15) and Adam Hub (https://whatsapp.com/channel/0029Vb92Y291NCrVnou8Gl1Y). Each channel's public name was checked against its card (16 November 2026). The designs' "Handle / link to add" placeholders are filled where the handle is known (Adam Foundation TikTok and X) and left out otherwise.
- Visits: each time one of the four pages opens, `audience.js` sends the page and source to `api/visit.js`, which stores them in `page_visits` with the device type and time. No IP addresses or cookies, so a reload counts as another visit. Bots aren't counted, and coming back from Stripe Checkout isn't a new visit. The source is the same value a submission from that visit gets, so visits and submissions compare directly. `?src=test` visits are stored with source `test`.
- The `?src=` tag follows the visitor: on a page opened with `?src=<code>`, the links to the other Kawthar pages (Corporate's Donate and Apply buttons) carry the same `?src=<code>`, so a donation that started from the homepage button is stored as `website-homepage`.
- Visits by source and page, last 30 days (Supabase SQL editor):
  ```sql
  select v.source, v.page, count(*) as visits,
         (select count(*) from kawthar_submissions s
           where s.source = v.source and s.form = case v.page when 'donate' then 'donation' when 'masjids' then 'masjid' when 'bottle' then 'bottle' else 'partner' end
             and s.created_at > now() - interval '30 days' and not s.is_test) as submissions
  from page_visits v
  where v.created_at > now() - interval '30 days' and v.source <> 'test'
  group by v.source, v.page order by visits desc;
  ```
- `/report` shows Kawthar visits and submissions by source and page (see [QR codes and reporting](#qr-codes-and-reporting)). The weekly email has the same table for the last 7 days and all time. The email's CSV attachment is book requests only; the Kawthar submissions CSV is on `/report`.

### Donations (Stripe)

When `STRIPE_SECRET_KEY` is set, the Donate page takes a one-off donation of £1 to £10,000, with £10, £25, £50 and £100 shortcuts. Without the key, the gift is recorded as a pledge for the team to follow up.

1. The page asks `GET /api/kawthar` whether payments are on.
2. On "Continue to secure payment", `api/kawthar.js` stores the submission with `payment_status = 'pending'` and the amount, then opens a Stripe Checkout session (GBP, `submit_type: donate`, expires after an hour). The visitor pays on Stripe's hosted page. Card details never reach this site, and Apple Pay or Google Pay appear when they're enabled in the Stripe Dashboard.
3. `api/stripe-webhook.js` verifies Stripe's signature and handles these events:
   - `checkout.session.completed` and `checkout.session.async_payment_succeeded`: the row becomes `paid`, and the donor receipt and team notification go out once only.
   - `checkout.session.async_payment_failed`: the row becomes `failed`.
   - `checkout.session.expired`: the row becomes `expired`.
   - `charge.refunded`: `refunded_pence` becomes the charge's refunded total (full or partial) and `refunded_at` is set. `payment_status` stays `paid`.
   - `charge.dispute.created`, `charge.dispute.updated` and `charge.dispute.closed`: `dispute_status` takes Stripe's dispute status (`needs_response`, `under_review`, `won`, `lost`, or `warning_*` for an inquiry) and `disputed_at` is set. Once `won`, `lost` or `prevented`, a late event for an earlier stage doesn't change it.

   Refunds and disputes are matched by the donation's PaymentIntent and are there so Gift Aid isn't claimed on money the Foundation gave back. The refunded total only goes up, so if a refund later fails, set `refunded_pence` back by hand. Until then the donation stays out of claims. The /report CSV shows both as `refunded_gbp` and `dispute_status`.
4. Back on `/donate?donation=success`, the page shows the amount and status. The donation is recorded by the webhook, never by this page. `?donation=cancelled` says nothing was charged and offers to try again.

Checkout sessions carry `metadata.form = donation`, and a gift made on behalf of someone also carries `on_behalf_of`. Test-mode donations are stored with `is_test = true`.

Every donation is Sadaqah. This is a fixed classification (the donor isn't asked): `api/kawthar.js` sets `donation_type = sadaqah` in `kawthar_submissions.data` for every donation, paid or pledged, the Checkout session and payment carry `metadata.donation_type = sadaqah`, the receipt and team emails show "Donation type: Sadaqah", and the /report CSV has it as `answer_donation_type`. The value lives in `DONATION_TYPE` in `forms.js`.

**Setting up Stripe**
1. Create a webhook endpoint in the Stripe Dashboard (Developers → Webhooks) for `https://connect.adamfoundation.com/api/stripe-webhook`, listening to the seven events above. An endpoint made before 13 November 2026 only has the four `checkout.session.*` events: add the three `charge.dispute.*` events and `charge.refunded` to it, and run the refunds and disputes block at the end of `db/schema.sql` first. Make one in test mode for the Preview deployment as well.
2. Put the keys and signing secrets in Vercel. Test values go in Preview, live values in Production, and all are marked Sensitive. Never commit them.
3. Before going live, check that the payment methods are on in the Stripe Dashboard, and that the Foundation's public details are right: name, statement descriptor, support email and charity status.

### Gift Aid

Stripe has no Gift Aid feature. It takes the payment, and the Foundation claims Gift Aid from HMRC itself (Charities Online), using the declarations this site records. The donor always pays the amount they chose; Gift Aid adds 25p per £1 on top, from HMRC.

1. The Donate page's details dialog has an optional "Yes, add Gift Aid to this donation" box. Ticking it opens a home address (house and street, town and postcode required; the postcode only for a UK home country, which is the form's "Home country").
2. `kawthar/assets/forms.js` checks the address on the page and again on the server. Unticked, the address is not stored.
3. `api/kawthar.js` records the declaration with the donation in `kawthar_submissions.data`: `gift_aid: true`, the address fields and `gift_aid_declaration` (the exact wording with the amount, its version, `single_donation` and the server's time). The wording lives in `GIFT_AID` in `forms.js` and must match the page. If it changes, bump the version there and in the page's `data-declaration-version`.
4. The Checkout session and payment carry `gift_aid` (`yes`/`no`), `gift_aid_declaration` (version) and `gift_aid_value`, so the Stripe Dashboard shows which payments have a declaration, and Checkout shows a Gift Aid note above the pay button. No address goes to Stripe.
5. The receipt quotes the declaration and asks the donor to say if their details change. The team notification shows the claimable amount and the declaration's version and time.
6. A changed amount clears the tick, because a declaration covers one donation.

To list paid donations for a claim (name, address, amount, payment date). The amount is what the Foundation kept after any partial refund. Fully refunded donations, and donations with a dispute that isn't settled in the Foundation's favour, are left out:

```sql
select id, name, data->>'gift_aid_address_line_1' as address, data->>'gift_aid_postcode' as postcode,
       (amount_pence - refunded_pence) / 100.0 as amount, paid_at, data->'gift_aid_declaration' as declaration
from kawthar_submissions
where form = 'donation' and payment_status = 'paid' and not is_test and (data->>'gift_aid')::boolean
  and amount_pence > refunded_pence
  and (dispute_status is null or dispute_status in ('won', 'warning_closed', 'prevented'))
order by paid_at;
```

If a donation is refunded or lost in a dispute after it has been claimed, the Foundation has to adjust its next claim with HMRC. Compare `refunded_at` and `disputed_at` with the date of the last claim.

Before claiming, confirm the charity's HMRC Gift Aid registration and that the privacy policy covers Gift Aid. HMRC guidance: https://www.gov.uk/guidance/gift-aid-declarations-claiming-tax-back-on-donations

## Donations API (for adamfoundation.com)

The Kawthar pages are being rebuilt directly on adamfoundation.com (WordPress). Its Donate page takes donations through connect, using `api/donations.js`, so Stripe, Gift Aid, receipts, the team notification, refunds and disputes, and `/report` keep working from one place. The developer's guide, with request and response examples, is [docs/donations-api.md](docs/donations-api.md). Hand that file to the website developer.

- `GET /api/donations` returns the settings the page needs: whether payments are on, the amount limits, the price per bottle and its presets (`BOTTLE` in `kawthar/assets/forms.js`), the donation fields, and the exact email-updates and Gift Aid wording with their versions.
- `POST /api/donations` validates the answers with the same rules as `/donate` (`kawthar/assets/forms.js`), stores the donation in `kawthar_submissions` (form `donation`, `payment_status = 'pending'`) and returns a Stripe Checkout `checkoutUrl`. From there it's the same as `/donate`: `api/stripe-webhook.js` marks it paid and sends the receipt and team notification.
- `GET /api/donations?session_id=cs_…` returns the amount and status for the thank-you message.
- Only browser origins in `api/_lib/cors.js` may call it: https://adamfoundation.com, https://www.adamfoundation.com and any in `DONATION_API_ORIGINS`. Others get `403`. Stripe returns the donor only to a page on those same origins (`returnUrl`). There's no API key: the API is as open as the `/donate` form, with the same validation, honeypot and 32 KB limit. A rate-limit rule on `/api/donations` in the Vercel Firewall is an optional extra.
- Source: the page passes its `?src=` value as `source`. Without one, donations are stored as `website-donate`, so `/report` keeps them apart from connect's own `kawthar-donate`. Visits to the WordPress page aren't counted (only connect's pages send visits), so its row in `/report` shows submissions without visits.
- The response includes `sessionId` (the Stripe Checkout session, `cs_…`). WordPress keeps its own copy of each donation, matched by that id, and updates it from the status call, which also accepts server-to-server calls (no `Origin` header) for donors who never return from Stripe. Connect stays the record for payment status, receipts, refunds, disputes and Gift Aid claims; the WordPress copy doesn't see refunds or disputes. Both copies hold donors' personal data (Gift Aid addresses included), so the privacy policy needs to cover both.
- Only donations come here. Once the rebuilt pages go live, the Masjid application, partnership enquiry and bottle book request forms on adamfoundation.com are handled by WordPress: those submissions won't be in `kawthar_submissions`, `/report`, the CSVs or the team notifications sent from here. Connect's own `/masjids`, `/ourplanet` and `/bottle` pages keep working as before.
- Online donations are off (`503 payments_unavailable`) while `STRIPE_SECRET_KEY` is unset. Unlike `/donate`, the API doesn't record pledges.
- If the Gift Aid or email-updates wording changes in `forms.js`, the WordPress page picks it up from the settings call; tell the developer if they've written it into the page.

## Embedding on adamfoundation.com

The pages can be shown inside a page on adamfoundation.com. Visits, sources, submissions, donations, the report and the CSV exports then work as they do on connect.adamfoundation.com. Use the loader script, not a plain `<iframe>` and not a copy of the page's HTML. In an Elementor HTML widget:

```html
<div data-adam-connect="donate"></div>
<script src="https://connect.adamfoundation.com/assets/js/embed.js" defer></script>
```

`data-adam-connect` is `home` (the Adhkar book page), `donate`, `masjids`, `bottle` or `ourplanet`. The frame is as tall as the window and scrolls inside, so use a full-width page template without the site header (Elementor Canvas) and the page looks the same as the original.

What `assets/js/embed.js` takes care of:

- Sources: the frame can't read the WordPress page's address, so the loader passes `?src=` (or `?source=`) from it to the frame. Link campaigns and QR codes to the WordPress page with `?src=<code>` as before. Without the loader, everything would be counted as `kawthar-<page>`.
- Donations: Stripe Checkout won't open inside a frame. The page asks the loader to open it in the whole tab, and Stripe returns the donor to the WordPress page, which passes the outcome to the frame. `api/kawthar.js` accepts a return page only on the hosts listed in `kawthar/assets/parent-page.js`. Other addresses fall back to the Donate page here.
- Visits: the frame loads straight away (never lazy-loaded), so each page view is counted once, as now.
- Links: in a frame on adamfoundation.com, links to Donate and Masjids open https://adamfoundation.com/donate/ and https://adamfoundation.com/masjids/ in the whole tab (with `?src=` kept), so visitors stay on the main site. The list is `PARENT_PAGES` in `kawthar/assets/audience.js`. Other links open in the frame.

Only adamfoundation.com and www.adamfoundation.com may frame these pages (`frame-ancestors` in `vercel.json`). To embed them anywhere else, add the host there and in `kawthar/assets/parent-page.js`.

The `/q/<code>` QR links still go to the connect page on this site, so printed codes and their scan counts don't change.

## Design notes

The layout is mobile first, with a maximum content width of 510px. The palette is white `#ffffff`, navy `#061238`, blue `#0055b8` / `#0055a7` and gold `#ad8c60`. These are implementation colours matched to the brochure, not a certified brand palette. Logos are raster extracts from the supplied brochure. If master SVGs or high-resolution transparent PNGs become available, swap them in without redrawing or recolouring.

All external links open in a new tab with `rel="noopener noreferrer"`. The WhatsApp button and QR image both go to https://whatsapp.com/channel/0029Vb8pdwN4yltJIP9Axv1n (switched 16 November 2026 from the earlier Adam Foundation channel, https://whatsapp.com/channel/0029Vb9M7AwG8l59M3Nk3L3J). The same link is used in the organisation cards and the Adhkar book email (`WHATSAPP` in `api/_lib/email.js`). The QR image is generated from this link and was decoded to confirm it matches.
