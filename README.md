# AURELIA — Luxury Car Rental Platform

A complete premium luxury car rental platform built with **PHP 8 (OOP, custom MVC)**, **MySQL/MariaDB** and **vanilla CSS/JS** — no Composer packages, no Node build step and no framework.

It includes a cinematic public website, a server-authoritative booking engine, customer accounts (bookings, invoices, payments, notifications, reviews) and a full SaaS-style admin control centre (RBAC, fleet, reservations, payments, refunds, invoices, coupons, customers, reviews, messages, notifications, users & roles, settings, reports/CSV and activity log).

---

## 1. Requirements

| Component | Version / notes |
|---|---|
| PHP | 8.0+ with `pdo_mysql`, `mbstring`, `openssl`, `fileinfo`; `curl` for Stripe/PayPal and the test harness |
| Database | MySQL 5.7+ / MariaDB 10.4+ (tested on MariaDB 10.11) |
| Web server | Apache with `mod_rewrite` (XAMPP) or PHP's built-in server for development |
| Browser | Any modern evergreen browser |

No Composer, Node, npm or build step is required — all assets are served directly from `public/`.

---

## 2. Quick start (XAMPP on Windows)

The project currently lives at `C:\xampp86\htdocs\carRental`.

1. **Start MySQL** (and Apache if you want to use `http://localhost/...`).
2. **Check `.env`** in the project root (see section 4). Defaults: database `car_rental`, user `root`, empty password.
3. **Create the database and load demo data**:

   ```powershell
   cd C:\xampp86\htdocs\carRental
   C:\xampp86\php\php.exe database\migrate.php --fresh --seed
   ```

   Use `--seed` only (without `--fresh`) to load demo data without dropping existing tables.

4. **Open the site**:
   - Apache (XAMPP is already configured with this project): <http://localhost/carRental/public/>
     - The root `.htaccess` also redirects <http://localhost/carRental/> to `/carRental/public/`.
   - Admin panel: <http://localhost/carRental/public/admin>
   - Customer account: <http://localhost/carRental/public/account>

### Alternative: PHP built-in server

```powershell
cd C:\xampp86\htdocs\carRental
C:\xampp86\php\php.exe -S 127.0.0.1:8000 -t public public/router.php
```

Then open <http://127.0.0.1:8000/>. On this machine PHP 8.0 lives at `C:\xampp\php\php.exe`; the built-in server needs the `curl` extension and a valid `session.save_path` (see `docs/TESTING.md` for the custom `php-test.ini` used by the test suites).

> **Sub-folder vs. domain root**: `APP_URL` may stay empty. The app auto-detects its base path (`/carRental/public` under XAMPP, empty on the built-in server / a dedicated virtual host). For production on a domain, either point the document root to `public/` or set `APP_URL=https://your-domain.com` (no trailing slash).

---

## 3. Demo accounts

All demo users are created by `--seed`.

| Role | Name | Email | Password | Lands on |
|---|---|---|---|---|
| **Super Admin** (all 37 permissions) | Aria Sterling | `admin@aurelia.test` | `Admin@12345` | `/admin` |
| Admin (all except roles management) | Daniel Reyes | `administrator@aurelia.test` | `Admin@12345` | `/admin` |
| Manager | Omar Haddad | `manager@aurelia.test` | `Manager@12345` | `/admin` |
| Staff | Layla Nasser | `staff@aurelia.test` | `Staff@12345` | `/admin` |
| Customer | James Whitfield | `customer@aurelia.test` | `Customer@12345` | `/account` |
| Customer | Sofia Laurent | `sofia@aurelia.test` | `Customer@12345` | `/account` |

Seeded data includes 9 vehicles, 6 categories, 6 pick-up locations, 5 additional services, 3 coupons (`WELCOME10`, `WEEKEND15`, `FLAT250`), 4 reservations (pending, confirmed/paid, active with deposit paid, completed), payments, invoices, 9 reviews (one pending), notifications, one contact enquiry and activity log entries. Seeded booking dates are relative to the migration date.

---

## 4. Configuration (`.env`)

Copy `.env.example` to `.env` and adjust. Never commit or expose `.env`.

| Variable | Purpose | Default |
|---|---|---|
| `APP_NAME` | Brand name | `Aurelia` |
| `APP_ENV` | `local` / `production` / `testing` | `local` |
| `APP_DEBUG` | Show detailed errors (keep `false` in production) | `true` |
| `APP_URL` | Full public URL, no trailing slash; empty = auto-detect | empty |
| `APP_TIMEZONE` | PHP timezone | `Asia/Dubai` |
| `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | Database connection | `127.0.0.1`, `3306`, `car_rental`, `root`, empty |
| `MAIL_DRIVER` | `log` (writes to `storage/logs/mail.log`) or `smtp` | `log` |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_ENCRYPTION` | SMTP credentials | — / `587` / `tls` |
| `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` | Sender identity | `no-reply@aurelia-rentals.test` |
| `PAYMENT_CURRENCY` | Charge currency | `USD` |
| `STRIPE_ENABLED`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | Stripe Checkout | disabled / empty |
| `PAYPAL_ENABLED`, `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET`, `PAYPAL_MODE` | PayPal Orders v2 | disabled / `sandbox` |

Runtime settings are stored in the `settings` table and edited in **Admin → Settings** (tabs: General, Content, Booking, Payment, SEO): brand/contact details, hero copy, deposit %, max rental days, cancellation window, minimum driver age, cash / pay-on-delivery / Stripe / PayPal toggles, social links and SEO keywords.

### Enabling online payments

Online gateways are **integration-ready but disabled by default** — the checkout never fakes a successful online payment.

**Stripe Checkout**
1. Set `STRIPE_ENABLED=true`, `STRIPE_SECRET_KEY=sk_...` (and optionally publishable key) in `.env`.
2. In **Admin → Settings → Payment**, enable **Card — Stripe** and save.
3. Add the webhook endpoint in the Stripe dashboard: `{APP_URL}/payment/webhook/stripe` with the `checkout.session.completed` event; put the signing secret in `STRIPE_WEBHOOK_SECRET`.
4. The option only becomes selectable at checkout when both the setting is `1` and the secret key starts with `sk_`. Card payments are created as *pending* until the gateway confirms them (webhook or return URL). Bookings are confirmed automatically once payment completes.

**PayPal Orders v2**
1. Set `PAYPAL_ENABLED=true`, `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET`, `PAYPAL_MODE=sandbox|live`.
2. In **Admin → Settings → Payment**, enable **PayPal** and save.
3. Webhook URL: `{APP_URL}/payment/webhook/paypal`.

**Offline options** — *Cash on pickup* and *Cash on delivery* are enabled by default in Settings → Payment (toggles `payment_cash_enabled`, `payment_delivery_enabled`).

### Email

With `MAIL_DRIVER=log`, all outgoing mail (password resets, booking confirmations, notifications) is appended to `storage/logs/mail.log` — ideal for local testing. Configure SMTP credentials and set `MAIL_DRIVER=smtp` for real delivery.

### Writable directories

Ensure `storage/` (logs, cache, framework/ratelimit, mail) and `public/uploads/` (vehicles, avatars) are writable by the web server user. Apache runs as a different user than the CLI on Windows, so check permissions if uploads or sessions fail.

---

## 5. Features

### Public website
- Home page: navigation, cinematic hero with booking search widget, featured vehicles, categories, experience stats/counters, how it works, current offers with copyable promo codes, delivery destinations, testimonials, FAQ accordion, CTA, newsletter and footer.
- Fleet catalogue `/cars`: keyword search, category pills, pick-up location, date/time availability filter, transmission, fuel, seats, price range, sorting (recommended, newest, price asc/desc, most popular, top rated), grid/list views, active-filter chips, pagination with out-of-range clamping.
- Vehicle details `/cars/{slug}`: gallery + lightbox, specs, feature chips, live availability calendar (booked days), add-on services, live quote panel (server-validated `/api/quote`), reviews with admin replies, related vehicles, Product JSON-LD, unavailable/contact-concierge state for non-bookable vehicles.
- Static & content pages: categories, offers, about, FAQ (FAQPage JSON-LD), contact (validated, honeypot, rate-limited), terms, privacy, credits (rendered from `docs/credits.json`), 404/403/405/419/500 pages.
- SEO: per-page titles/meta descriptions, canonical URLs, Open Graph/Twitter cards, JSON-LD, absolute-URL `sitemap.xml`, `robots.txt`. Light/dark theme toggle, responsive layout, reduced-motion support, accessible skip links and labels.
- Premium motion & finish layer (`app.css` §18 + `app.js`): gold scroll-progress hairline, auto-hiding header with animated nav underline, hero Ken Burns drift + pointer parallax + grain/orb + JS gradient accent on the last title word, infinite brand marquee (paused on hover, single static group under reduced motion), staggered reveal-on-scroll (translate/scale so hover transforms stay free), cursor spotlight + diagonal sheen sweep on cards, subtle 3D tilt on vehicle cards (fine pointers only), scroll-driven parallax on supported browsers, footer AURELIA watermark, pulsing availability dot, gradient pricing, rating-bar growth. Inline `html.js` class in `<head>` gates motion so content stays fully visible without JavaScript; `prefers-reduced-motion` disables the whole layer.
- Newsletter subscription with duplicate/reactivation handling and rate limiting.

### Booking engine
- Requires a signed-in customer; guests are redirected to `/login` and returned to checkout afterwards.
- Multi-section checkout: vehicle summary, locations, dates/times, duration, live price breakdown, add-on services (per day / per booking, limited quantities), customer details prefilled from profile, payment method selection, review and confirmation.
- Server-authoritative pricing (`PricingService`): billable days, daily rate, services, coupon evaluation (percentage/fixed, min spend, max discount, validity window, usage limit), 20% deposit, maximum rental days. Client-supplied prices are ignored.
- Availability validation with overlap prevention (`pickup < newReturn AND return > newPickup`) against pending/confirmed/active bookings; DB transaction + idempotency key prevent double submissions.
- Unique booking reference `AUR-YYMM-XXXXX`; statuses `pending → confirmed → active → completed` plus `cancelled` / `rejected`; payment statuses `unpaid`, `pending`, `deposit_paid`, `paid`, `refund_pending`, `partially_refunded`, `refunded`.
- Customer cancellation rules (pending/confirmed only, up to 24h before pick-up by default; configurable), invoice generation and printable invoices, notification creation, activity logging.

### Customer account
- Register, login, logout, remember-me, forgot/reset password, profile editing, password change.
- Dashboard, bookings list & detail, online cancellation, invoice view/print, payments history, notifications (read one / read all), reviews for completed bookings (moderated by admin).

### Admin control centre (`/admin`)
- Distinct SaaS layout: collapsible sidebar, topbar with global search/notifications/profile/theme toggle, breadcrumbs, flash toasts, modals, loading states, confirm dialogs, empty states and responsive mobile navigation.
- **Dashboard**: KPI cards and canvas charts (bookings trend, revenue mix, fleet status, etc.), recent activity.
- **Fleet**: vehicles CRUD with multi-image upload (validated MIME/extension/size, primary image, delete), categories, locations, additional services (inline create/edit/delete).
- **Marketing**: coupons CRUD with usage, expiry, limits and active toggle.
- **Reservations**: filterable list, detail with customer/vehicle/payment/invoice info; edit pending/confirmed reservations; status transitions (`confirm`, `reject`, `start`, `complete`, `cancel`) with refund queueing; manual payment recording (payment/deposit), refunds and pending-refund completion; printable invoices.
- **Customers**: list/search, detail, edit, suspend/activate, delete (with guard rules).
- **Finance**: payments list/filter, complete refunds, cancel/fail pending payments; invoices list & view.
- **Moderation**: reviews (approve/reject/reply/delete), contact messages (status/delete), notifications (read/read-all, broadcast to customers/staff, delete).
- **System**: users CRUD, roles & permissions matrix (RBAC: super_admin, admin, manager, staff, customer), platform settings (5 tabs with validation), reports & analytics with CSV export (bookings/payments/customers, formula-injection guarded), activity log with filters and pagination.
- All admin actions are permission-checked server-side and written to the activity log.

### Security
- PDO prepared statements everywhere, output escaping helper `e()`, CSRF token on all state-changing web routes (webhooks verified by signature), password hashing (`password_hash`), session regeneration on login, login throttling, rate limiting for contact/newsletter/auth, secure upload validation, random reference/token generation, `noindex` on error pages, generic error messages in production, `.env` excluded from version control, uploads directory protected from script execution.

---

## 6. Project structure

```
carRental/
├── app/
│   ├── bootstrap.php            # Autoloader, config, error handling, app boot
│   ├── Core/                    # App, Router, Request, Controller, Model, View, Database,
│   │                            # Auth, Csrf, Session, Validator, RateLimiter, Mailer, Logger, Pagination
│   ├── Controllers/             # Public, auth, account, booking, payment, API, SEO controllers
│   │   └── Admin/               # Admin panel controllers (dashboard, fleet, reservations, finance, system…)
│   ├── Middleware/              # Authenticate, AdminAccess, Permission, RedirectIfAuthenticated
│   ├── Models/                  # User, Vehicle, Category, Location, AdditionalService, Coupon,
│   │                            # Booking, Payment, Invoice, Review, Notification, ActivityLog, Setting…
│   ├── Services/                # PricingService, AvailabilityService, BookingService, PaymentService,
│   │                            # InvoiceService, NotificationService, UploadService
│   ├── Helpers/functions.php    # e(), url(), money(), icon(), status_label(), settings, etc.
│   └── Views/                   # layouts/, partials/, home/, cars/, pages/, booking/, account/, auth/, admin/, errors/
├── config/
│   ├── config.php               # App, DB, security, uploads, mail, payment gateway config
│   └── routes.php               # All routes with middleware/permission requirements
├── database/
│   ├── schema.sql               # Tables, indexes, foreign keys
│   ├── seed.sql                 # Demo data (vehicles, users, bookings, payments, invoices, reviews…)
│   └── migrate.php              # CLI: migrate / --seed / --fresh --seed
├── docs/
│   ├── CHECKLIST.md             # Implementation & QA checklist with verified test status
│   ├── TESTING.md               # How to run the automated test suites
│   ├── CREDITS.md / credits.json# Image, font and software attributions
├── public/
│   ├── index.php                # Front controller
│   ├── router.php               # Router for PHP built-in server
│   ├── .htaccess                # Rewrites, security headers, caching
│   ├── assets/                  # css/, js/, img/, fonts/ (self-hosted)
│   └── uploads/                 # Admin-uploaded vehicle images & avatars
├── storage/                     # logs/, cache/, framework/ratelimit/, mail/ (runtime, writable)
├── tests/                       # Five PHP E2E suites + browser/js_check.py + saved outputs (*_out.txt)
├── .env / .env.example
├── .htaccess                    # Redirects project root to public/
└── README.md
```

---

## 7. Routes overview

| Area | Examples |
|---|---|
| Public | `/`, `/cars`, `/cars/{slug}`, `/categories`, `/offers`, `/about`, `/faq`, `/contact`, `/credits`, `/terms`, `/privacy`, `/sitemap.xml`, `/robots.txt` |
| API | `GET /api/availability`, `POST /api/quote` (JSON, CSRF) |
| Auth | `/login`, `/register`, `/forgot-password`, `/reset-password/{token}`, `/logout` |
| Booking | `GET /booking/checkout`, `POST /booking`, `GET /booking/confirmation/{reference}`, `POST /payment/pay/{reference}`, `/payment/return`, `/payment/cancel`, `POST /payment/webhook/{gateway}` |
| Account | `/account`, `/account/bookings`, `/account/bookings/{reference}`, `/account/profile`, `/account/password`, `/account/payments`, `/account/notifications` |
| Admin | `/admin`, `/admin/vehicles`, `/admin/reservations`, `/admin/payments`, `/admin/invoices`, `/admin/customers`, `/admin/coupons`, `/admin/reviews`, `/admin/messages`, `/admin/notifications`, `/admin/users`, `/admin/roles`, `/admin/settings`, `/admin/reports`, `/admin/activity`, `/admin/profile` |

Full route definitions live in `config/routes.php`.

---

## 8. Testing & QA

Five dependency-free PHP test suites drive the real HTTP application (curl + MySQL assertions). See **`docs/TESTING.md`** for exact commands.

| Suite | Coverage | Latest result |
|---|---|---|
| `tests/smoke.php` | Every public/admin page GET, guest redirects, 404s, assets, sitemap/robots | 123 / 123 pass |
| `tests/auth.php` | Registration, login, remember-me, logout, forgot/reset password, throttling | 57 / 57 pass |
| `tests/public.php` | Home (incl. progressive-enhancement hook + brand marquee), static pages, credits, catalogue search/filters/sort/pagination, vehicle detail, escaping, APIs, contact, newsletter, errors, SEO | 704 / 704 pass |
| `tests/booking.php` | Availability API, quote engine, coupons, checkout, booking creation, idempotency, overlap, cancellations, profile/password, reviews | 235 / 235 pass |
| `tests/admin.php` | RBAC + every admin module (vehicles, fleet, reservations, payments/refunds, customers, moderation, users/roles, settings, reports/CSV, activity, profile) | 2531 / 2531 pass |
| **Total** | | **3650 / 3650 assertions, 0 failures** |

Browser-level verification (headless Chrome, `tests/browser/js_check.py`): **104 / 104 checks pass** — JavaScript executes without console errors or failed requests on every public and admin page, theme toggle, mobile navigation/filters, live quote on detail & checkout, gallery/lightbox, chart rendering, dropdowns, confirm modals and mobile sidebar are exercised. Results are recorded in `docs/CHECKLIST.md`.

Saved test outputs are kept in `tests/*_out.txt` (including `tests/js_out.txt` for the browser pass).

---

## 9. Credits & licence notes

Photography is sourced from Wikimedia Commons under Creative Commons licences; fonts are self-hosted (Manrope, Sora). Full attributions are in `docs/CREDITS.md`, `docs/credits.json` and on the public `/credits` page. Replace demo photography and test credentials before any real deployment.

---

## 10. Production checklist

- Set `APP_ENV=production`, `APP_DEBUG=false`, real `APP_URL` and strong DB credentials.
- Point the web server document root to `public/` (or keep the sub-folder base path).
- Serve over HTTPS and update `APP_URL` accordingly.
- Configure SMTP mail (`MAIL_DRIVER=smtp`), Stripe/PayPal keys and webhooks if online payments are required.
- Make `storage/` and `public/uploads/` writable; deny PHP execution in `public/uploads/`.
- Change/remove all demo accounts and demo data before going live.
- Run `php database/migrate.php --fresh --seed` only on a fresh environment; never on production data.
