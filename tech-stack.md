---
title: Cortez Tech Stack
description: Cortez is built on Next.js 16, Tailwind CSS v4, shadcn/ui, and Supabase Postgres with row-level security for multi-tenant isolation.
---

# Tech Stack

Cortez is a modern full-stack app, deployed on Vercel with Supabase as the backend.

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), Tailwind CSS v4, shadcn/ui |
| Backend | Next.js API Routes, Supabase |
| Database | PostgreSQL (Supabase), multi-tenant with row-level security |
| Auth | Supabase Auth SSR (email + password; MFA planned) |
| Deploy | Vercel + Supabase |

## Project structure

- `app/(auth)` — owner login and signup
- `app/(dashboard)/admin` — admin panel: shop settings, onboarding, appointment management
- `app/[slug]` — the public booking page per shop, including the booking flow itself
- `components/ui` — shadcn/ui components
- `lib/actions` — server actions
- `lib/supabase` — Supabase clients (browser, server, middleware)

Source on GitHub: [marcuslaf/cortez](https://github.com/marcuslaf/cortez).
