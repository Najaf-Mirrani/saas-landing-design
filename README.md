# nafi.ai

A landing page for **nafi.ai**, a concept product: an AI co-pilot that automates the repetitive parts of everyday work.

It's a single-page marketing site with a pricing toggle, FAQ, testimonials, a Markdown-powered blog, generated Open Graph images and a light/dark theme.

## Tech stack

- [Next.js 14](https://nextjs.org/) (App Router) + TypeScript
- [Tailwind CSS](https://tailwindcss.com/) + [shadcn/ui](https://ui.shadcn.com/) (Radix primitives)
- [Framer Motion](https://www.framer.com/motion/) for animations
- `next-themes` for light/dark mode
- MDX blog posts rendered with unified / remark / rehype

## Getting started

```bash
npm install
cp .env.example .env.local   # set NEXT_PUBLIC_APP_URL
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Project structure

```
src/
  app/                 routes: landing page, /blog, /login, /signup, /og image
  components/sections/ one file per landing-page section
  components/ui/       shadcn/ui primitives
  lib/config.tsx       site name, nav, pricing, FAQ, footer links
content/               blog posts (.mdx)
```

Most text lives in `src/lib/config.tsx` and the files in `src/components/sections/`. Theme colors are CSS variables in `src/app/globals.css`.

## Credits

Built on the open-source [Magic UI SaaS template](https://github.com/magicuidesign/saas-template), then rebranded and customised.
