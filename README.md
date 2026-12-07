# Realflow

**A workspace-based SaaS starter: marketing site, authentication and a dashboard, built with Next.js 14, Supabase and Drizzle ORM.**

![Next.js](https://img.shields.io/badge/Next.js-App%20Router-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%2B%20Postgres-3FCF8E?logo=supabase&logoColor=white)
![Drizzle](https://img.shields.io/badge/ORM-Drizzle-C5F74F)
![shadcn/ui](https://img.shields.io/badge/UI-shadcn%2Fui-000000)

## Features

- **Landing page** with reusable sections and cards
- **Sign up and login** using Supabase Auth with server-side session handling (`@supabase/ssr`) and an auth callback route
- **Workspace dashboard**: first-run workspace setup and per-workspace routes (`/dashboard/[workspaceid]`)
- **Type-safe database layer** with Drizzle ORM and Postgres
- **Form validation** with React Hook Form and Zod
- **Dark and light themes**, toast notifications and an accessible component set (Radix + shadcn/ui)

## Tech stack

Next.js, React, TypeScript, Supabase, Drizzle ORM, Tailwind CSS, shadcn/ui, Zod.

## Getting started

```bash
git clone https://github.com/KalpChaudhary/realflow-nextjs.git
cd realflow-nextjs
npm install
```

Create `.env.local`:

```
# Supabase project URL + anon key, and a Postgres connection string for Drizzle
# (see app/utils/*.ts and drizzle.config.ts for the exact variable names)
```

```bash
npm run dev
```

## Structure

```
app/(site)/    Marketing pages
app/(auth)/    Login and signup
app/(main)/    Dashboard and workspaces
components/    UI and feature components
lib/           Constants and database setup
```

---

Built by [Kalp Chaudhary](https://github.com/KalpChaudhary).
