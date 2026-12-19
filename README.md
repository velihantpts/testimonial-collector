# TestimonialBox

Open-source, self-hostable testimonial collector. Send your customers a link, collect text or video testimonials, approve the good ones, and embed them on any website with one script tag.

A free alternative to tools like Testimonial.to and Senja that you can run on your own Postgres database.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## What it does

1. **Create a project** for each product or client.
2. **Share a collection page** (`/collect/<slug>`). Customers leave a star rating, a written testimonial and, optionally, a short video. No account needed on their side.
3. **Moderate** everything in a dashboard: approve, reject, edit, search.
4. **Ask for more** with email reminders. Send one by one or upload a CSV of customers for a batch (sent through Resend).
5. **Embed a widget** on your site. Approved testimonials only, served from a public, CORS-enabled endpoint.

```html
<div id="testimonialbox-widget" data-widget-id="YOUR_WIDGET_ID"></div>
<script src="https://your-domain.com/widget.js" async></script>
```

Widget layouts: carousel, grid, list, masonry, wall of love, minimal. Themes: light, dark, custom colors.

## Features

| Area | Included |
|---|---|
| Auth | Email + password, Google OAuth (NextAuth v5) |
| Collection | Public collection page per project, star rating, text, video upload (Supabase Storage) |
| Moderation | Approve / reject / edit, status filters |
| Widgets | 6 layouts, light/dark/custom theme, live preview, one-line embed |
| Outreach | Email reminders, bulk CSV upload (Resend) |
| Billing | Free / Starter / Pro plans with limits, Stripe Checkout, Customer Portal and webhooks |
| Branding | Custom colors and logo, removable "Powered by" badge on paid plans |
| Stats | Dashboard counters for testimonials, ratings and widgets |

**Not implemented yet** (shown on the pricing page but there is no code behind them): Google review import and AI-generated testimonial variants. Contributions welcome.

Billing is optional. If you self-host for your own business, you can leave the Stripe keys empty and give your user the plan you want directly in the database.

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 + shadcn/ui · Prisma 7 + PostgreSQL · NextAuth v5 · Stripe · Resend · Supabase Storage · Zustand · React Hook Form + Zod

## Getting started

Requirements: Node.js 20+, a PostgreSQL database (local, Neon, Supabase, anything).

```bash
git clone https://github.com/velihantpts/testimonial-collector.git
cd testimonial-collector
npm install
cp .env.example .env        # then fill in the values below
npx prisma migrate dev      # creates the tables
npm run db:seed             # optional demo data
npm run dev                 # http://localhost:3000
```

### Environment variables

| Variable | Required | What for |
|---|---|---|
| `DATABASE_URL` | yes | Postgres connection string |
| `NEXTAUTH_SECRET` | yes | Session encryption. Generate with `openssl rand -base64 32` |
| `NEXTAUTH_URL`, `NEXT_PUBLIC_APP_URL` | yes | Your app URL (`http://localhost:3000` locally) |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | no | Google sign-in |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | for uploads | Video and avatar storage |
| `RESEND_API_KEY` | for reminders | Sending reminder emails |
| `STRIPE_*` | for billing | Paid plans. Leave empty to run without billing |

### Deploying

Works on Vercel or any Node host. `npm run build` runs `prisma generate` and a small patch script (`scripts/patch-prisma.js`) that makes the Prisma 7 client work in serverless builds. For Stripe, point a webhook at `/api/stripe/webhook`.

## Project structure

```
prisma/              schema, migrations, seed
public/widget.js     the embeddable widget script
src/app/(marketing)  landing and pricing pages
src/app/(auth)       login and register
src/app/(dashboard)  projects, testimonials, widgets, reminders, settings
src/app/collect      public collection pages
src/app/api          REST endpoints (projects, testimonials, widgets, embed, reminders, stripe, upload)
src/lib              auth, prisma, plan limits, stripe, resend helpers
```

`TESTIMONIALBOX_SPEC.md` is the original product spec the app was built from. Useful if you want to extend it.

## License

MIT. Use it, fork it, sell it.
