---
name: frontend
description: Use when building or changing web UI - pages, components, layouts, forms, styling or client-side state. Ciigus frontend stack and rules.
---

# Ciigus frontend rules

Owner: Pramuditha or Chavidu · Backup: Sachin

> PROPOSED STACK - confirm at the architecture meeting, then delete this line.

## Stack
- Next.js (App Router) + TypeScript (strict mode)
- Tailwind CSS + shadcn/ui components
- Forms: react-hook-form + zod
- Server data: TanStack Query
- Icons: lucide-react

## Always
- Check `components/ui` and `components/shared` before making a new component
- Validate every form with a zod schema; share schemas from `packages/shared` when the API uses them too
- Make every page work on a 360px-wide phone first, then larger screens
- Use `next/image` for images and give every image `alt` text
- Show loading, empty and error states for anything that fetches data
- Use design tokens from the design-system skill; no hard-coded colours or font sizes

## Never
- Install a new npm package without asking first
- Use `any`, inline styles, or `!important`
- Call `fetch` directly in components; go through `lib/api`
- Put secrets or API keys in frontend code
- Leave `console.log` in committed code

## Folder layout
```
apps/web/
├── app/            routes and pages
├── components/
│   ├── ui/         base components (shadcn)
│   └── shared/     Ciigus components used across pages
├── features/       one folder per feature: components, hooks, api calls
├── lib/            api client, utils
└── styles/
```

## Done means
- `pnpm lint` and `pnpm test` pass
- Page checked at 360px and desktop widths
- Acceptance criteria in the ticket are met
