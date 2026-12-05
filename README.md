# Horticultural Development Centre — Website

Website and admin panel for the **Horticultural Development Centre**, a Kolkata plant nursery and landscaping business operating since 1989. It is a catalogue-and-enquiry site, not a store. Visitors browse plants and pots, build an enquiry cart, and submit an enquiry. The team then follows up and quotes a price directly. There is no online payment and no customer login.

Built with Next.js (App Router), MongoDB and Cloudinary.

## Features

### Public website
- **Catalogue**: shop landing page plus dedicated `/shop/plants` and `/shop/pots` listings, with filters (category, color, size) and fuzzy search ([Fuse.js](https://www.fusejs.io/)).
- **Product pages**: variants by size and color, an image gallery with an admin-chosen cover image, and reviews.
- **Enquiry cart**: a Redux-persisted cart that is verified server-side. Submitting it creates an enquiry with a ticket ID (price-free line items), and the customer and the team are both emailed.
- **Services pages**: Landscape Development, Garden Maintenance, Roof Garden and Vertical Garden, each with its own service-enquiry form.
- **Contact form**, About Us, Privacy Policy and Terms & Conditions.
- **Homepage sections**: Bestsellers, Freshly Arrived and customer testimonials, all managed from the admin panel.
- **SEO**: `sitemap.js`, `robots.js`, breadcrumb structured data, and a strict Content-Security-Policy and security headers (see [next.config.mjs](next.config.mjs)).
- **Animation**: GSAP and Lenis smooth scrolling.

### Admin panel (`/admin`)
- **Dashboard**: counts, enquiry status breakdown, and latest enquiries and reviews (Recharts).
- **Catalogue management**: Categories, Parents, Products and Product Variants, all with soft delete and a Trash view. Products can be created together with their variants.
- **Media library**: Cloudinary uploads with signed requests, plus a media picker in the product and variant forms.
- **Merchandising**: curate Bestsellers and Freshly Arrived, and manage Testimonials.
- **Enquiries**: product enquiries move through `new → contacted → quoted → closed`. General and Service contact queries are listed in a separate Contacts section.
- **Reviews**: add and moderate product reviews.
- **Data tables and export**: TanStack Table, with CSV export for most resources.
- **Rich text**: CKEditor 5 for product descriptions.

## Tech stack

| Area | Tools |
|------|-------|
| Framework | Next.js 16 (App Router, Turbopack in dev), React 19 |
| Styling | Tailwind CSS 4, Radix UI / shadcn/ui, `tw-animate-css`, `next-themes` |
| State and data | Redux Toolkit + Redux Persist (cart, auth), TanStack Query, TanStack Table, Axios |
| Forms | React Hook Form + Zod |
| Database | MongoDB via Mongoose |
| Auth | JWT in an HTTP cookie (`jose`), `bcryptjs`, email OTP verification |
| Media | Cloudinary (`cloudinary`, `next-cloudinary`) |
| Email | Nodemailer (SMTP) |
| Misc | CKEditor 5, Recharts, GSAP, Lenis, Sonner toasts, Faker (dev data) |

## Prerequisites

- Node.js 20 or newer
- npm
- A MongoDB database (local or Atlas)
- A Cloudinary account (cloud name, API key, unsigned upload preset, API secret)
- An SMTP account for transactional email

## Getting started

```bash
# 1. Clone and install
git clone git@github.com:horticulturaldc/horticulturaldc-website.git
cd horticulturaldc-website
npm install

# 2. Configure environment
cp .env.example .env      # then fill in the values (see below)

# 3. Run the dev server
npm run dev               # http://localhost:3000
```

### Environment variables

Defined in [.env.example](.env.example):

| Variable | Purpose |
|----------|---------|
| `MONGODB_URI` | MongoDB connection string |
| `SECRET_KEY` | Secret used to sign and verify the admin JWT. Use a long random string |
| `NEXT_PUBLIC_BASE_URL` | Public site URL (used for links in emails, sitemap and metadata) |
| `NEXT_PUBLIC_API_BASE_URL` | Base URL the client uses to call `/api` |
| `NODE_ENV` | `development` or `production` |
| `NEXTAUTH_URL`, `NEXTAUTH_SECRET` | NextAuth configuration (present in the template; the app's own login uses `SECRET_KEY`) |
| `NODEMAILER_HOST`, `NODEMAILER_PORT` | SMTP server |
| `NODEMAILER_EMAIL`, `NODEMAILER_PASSWORD` | SMTP credentials (also the sender address) |
| `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `NEXT_PUBLIC_CLOUDINARY_API_KEY` | Cloudinary API key |
| `NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET` | Cloudinary upload preset |
| `CLOUDINARY_SECRET_KEY` | Cloudinary API secret (server only, used to sign uploads) |

Never commit `.env`. Only `.env.example` belongs in git.

### Creating the first admin

There is no public sign-up. On a fresh database:

1. Open `/admin/register`. The first-time registration form only works while **no admin exists**. The API returns 403 once one has been created, and `GET /api/auth/setup-status` reports whether an admin exists.
2. Register, then sign in at `/admin/login`. You land on `/admin/dashboard`.

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Dev server with Turbopack |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | ESLint |

One-off maintenance scripts live in [scripts/](scripts/): `seedBengaliTestimonials.mjs` and `clearVariantSizes.mjs`. Read each script before running it, because they write to the database that `MONGODB_URI` points to.

## Project structure

```
app/
  (root)/
    (website)/        Public pages: home, shop, product/[slug], cart, enquiry,
                      services/*, contact, about-us, legal pages
    (admin)/admin/    Admin pages: dashboard, category, parent, product,
                      product-variant, media, bestseller, freshly-arrived,
                      testimonial, review, enquiries, contacts, trash
    admin/            Admin login and first-time register
  api/                Route handlers (see "API" below)
  sitemap.js, robots.js, layout.jsx, error.jsx, not-found.jsx
components/
  Application/        Site and admin components
  ui/                 shadcn/Radix primitives
email/                Email templates (OTP, verification, enquiry and contact mails)
hooks/                useFetch, useDeleteMutation, useDebounce, useInView, ...
lib/                  DB connection, auth helpers, Zod schemas, Cloudinary,
                      mail sender, company facts (companyInfo.js), services/
models/               Mongoose models
routes/               Route constants (AdminPanelRoute.js, WebsiteRoute.js)
store/                Redux store, auth and cart reducers
scripts/              One-off maintenance scripts
proxy.js              Route protection for /admin/* (Next.js proxy, formerly middleware)
vercel.json           Vercel configuration
```

### Data model

`User` (roles `user` and `admin`), `Otp`, `Category`, `Parent`, `Product`, `ProductVariant` (color, optional size, color hex), `Media`, `Review`, `Testimonial`, `Enquiry` (with a ticket ID and a status lifecycle) and `Contact`. Most records use a `deletedAt` field for soft delete.

## Authentication and route protection

- Login sets an `access_token` JWT cookie signed with `SECRET_KEY`.
- [proxy.js](proxy.js) runs on `/admin/:path*`:
  - Unauthenticated visitors are redirected to `/admin/login?callback=<original path>`.
  - Tokens that are invalid or expired are cleared.
  - Non-admin roles are bounced to the login page.
  - A signed-in admin visiting the login page goes to the dashboard.
- `/admin/login` and `/admin/register` are reachable without a token. Registration is further restricted by the API to the first admin only.
- Public endpoints (enquiry, contact, service enquiry, catalogue reads) have no customer auth by design. They rely on strict Zod validation, a honeypot field and capped line items and quantities.
- Admin API routes verify the session server-side via `lib/authentication.js`. Do not rely on the proxy alone for new admin endpoints.

## API

All route handlers live under `app/api/` and use a consistent `{ success, statusCode, message, data }` response shape.

| Prefix | Purpose |
|--------|---------|
| `/api/auth/*` | `login`, `logout`, `me`, `register-admin`, `setup-status`, `verify-otp`, `resend-otp` |
| `/api/product/*` | CRUD, `create-with-variants`, `details/[slug]`, `get-featured-product`, `export` |
| `/api/product-variant/*` | CRUD, `colors`, `sizes`, `normalize-colors`, `export` |
| `/api/category/*`, `/api/parent/*` | CRUD, `get-category`, `export` |
| `/api/media/*`, `/api/cloudinary-signature` | Media library and signed uploads |
| `/api/shop` | Public catalogue listing and filters |
| `/api/cart-verification` | Server-side check of cart contents |
| `/api/enquiry/*` | Submit enquiries (public). List, details, `update-status`, delete and export (admin) |
| `/api/contact`, `/api/service-enquiry` | General and service contact forms |
| `/api/review/*`, `/api/testimonial/*` | Reviews and homepage testimonials |
| `/api/bestseller/*`, `/api/freshly-arrived/*` | Homepage merchandising lists |
| `/api/dashboard/admin/*` | Dashboard counts, enquiry status and latest items |
| `/api/faker/product`, `/api/test` | Development helpers. Remove or protect before production |

## Deployment

The project is set up for Vercel.

1. Set every variable from `.env.example` in the host's environment. Set `NEXT_PUBLIC_BASE_URL` and `NEXTAUTH_URL` to the production domain.
2. Run `npm run build`. Hosts that run it for you (Vercel) need no extra step.
3. Allow the server's IP in MongoDB Atlas network access.
4. Confirm the CSP in [next.config.mjs](next.config.mjs) covers any new third-party script or image host you add.

Known cleanup items:
- [vercel.json](vercel.json) schedules a daily cron at `/api/cron/sync-shipments`, but no such route exists in `app/api/`. Remove the cron entry or add the route, otherwise the scheduled call returns 404.
- `/api/faker/product` and `/api/test` are development helpers and should not ship enabled.

## License

Private and proprietary. All rights reserved.
