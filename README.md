This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.


Project Report: RED Series

RED Series is a small streaming-style web application built with Next.js 16, React 19, Tailwind CSS 4, Prisma 7, PostgreSQL, Video.js, Embla Carousel, and shadcn/Radix UI primitives. Its current product goal is clear: present a catalog of TV series, show a cinematic detail page for each series, list episodes, and allow users to open an episode player while saving playback progress locally in the browser.

At a high level, the project is organized well for a compact app. The main source code lives in src, the Prisma schema and migrations live in prisma, and static assets are under public. The application uses the Next.js App Router, with the homepage at src/app/page.tsx and dynamic series pages at src/app/series/[slug]/page.tsx. Feature-specific UI is grouped under src/features/series, which is a good direction because it keeps the series experience separate from shared primitives such as VideoJs, Button, Badge, and Dialog.
![alt text](image.png)
The homepage is simple and functional. It queries prisma.series.findMany, includes genres, and renders a black-background poster grid. Each poster links to /series/{slug}. This gives the app a Netflix-like browsing pattern without overcomplicating the first screen. However, the homepage has a text encoding issue: the separator between year and genres appears as вЂў, which usually means a bullet character was saved or interpreted with the wrong encoding. That should be changed to a plain ASCII separator like - or properly saved as UTF-8.
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
The series detail page is the strongest part of the project. It fetches one series by slug, includes genres and ordered episodes, renders a full-screen background image, overlays a gradient, displays metadata, and then shows an episode carousel. It also uses searchParams.ep to decide whether to open the video modal. That is a good interaction model because the selected episode is represented in the URL, making the modal state shareable and restorable.

The data model is small and appropriate. Series has title, slug, description, year, rating age, hero image, poster image, genres, and episodes. Episode has title, number, duration, thumbnail, video URL, and a relation to Series. Genre has name, slug, and a many-to-many relation with series. The unique constraint on [seriesId, number] is important and correctly prevents duplicate episode numbers within a series. Slugs are unique for both series and genres, which is also the right choice for URL-driven content.

The seed file currently creates two series: Stranger Things 5 and Game of Thrones. It also creates Sci-Fi and Fantasy genres, then connects each series to one genre and creates episodes. For development this is useful, but the seed script deletes all episodes, series, and genres before recreating them. That is fine for a demo database but dangerous if reused in a real environment. I would keep it clearly marked as development-only or add an environment guard.

The video implementation is practical. src/components/VideoJs.tsx wraps Video.js inside a client component, creates the player only once, updates sources when options change, and disposes the player on unmount. This avoids common React/Video.js lifecycle problems. The modal stores progress in localStorage using keys like progress:{seriesSlug}:{episodeNumber}, which is simple and effective for a single-browser demo.

The visual direction is strong. The included design.png shows a cinematic hero layout with large artwork, metadata badges, buttons, and horizontal episode cards. The current implementation follows that direction but is not yet as complete as the design. Missing details include the award line, richer quality badges such as Dolby/UHD/X-Ray, carousel navigation controls, episode labels matching the design style, and more polished responsive behavior. The current UI is a solid implementation foundation, not yet a finished streaming product interface.

SEO is started but needs production cleanup. generateMetadata creates per-series title, description, Open Graph, Twitter metadata, robots settings, and a canonical URL. That is a good foundation. The problem is that canonical URLs are currently built with https://localhost:3000, which should never ship to production. This should be replaced with an environment variable such as NEXT_PUBLIC_SITE_URL. The root layout still has default metadata from Create Next App, so the app-wide title and description should be changed to RED Series branding.

Infrastructure is mixed between npm and Bun. package.json has npm scripts, package-lock.json exists, and node_modules is present. The Dockerfile, however, uses Bun and bun.lockb. This can work, but it creates ambiguity: local development appears npm-friendly while production builds are Bun-based. Teams usually pick one package manager and enforce it. If Bun is the intended runtime, document that in the README and remove npm lockfile churn. If npm is intended, update Docker to use npm. Keeping both is not automatically wrong, but it increases the chance of dependency drift.

Docker packaging is close to production-ready. The Dockerfile uses a multi-stage build, installs dependencies, builds the app, copies the standalone Next output, and runs server.js as a non-root Bun user. next.config.ts enables output: 'standalone', which matches that deployment approach. docker-compose.yml exposes port 80 to container port 3000 and passes .env into the app. The main missing infrastructure piece is database orchestration. The compose file does not include PostgreSQL, migrations, health checks, or a migration step before app startup.

Prisma is configured for PostgreSQL using @prisma/adapter-pg. The client singleton in src/lib/prisma/prisma.ts is a standard approach for avoiding too many client instances during local development. One thing to watch is that the database connection is initialized at module import time. Pages that import Prisma require a valid DATABASE_URL, and generateStaticParams also queries the database during build. That means production builds can fail if the database is unavailable at build time. This is not necessarily wrong, but it must be intentional.

The current build check could not complete in this environment because Next.js tried to fetch Geist and Geist Mono from Google Fonts during next build, and network access is restricted. Lint passes successfully with npm.cmd run lint. The build failure is still important because it can also happen in offline CI or locked-down deployment environments. To make the build more reliable, consider using local fonts with next/font/local, bundling the font files, or ensuring the build environment has network access to Google Fonts.
