# VISHWATEJA INTERIORS

**Machine-Crafted Precision. Timeless Interior Excellence.**

[![Live Website](https://img.shields.io/badge/Website-Live-041B5E)](https://vishwatejainteriors.com) ![Next.js](https://img.shields.io/badge/Next.js-14-black) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6) ![Supabase](https://img.shields.io/badge/Backend-Supabase-3ECF8E)

**Website:** https://vishwatejainteriors.com

## About the project

VISHWATEJA INTERIORS is a real interior design and custom-furniture business in Hyderabad, India. This repository contains its production website and business-management application, combining a public portfolio, customer enquiries, cost estimates, quotations, invoices, pricing controls, and a customer portal in one platform.

The goal is to help customers discover interior solutions and request project estimates while making it easier for the studio to manage customer enquiries and business documents.

## Services

- Modular kitchens and cabinetry
- Bedroom wardrobes and storage
- TV units and entertainment panels
- Crockery units and display furniture
- Custom furniture
- False ceilings and lighting layouts
- Interior design and space planning
- Complete home interior solutions

## Key features

### Public website

- Responsive Home, About, Services, Gallery, Contact, and Get Quote pages
- Featured projects, service highlights, testimonials, and WhatsApp contact access
- Brand-focused animations and interactive visual effects

### Estimates and enquiries

- Instant cost configurator based on selected services, property size, and Supabase pricing records
- Six-step quotation enquiry wizard for property type, requirements, materials, budget, rooms, and contact information
- Email OTP verification via Supabase Auth for the enquiry wizard
- Next.js lead-submission API with validation and basic spam/honeypot checks
- Indicative estimates that require on-site measurement and business confirmation

### Business administration

- Dashboard overview of invoiced amounts, pending amounts, and captured leads
- Leads, customers, and pricing management
- Create, edit, and print quotations
- Convert quotations into invoices
- Create and manage invoices with editable items, materials, subtotal, GST, and totals
- Store relevant records in Supabase

### Customer portal

- Sign-up and sign-in using Supabase Auth
- View invoices associated with a customer's email
- Access invoice print/download links

> **Current implementation notes:** The customer dashboard's displayed project-status text is static, not live milestone tracking. Some budget ranges in the quotation wizard are explicitly marked as placeholders in the code and require business-owner approval. Features depend on correctly configured Supabase tables, access policies, and authentication settings.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Web application | Next.js 14 (App Router), React 18 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS 3 |
| Animation | Framer Motion, GSAP |
| Visual effects | Three.js, Vanta |
| Database and authentication | Supabase, PostgreSQL, Supabase Auth |
| Server endpoints | Next.js Route Handlers |
| Deployment | Vercel |
| Version control | Git, GitHub |

## Repository structure

The application is within the nested `vishwateja-interiors/` folder, rather than the repository root.

```text
.
├── README.md
└── vishwateja-interiors/
    ├── app/
    │   ├── about/ services/ gallery/ contact/ get-quote/
    │   ├── invoice/ admin/ portal/ api/
    │   └── page.tsx
    ├── components/
    │   ├── dashboard/ estimator/ home/ invoice/ layout/ ui/
    ├── lib/
    ├── public/
    ├── types/
    ├── supabase_schema.sql
    ├── package.json
    └── tailwind.config.ts
```

## Running locally

**Requirements:** Node.js, npm, and a configured Supabase project.

```bash
git clone https://github.com/kranthi-826-ai/vishwateja-interiors.git
cd vishwateja-interiors/vishwateja-interiors
npm ci
```

Create `.env.local` in the application directory:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Start development:

```bash
npm run dev
```

Open http://localhost:3000.

| Command | Description |
| --- | --- |
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run start` | Start production server |
| `npm run lint` | Run configured lint command |

**Database note:** The checked-in `supabase_schema.sql` is a migration that adds fields to an existing `leads` table; it is *not* a complete database setup script. Other tables and suitable Supabase Row Level Security policies are required for invoices, quotations, pricing, leads, and customer records. Never commit credentials, service-role keys, or customer data.

## Main routes

| Route | Purpose |
| --- | --- |
| `/` | Home |
| `/about` | About the business |
| `/services` | Service offerings |
| `/gallery` | Project gallery |
| `/contact` | Contact and quotation wizard |
| `/get-quote` | Quote enquiry |
| `/invoice` | Invoice editor and print view |
| `/admin/login` | Admin login |
| `/admin/dashboard` | Business overview |
| `/admin/leads` | Leads |
| `/admin/customers` | Customer records |
| `/admin/quotations` | Quotations |
| `/admin/pricing` | Pricing configurator |
| `/admin/invoices` | Invoices |
| `/portal/login` | Customer login |
| `/portal/dashboard` | Customer invoice portal |

## Deployment

The business website is hosted on Vercel at **https://vishwatejainteriors.com**. For deployments from this repository, set the Vercel project Root Directory to `vishwateja-interiors` and supply the required Supabase environment variables through Vercel project settings.

## Business contact

**VISHWATEJA INTERIORS**  
Plot No. 6-567, Devendar Nagar, Gajularamaram, Quthbullapur, Hyderabad – 500055, Telangana, India

- **Phone:** +91 9885034309
- **Email:** info@vishwatejainteriors.com
- **Website:** https://vishwatejainteriors.com

---

© VISHWATEJA INTERIORS. All rights reserved. Brand artwork, project photography, and business materials remain the property of their respective owners. No open-source license is declared by this repository.
