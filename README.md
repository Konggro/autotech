# AutoTech.mn

Website for AutoTech.mn, a Mongolian automotive parts business (tires, wheels, accessories). Built as a contract project in 2026 and handed over to the client.

**Live:** https://autotech-mu.vercel.app

## Features

**Customers**
- Product catalog with listing, filtering and product detail pages
- Sign-up and login (Supabase Auth)
- Favorites
- Contact page with business info

**Admin panel**
- Role-based access: admin routes are protected, and admin accounts are separated from customers through a `profiles.role` field
- Dashboard
- Product management (create and edit)
- Customer inquiry tracking with a status workflow: new, in progress, completed
- Site settings

## Tech stack

React, TypeScript, Vite, Tailwind CSS, Radix UI, Supabase (PostgreSQL + Auth), deployed on Vercel.

The UI started from a Figma design export. Authentication, the Supabase data layer and the admin features were built on top of it.

## Run locally

```bash
cp .env.example .env    # add your Supabase URL and anon key
npm install
npm run dev
```

Without Supabase credentials the site falls back to built-in mock data.
