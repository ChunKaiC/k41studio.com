# Frontend plan: React

This is the plan for building k41studio.com's frontend in React. The source of truth for how pages look is the v1 boards on the "Portfolio Sketches" Design canvas. For the AWS hosting setup, see [README.md](../README.md).

The backend (the aquarium API) is built separately, on AWS with containers, and isn't covered here. This plan depends only on the API's HTTP contract under [Data and API](#data-and-api), so the frontend can be built, tested against mocks and deployed before the backend exists.

## Goals

1. **Portfolio first.** About me, Experience, Projects and Contact ship first and look exactly like the v1 boards. The aquarium stays a secondary feature: its own tab, plus a small teaser on About me.
2. **A stack employers ask for.** The site is itself a job-application piece, so every tool is one that shows up often in frontend and full-stack job postings, used the way production teams use it: TypeScript strict mode, tests, CI, typed API contracts.
3. **Static hosting.** The build output is plain files served from a private S3 bucket through CloudFront. No server rendering at runtime.
4. **Fast and accessible.** A small JS bundle, no layout shift, keyboard and screen-reader friendly, and every animation respects `prefers-reduced-motion`.

Out of scope for now: the Hobbies page (designed, but not linked from the nav), the contact form (hidden on the Contact board), fish editing or deletion, light mode, and other palettes.

## Tech stack

| Concern | Choice | Why |
| --- | --- | --- |
| Framework | **Next.js** (App Router), static export (`output: 'export'`) | The most-requested React framework in job postings. Static export still renders every page to HTML at build time with React Server Components, so the S3 and CloudFront hosting stays as designed and each page gets real HTML for search engines and link previews. |
| Language | **TypeScript**, `strict: true` | Expected in nearly every React posting. |
| UI | **React 19** | |
| Styling | **Tailwind CSS v4**, with design tokens in `@theme` | The most common styling choice in current React postings. The boards' colours, radii and fonts become Tailwind theme values. The few effects that are clumsy as utility classes (coin flip, tank glass, progressive blur, keyframes) stay as plain CSS in `globals.css`. |
| UI components | **shadcn/ui** (built on **Radix UI**), restyled with the site's tokens | Very common in current React and Tailwind postings. It isn't a package you install: its CLI copies each component's source into `components/ui/`, where it's yours to restyle, so the site still looks like the boards, not like shadcn's defaults. Radix supplies the hard, accessible behaviour (focus management, keyboard support, ARIA) for the few interactive pieces: the fish name card, the month picker, form fields and toasts. Variants use **class-variance-authority** (cva), and `cn()` (clsx + tailwind-merge) joins classes, which is the usual pattern in Tailwind codebases. |
| Server state | **TanStack Query** | The standard for data fetching and caching in React. Caches each month's fish, handles loading and error states, and refreshes the tank after an upload. |
| Forms | **React Hook Form** | The usual form library in React codebases. Used for the Add a fish form. |
| Validation and API types | **Zod** | One set of schemas validates the form and checks every API response at runtime, and TypeScript types are inferred from them. If the backend is wrong or changes, the frontend fails with a clear error instead of rendering bad data. |
| Image compression | **browser-image-compression**, lazy-loaded | Shrinks the photo in a Web Worker before upload, as the upload rules in [BACKEND.md](BACKEND.md) describe. |
| API mocking | **MSW** (Mock Service Worker) | Lets the Aquarium be built and tested before the backend exists. Widely used for frontend testing. |
| Fonts | **next/font** (Space Grotesk 500/600/700, Inter 400/500/600/700) | Downloads the fonts at build time and self-hosts them, with no layout jump. Caveat is only for sketch notes on the boards and is not shipped. |
| Unit and component tests | **Vitest** + **React Testing Library** | The current standard pairing; Jest-compatible API. |
| End-to-end tests | **Playwright** | Now the most common e2e tool in postings. Runs in CI from the start. |
| CI/CD | **GitHub Actions** | Lint, type-check, test and build on every push; deploy to AWS through OIDC (no stored AWS keys). |
| Package manager | **pnpm** | Fast, strict about undeclared dependencies, and common in newer codebases. |
| Lint and format | ESLint (Next config, typescript-eslint, jsx-a11y) + Prettier | |
| Error monitoring | **Sentry** (milestone 6, free tier) | Common in postings, and catches real upload errors from visitors. |

**What this lets the résumé say:** Next.js, React, TypeScript, Tailwind CSS, shadcn/ui and Radix UI, TanStack Query, React Hook Form, Zod, Vitest, Playwright, GitHub Actions CI/CD, and AWS (S3, CloudFront, Route 53, ACM), all in one deployed, open-source project. The container backend adds its own stack on top.

**Considered and left out:**

| Option | Why not |
| --- | --- |
| Vite + React Router (a client-only SPA) | Simpler, but Next.js appears in far more postings, and an SPA serves the same empty HTML for every page. |
| Hosting on Vercel | Decided against (2026-12-06). Vercel would unlock all of Next.js (server rendering, ISR, image optimization) and deploy with no setup, but AWS appears in far more job postings, and setting up S3, CloudFront, Route 53 and ACM by hand is the point of the project. Splitting the frontend (Vercel) from the API (AWS) would also break the single-domain `/api` path through CloudFront and put caching in two places. |
| Next.js with a Node server on AWS (Lambda via OpenNext) | Would use more of Next.js, but nothing on the site needs runtime rendering: the portfolio pages are static and the aquarium data comes from the backend API. |
| CSS Modules | Would port the boards' CSS most directly, but Tailwind is what most teams use now. |
| MUI, Chakra UI, Mantine or Ant Design | Full component libraries with their own styling systems and a recognisable look. They'd fight Tailwind and the custom design, and add far more JS than the site needs. MUI does show up in many enterprise postings, but shadcn/ui is the common choice alongside Tailwind. |
| shadcn/ui for everything | The signature pieces (sliding nav tabs, avatar coin, timeline, tank, swimming fish) have no shadcn equivalent and stay hand-built. Hand-built custom components next to shadcn primitives is also what real product codebases look like. |
| Redux or Zustand | There is no shared client state worth a store: server data lives in TanStack Query, and the rest is local component state. Saying why you didn't need one is a good interview answer. |
| Storybook | Useful on large component libraries; overhead for ten components. Can be added later if wanted. |
| Motion (Framer Motion) | Every animation here is a CSS transition or keyframe, so a 30+ KB library isn't needed. |

**Static export limits to design around:** no route handlers, middleware or runtime rewrites; dynamic routes need every path known at build time; and `next/image` can't optimize at runtime (`images.unoptimized: true`, with images exported at the right sizes ahead of time). The plan below avoids all of these.

## Project layout

The frontend lives in `web/`, which keeps the repository root for the README, design files and docs.

```
web/
  next.config.ts             # output: 'export', images.unoptimized
  components.json            # shadcn/ui config: paths, Tailwind setup, icon library
  public/
    resume.pdf
    images/                  # avatar, company logos, project screenshots (pre-sized WebP)
  src/
    app/
      layout.tsx             # <html>, fonts, background, TopBar, Providers
      template.tsx           # wraps each page; re-mounts on navigation, so it runs the page slide
      providers.tsx          # 'use client': QueryClientProvider, MSW start in dev
      page.tsx               # About me
      experience/page.tsx
      projects/page.tsx
      contact/page.tsx
      aquarium/page.tsx      # static shell + the client-side <Aquarium />
      not-found.tsx
      sitemap.ts
      robots.ts
      opengraph-image.png
      globals.css            # Tailwind import, @theme tokens, base styles, keyframes, coin/tank/blur CSS
    components/
      layout/                # TopBar, Logo, NavTabs, PageSlide
      ui/                    # shadcn/ui components (CLI-generated, restyled) and small custom ones: Button, Badge, Chip, Panel, LinkRow, TextLink
      icons/                 # inline SVG icons as components
    features/
      about/                 # AvatarCoin, AquariumTeaser
      experience/            # SkillsList, Timeline, JobCard
      projects/              # FeaturedProject, ProjectCard
      aquarium/              # Aquarium, MonthPicker, Tank, SwimmingFish, FishList, AddFishForm, ClosedTankNotice
    content/                 # page copy as typed data, no JSX
      profile.ts
      experience.ts
      skills.ts
      projects.ts
      contact.ts
    api/
      schemas.ts             # Zod schemas for Tank, Fish and the upload form, mirroring the API contract
      client.ts              # fetch wrapper for /api: parses responses with the schemas, typed errors
      fish.ts                # TanStack Query hooks: useTanks, useFish, useAddFish
    lib/
      month.ts               # month keys, labels ("November 2026"), current month
      compressImage.ts
      usePrefersReducedMotion.ts
    mocks/                   # MSW handlers and sample fish
  tests/
    e2e/                     # Playwright
```

**Server and client components.** Pages are Server Components, rendered to HTML at build time from `src/content`. Only the parts that need the browser are client components (`'use client'`): NavTabs, PageSlide, AvatarCoin, AquariumTeaser and everything under `features/aquarium`. This keeps the JS shipped for the portfolio pages small, and it's the main Next.js concept interviewers ask about.

**Content as data.** All copy (jobs, bullets, skills, projects, contact links) lives in `src/content/*.ts` as typed arrays, and pages map over them. Adding a job means editing one file, not JSX. Highlighted phrases in job bullets (the bold metrics) are written as `**text**` in the data and rendered by a tiny helper as `<strong>`, so no HTML is stored in strings.

## Routes

App Router folders under `src/app/`:

| Path | Page | Notes |
| --- | --- | --- |
| `/` | About me | |
| `/experience` | Experience | |
| `/projects` | Projects | |
| `/contact` | Contact | |
| `/aquarium` | Aquarium, this month's tank | |
| `/aquarium?month=2026-11` | Aquarium, an earlier month | A query parameter, not `/aquarium/2026-11`: static export needs every path at build time, and months are added while the site is live. The month picker updates the URL, so a tank can be linked and the back button works. Unknown or future months fall back to this month. Reading `useSearchParams` needs a `<Suspense>` boundary in a static export. |
| anything else | Not found (`not-found.tsx`) | Same layout, a short message and a link home. Exported as `404.html`. |

Hobbies gets no route until it's added to the nav.

Every page exports Next.js `metadata` (title "Experience · K41 studio", description, Open Graph fields), with a title template in the root layout. Next.js scrolls to the top on each navigation by default.

## Visual style

How the site looks, as drawn on the v1 boards.

- **Theme:** dark only. Text `#F4F4F6`, muted text `#A1A1AA`.
- **Background:** deep sea, `design/background-deepsea.svg`, fixed in place. A blurred 1600×1000 SVG lit from above like water seen from below: dark teal at the top fading to near-black, a cyan surface glow with soft light shafts, midnight-blue, teal-green and indigo masses, and a few cyan and violet bioluminescent sparks near the bottom.
- **Accent:** coral `#FF7A45` (hover `#FF8F5E`), used sparingly: "K41" in the logo, the selected nav tab and its sliding bar, primary buttons (one per view at most, dark text), the current role's date and timeline dot, the Featured badge, the fish icon, link hover and every focus ring. Headings, chips and body text stay neutral.
- **Surfaces:** flat translucent panels (`rgba(255,255,255,.06)` fill, `rgba(255,255,255,.16)` border, 14px radius). Only the nav and the aquarium tank are frosted glass (`backdrop-filter: blur`).
- **Aquarium tank:** clear glass. The page background shows through, with a faint tint, a brighter rim, soft edge light and two diagonal glare streaks. Fish are photo cutouts with transparent backgrounds and a soft drop shadow.
- **Logo:** "K41" in Space Grotesk 700 (accent), with a smaller white "studio" on the baseline.
- **Type:** Space Grotesk for headings, Inter for body text. Any font change gets options shown first.
- **Spacing:** generous, with 48–56px before each page's main content. On About me, 24px between items in the text column and 72px between the text and the photo.
- **Phones (under 640px):** the nav tabs stay on one row that scrolls sideways, the page gutter is 20px, and grids fall to one column.
- **Page details:** Experience bullets are capped at about 70 characters per line. The Featured badge is only as wide as its text. Contact's four links (email, GitHub, LinkedIn, résumé) form a 2×2 grid. The About me aquarium teaser names the current month.

## Design tokens

Taken directly from the boards' `PAL_STYLE` and shared CSS. Names are spelled out instead of the boards' one-letter names. They go in Tailwind's `@theme` block in `globals.css`, which makes each one both a CSS variable and a utility class (`--color-accent` gives `bg-accent`, `text-accent`, `border-accent`; `--radius-md` gives `rounded-md`).

```css
@import "tailwindcss";

@theme {
  /* colour */
  --color-accent: #FF7A45;          /* boards: --a and --at */
  --color-accent-hover: #FF8F5E;
  --color-on-accent: #0A0A0F;
  --color-ink: #F4F4F6;             /* text */
  --color-heading: #FFFFFF;         /* boards: --p */
  --color-muted: #A1A1AA;
  --color-placeholder: #8B8B94;
  --color-paper: #0A0A0F;
  --color-page: #030B18;            /* shown behind the background SVG */
  --color-line: rgba(255,255,255,.16);
  --color-surface: rgba(255,255,255,.06);       /* boards: --glass and --s */
  --color-surface-hover: rgba(255,255,255,.12);
  --focus-ring: 2px solid var(--color-accent);

  /* type: the variables come from next/font */
  --font-heading: var(--font-space-grotesk), Inter, system-ui, sans-serif;
  --font-body: var(--font-inter), system-ui, sans-serif;

  /* shape */
  --radius-sm: 10px;   /* buttons, fields, logos */
  --radius-md: 14px;   /* panels, cards */
  --radius-lg: 18px;   /* tank */
  --radius-pill: 999px;

  /* layout */
  --container-page: 1120px;
  --breakpoint-phone: 640px;

  /* motion */
  --ease-out: cubic-bezier(.22,1,.36,1);
  --ease-in-out: cubic-bezier(.65,0,.35,1);
}
```

Page gutters are 32px (20px under 640px), and every interactive element is at least 44px tall.

**Class names stay readable.** Repeated combinations become components (`Button`, `Panel`, `Chip`), not long class strings copied across files. Variants are defined with cva, and `cn()` joins conditional classes.

Type sizes used on the boards: page title 40px (About me hero 48px), section heading 24px, card title 20px (featured project 30px), lead text 17px, body 15–16px, small 13–14px. Headings use Space Grotesk 600 with `letter-spacing: -0.02em`.

## Shared layout

The root `layout.tsx` renders the background, the sticky top bar and the page, inside a centred column (`max-width: 1120px`, 32px gutters). The layout stays mounted across navigations; `template.tsx` re-mounts for each page.

- **Background.** `background-deepsea.svg` as a file (not a data URI) with `background-size: cover` and `background-attachment: fixed`, falling back to `scroll` under 820px, where fixed backgrounds are janky on mobile browsers. Base colour `#030B18`.
- **TopBar.** `position: sticky`, with the two-layer progressive blur from the boards (`::before` strong blur fading out early, `::after` light blur reaching further), so content scrolls behind it with no hard edge.
- **Logo.** "K41" (Space Grotesk 700, accent) plus a smaller white "studio" on the baseline; 44px, 34px on phones. A `next/link` to `/`.
- **NavTabs** (client component). A frosted pill holding the five tabs as `next/link`s. `usePathname()` picks the current tab, which gets `aria-current="page"`.
  - **Sliding indicator.** One absolutely positioned element that moves to the active tab. Measure the active tab with `useLayoutEffect` (`offsetLeft`, `offsetWidth`) and animate `left` and `width` over .45s. Re-measure on resize (`ResizeObserver` on the nav) and after fonts load (`document.fonts.ready`). The boards remember the previous tab in `sessionStorage` because each board is a separate page. Here the layout stays mounted, so the indicator simply transitions from where it was. No storage is needed.
  - **Phones (under 640px).** Tabs stay on one row that scrolls sideways with a hidden scrollbar. Scroll the active tab into view on route change.
- **Page slide** (`template.tsx` + a client `PageSlide`). New content slides in from the right when the new tab is to the right of the previous one, and from the left otherwise (72px, .45s). Because the template re-mounts on every navigation, the CSS animation replays on its own. The direction compares the new tab's index with the previous one, kept in a ref in a small context provided by the layout. Off under reduced motion.
- **"Fit" pages.** About me and Contact fit on one screen, so their `<main>` is vertically centred in the space below the nav, falling back to normal flow when taller.

## Shared components

| Component | Notes |
| --- | --- |
| `Button` (shadcn) | Variants `primary` (accent fill, dark text, hover `#FF8F5E`) and `secondary` (translucent). Renders an external `<a>`, a `next/link` or a `<button>` from its props. Min height 44px. Optional leading icon. |
| `Chip` | Neutral pill for tech tags, 30px tall. |
| `Panel` | Translucent box: `--color-surface`, 1px `--color-line`, 14px radius. Used by job cards, project cards, contact rows, the teaser and the upload form. |
| `Badge` (shadcn) | "Featured": accent fill, only as wide as its text. |
| `LinkRow` | Contact row: icon, label and value. The icon turns accent on hover. |
| `TextLink` | Inline link with icon (Projects card links). |
| `Form`, `Input`, `Label` (shadcn) | shadcn's form components wire React Hook Form and Zod to labels, descriptions and error messages with the right ARIA attributes. Restyled with the focus style from the boards (accent border and 3px glow). |
| `ToggleGroup` (shadcn) | Single-choice group with arrow-key navigation, used for the month picker. |
| `Popover` (shadcn) | The fish name card. Radix opens it on click or tap; hover and focus open it too, through pointer and focus handlers. |
| `Sonner` toast (shadcn) | Upload success and failure messages, announced to screen readers. |
| Icons | **lucide-react** (shadcn's default icon set) for download, code, mail, file, play and chevrons. Custom SVG components for the fish and for the GitHub and LinkedIn logos, which Lucide doesn't include. `aria-hidden` unless they stand alone. |

Hand-built, with no library equivalent: Logo, NavTabs, PageSlide, AvatarCoin, Timeline and JobCard, Tank and SwimmingFish.

## Pages

### About me (`/`)

- Two-column hero (`auto-fit, minmax(320px, 1fr)`, 72px gap) that stacks on narrow screens.
- **Left:** heading "Hi, I'm Kai / Nice to meet you :)" (48px), intro paragraph (max 60ch), primary "See my experience" and secondary "Get in touch" buttons, and a definition list (Based in, Currently, Focus).
- **Right: AvatarCoin.** A 280px round photo that behaves like a coin.
  - Wiggles twice after load (`k41-wiggle`, 5s × 2). The first click stops the wiggle for good.
  - Click flips it (`rotateY(180deg)`, .8s) to a back face that plays a short muted `playsInline` video. Call `play()` as the flip starts, and flip back on the video's `ended` event or on a second click.
  - The rim is 15 stacked discs between the faces, so the edge shows mid-flip.
  - It's a `<button>` with `aria-pressed` and a label that changes ("Flip my photo to play a video" / "Stop the video and flip back").
  - Reduced motion: no wiggle, no flip animation (the face swaps instantly).
  - Until the video exists, the back shows a placeholder and flips back after 6s, as on the board.
- **AquariumTeaser.** A panel linking to `/aquarium`: fish icon, "{count} fish in {Month}'s tank", and "Visitors add their own. Release yours in the aquarium." The month is today's month. The count comes from the tanks query; while loading it reads "Fish in {Month}'s tank", and if the API fails the panel shows without a number rather than disappearing.

### Experience (`/experience`)

- Header: title "Experience", a primary "Download résumé" button (links to `/resume.pdf` with `download`), and the lead sentence.
- **Skills & tools.** Four rows (Languages, Frameworks, Cloud & data, Tools), each a 120px muted label followed by chips.
- **Timeline.** An `<ol>` with a dashed left border. Each item is a dot plus a `JobCard` panel: 44px logo, role, company and location, date range, bullets (max 70ch, metrics in white `<strong>`) and chips. The current role (no end date) gets the accent dot and an accent "Present" date.
- Dates are stored as `{ start: '2026-10', end?: '2024-05' }` and formatted as "Oct 2026 – Present", so "Present" is derived, not typed.

### Projects (`/projects`)

- Header: title and lead sentence.
- **FeaturedProject.** A wide card: image on the left (min 320px tall), and on the right the Featured badge, title (30px), description, chips and buttons ("Try the canvas" primary, "Code" secondary). Wraps to stacked on narrow screens.
- **ProjectCard grid.** `auto-fill, minmax(320px, 1fr)`, 36px gap. Each card: image, title, description, chips and text links ("Code", plus "See the aquarium" on the k41studio.com card, which is an internal `next/link`).
- Project images are placeholders on the boards. Until real screenshots exist, the card shows the same crossed placeholder pattern. Screenshots should be exported as WebP at 2× the display size, with `width`/`height` set to avoid layout shift and `loading="lazy"`.

### Contact (`/contact`)

- Title "Let's talk" and a line on what Kai is open to (copy still to be written).
- A 2×2 grid of `LinkRow`s: Email (`mailto:`), GitHub, LinkedIn and Résumé (PDF, with its size). External links open in the same tab, with `rel="noopener"` if `target` is ever added.
- The contact form on the board is hidden and is not built.

### Aquarium (`/aquarium`)

The one dynamic page. The route's HTML is a static shell (title, intro and an empty tank); the client-side `<Aquarium />` then fetches the data. Its JS is split into its own chunk, so the portfolio pages never download it.

- **Header.** Title "The Aquarium", the line "A new tank every month. Add your fish to this month's, or look back at earlier ones.", and a fish-icon count "{n} fish in {Month YYYY}".
- **MonthPicker.** Previous and next arrow buttons around a row of month chips ("Nov 2026 / this month, 7 fish"). The chips are a shadcn `ToggleGroup` (single choice), so arrow keys move between months and the selected one is announced. The arrows are disabled at the oldest and newest months. Picking a month sets `?month=2026-11` with `router.push`; this month is plain `/aquarium`.
- **Tank.** Clear glass: a faint gradient, a 3px `backdrop-filter` blur, a brighter rim, soft edge light and two diagonal glare streaks (`::before`). 520px tall, shorter on phones. It has `role="img"` and a label such as "November 2026 tank with 7 fish swimming".
  - **SwimmingFish.** Each fish is its uploaded PNG cutout with a soft drop shadow. An outer element swims left and right with the board's `swim` keyframes (flipping with `scaleX(-1)` at each wall), and an inner element bobs up and down. Each fish's height, width, speed and start offset come from a hash of its id, so a fish swims the same way on every visit and the tank doesn't reshuffle on re-render.
  - **Name card.** Hovering or focusing a fish (or tapping it on touch screens) shows a small panel: fish name and "added by {name}, {time ago}". It's a shadcn `Popover` anchored to the fish, with `updatePositionStrategy="always"` so it follows the moving fish; it closes with Escape. Fish are focusable buttons so keyboard users get the same card.
  - Archived months show an "Archived: {Month}" label in the tank.
  - **Reduced motion:** fish are placed at their positions and don't move.
  - **Performance:** animate only `transform` (convert the board's `left` keyframes to `translateX` with a CSS variable for the tank width), pause animations when the tab is hidden, and cap the number of fish animated at once (for example 40) until pagination exists.
- **FishList.** "Added in {Month}": a list of panels with the fish icon, name and "by {visitor}, {time ago}". This is also the text alternative to the tank for screen readers.
- **AddFishForm** (this month only).
  - A drop zone (`<label>` wrapping a visually hidden `<input type="file" accept="image/*">`) that also accepts drag and drop. "Drop a photo here, or browse. JPG, PNG or HEIC. One fish, side view works best."
  - After picking a photo: a preview row showing the file name and "2.4 MB → compressed to 180 KB", with a Replace button. Compression runs right away, in a worker, so the size is known before submit.
  - Fish name (required, max 20 characters) and Your name (optional). React Hook Form manages the fields, validated by the Zod schema through `@hookform/resolvers`. The backend enforces the same rules again, since the browser can be bypassed.
  - "Release into the tank" submits a `multipart/form-data` `POST /api/fish` through a TanStack Query mutation (`useAddFish`). While sending, the button is disabled with a spinner. On success, the list and tank refetch, the form resets, a toast confirms it and the new fish is briefly highlighted. On error, a toast and an inline message explain what went wrong (too large, rate limited, server error) and keeps the form filled in.
- **ClosedTankNotice** (earlier months, instead of the form). "The {Month} tank is closed. Its fish keep swimming here for good, but new fish can only go into this month's tank." with a primary button that goes to this month.

## Data and API

The frontend only calls relative `/api/...` paths, so all traffic goes through CloudFront (as the README specifies). In development, MSW answers `/api` in the browser. To try the real API locally, set `NEXT_PUBLIC_API_ORIGIN` to the site's domain and allow `http://localhost:3000` in the backend's CORS settings. (Next.js rewrites would be the usual dev proxy, but they aren't supported with static export.)

The aquarium has one tank per month, so the API lists the months and then the fish in one month. The full contract is in [BACKEND.md](BACKEND.md); how the backend implements it is up to the backend project. In short:

| Endpoint | Returns | Caching |
| --- | --- | --- |
| `GET /api/tanks` | `[{ month: "2026-11", count: 7 }, …]`, oldest first | Short TTL; refreshed on each new fish |
| `GET /api/tanks/:month/fish` | `[{ id, name, addedBy?, imageUrl, createdAt }, …]` | Past months cached indefinitely (they're closed); this month refreshed on each new fish |
| `POST /api/fish` | the created fish | not cached |

The frontend's copy of the contract lives in `web/src/api/schemas.ts`, and TypeScript types are inferred from it. Once the backend publishes an OpenAPI spec, these schemas can be generated from it (for example with `openapi-zod-client`) instead of written by hand, so the two can't drift apart:

```ts
import { z } from "zod";

export const MonthKey = z.string().regex(/^\d{4}-(0[1-9]|1[0-2])$/);   // "2026-11"

export const Tank = z.object({
  month: MonthKey,
  count: z.number().int().nonnegative(),
});

export const Fish = z.object({
  id: z.string(),
  name: z.string().trim().min(1).max(20),
  addedBy: z.string().trim().max(40).optional(),
  imageUrl: z.string(),            // CloudFront path built by the API from the S3 key
  createdAt: z.iso.datetime(),
});

export const NewFish = Fish.pick({ name: true, addedBy: true });   // the upload form's text fields

export type Tank = z.infer<typeof Tank>;
export type Fish = z.infer<typeof Fish>;
```

**Query keys:** `['tanks']` and `['fish', month]`. After a successful upload, invalidate both (`['fish', currentMonth]` only).

**Which month is "this month"** has to be decided by the server, in one time zone, or a visitor near midnight could upload into a closed tank. The frontend shows months from `/api/tanks` and treats the newest as open.

**Errors.** `api/client.ts` parses every response with its schema, and turns non-2xx responses (or a response that doesn't match the schema) into a typed `ApiError` (`status`, `code`, `message`). Pages show an inline message with a Retry button. A failed API call never breaks the portfolio pages: only the teaser and the Aquarium depend on it.

## Accessibility

- Semantic landmarks: one `<header>`, `<nav aria-label="Main">`, `<main>`, and a heading order that starts at `<h1>` on each page.
- A "Skip to content" link as the first focusable element.
- The shadcn components use Radix primitives, which handle focus, keyboard support and ARIA for the popover, toggle group and toasts. Restyling must keep their focus states visible.
- Every interactive element is at least 44px tall and shows the accent focus ring (`:focus-visible`, 2px, 2px offset).
- Colour contrast: body text `#F4F4F6`, muted `#A1A1AA` and coral `#FF7A45` all pass AA (4.5:1) on the dark background. Check again over the background's brightest spot, the surface glow at the top, which sits behind the top bar.
- `prefers-reduced-motion: reduce` turns off the page slide, nav slide, coin wiggle and flip, and fish swimming. One `usePrefersReducedMotion` hook covers the JS side.
- Images: real `alt` text for the avatar and company logos ("BrainRidge Consulting logo"); fish images are decorative inside the tank, since the list carries the names.
- Run `eslint-plugin-jsx-a11y` in CI and do one manual pass with VoiceOver and keyboard only before launch.

## Performance

- **Budget:** under about 130 KB of gzipped JS for the first load of a portfolio page (React and the Next.js runtime are most of it), LCP under 2s on a mid-range phone over 4G, CLS near 0.
- Keep the portfolio pages as Server Components, so their JS is little more than NavTabs, PageSlide and AvatarCoin. Load the image compression library with a dynamic `import()` only when a photo is picked.
- Fonts: `next/font` self-hosts and preloads them with `font-display: swap`, Latin subset only.
- Images: the avatar and logos at 2× resolution in WebP/AVIF with explicit sizes; the background SVG is small already.
- Next.js puts hashed assets under `/_next/static/`, so they can be cached for a year (`Cache-Control: public, max-age=31536000, immutable`). The HTML files are `no-cache`.

## SEO and sharing

- Static export gives every page its own pre-rendered HTML, so crawlers and link previews see the real content without running JS.
- Each page's `metadata` export sets a unique title, description and Open Graph fields. `app/opengraph-image.png` (1200×630) is the default share image.
- `app/sitemap.ts` and `app/robots.ts` generate `sitemap.xml` and `robots.txt` at build time.

## Deployment

1. `pnpm build` in `web/` writes the static site to `web/out/`: one HTML file per page (`index.html`, `experience.html`, …, `404.html`) plus `/_next/static/`.
2. `aws s3 sync out/ s3://<site-bucket> --delete`, with long cache headers on `_next/static/*` and `no-cache` on the HTML files.
3. Invalidate the HTML paths in CloudFront.

**Page paths on CloudFront.** A private S3 bucket doesn't map `/experience` to `experience.html` by itself. A **CloudFront Function** on the default (S3) behavior rewrites `/` to `/index.html`, and each known page path to its `.html` file. Any other path without a file extension goes to `/404.html`. Don't use CloudFront's custom error responses for missing pages: they apply to the whole distribution, so they would also replace the API's 403 and 404 responses on `/api/*`.

**CI/CD from milestone 0.** A GitHub Actions workflow runs lint, type-check, Vitest and Playwright on every push to `main`. From milestone 3 it also builds and deploys, using an IAM role through OIDC (no long-lived AWS keys).

## Testing

- **Unit (Vitest):** month helpers, date-range formatting, the bold-text helper, the fish position hash, the Zod schemas, `ApiError` handling.
- **Component (Vitest + React Testing Library):** NavTabs marks the right tab and updates on navigation; AvatarCoin toggles `aria-pressed` and flips back; MonthPicker disables arrows at the ends and updates the URL; AddFishForm validates the name, shows the compressed size, and handles success and error (with MSW). Client components are tested directly; Next.js navigation hooks are mocked.
- **End-to-end (Playwright, against the built static site):** click through all tabs; open `/aquarium?month=2026-09` directly; upload a fish against MSW; the phone viewport's nav scrolls sideways; an automated accessibility check on each page with `@axe-core/playwright`.

## Milestones

Each milestone ends in something deployable.

| # | Milestone | Done when |
| --- | --- | --- |
| 0 | **Scaffold** | Next.js + TypeScript + Tailwind app in `web/` with static export, using pnpm; shadcn/ui initialised with the site's tokens; ESLint, Prettier, Vitest, Playwright; tokens, fonts, background. A GitHub Actions workflow runs lint, type-check, tests and build on every push. |
| 1 | **Shell** | Root layout, TopBar, Logo, NavTabs with the sliding indicator, page slide, phone nav, skip link, 404 page. All five routes render a title. |
| 2 | **Portfolio pages** | About me (without the coin video or teaser count), Experience, Projects and Contact match the v1 boards at 1280px and 375px. Content lives in `src/content`. |
| 3 | **First deploy** | The static site is live on k41studio.com through S3 and CloudFront with the page-path CloudFront Function, deployed by GitHub Actions, replacing the "under construction" page. |
| 4 | **Aquarium UI on mocks** | MonthPicker, Tank with swimming fish, name cards, FishList, AddFishForm with compression, ClosedTankNotice, all against MSW. The About me teaser shows the mocked count. |
| 5 | **Aquarium on the real API** | The backend is deployed behind CloudFront's `/api/*` behavior, and the frontend talks to it. Errors and rate limits are handled. |
| 6 | **Polish** | AvatarCoin video, real project screenshots, Open Graph image, accessibility pass, Sentry, Lighthouse ≥ 95 on all four scores. |

Milestones 0–4 don't depend on the backend at all, so the portfolio can go live first.

## Open questions

1. **Month boundary.** Which time zone decides "this month" (UTC, or Toronto)?
2. **HEIC uploads.** The board says "JPG, PNG or HEIC". Only Safari can decode HEIC in the browser; Chrome and Firefox would need a ~1 MB decoder (`heic2any`). Options: lazy-load the decoder only for HEIC files, or drop HEIC from the accepted list (iPhones convert to JPEG when uploading from the photo picker in most cases).
3. **Upload limits.** One fish per visitor per day and a name filter are noted on the board. Both belong on the backend; the frontend only shows the error.
4. **Assets still missing:** the coin video, the résumé PDF, project screenshots, the Contact "open to" line, and the company logos exported from the boards at 2×.
5. **Hobbies.** Keep it out of the build entirely for now, or ship the route unlinked?
6. **API contract hand-off.** Agree the endpoints, field names and error format above with the backend project, ideally as an OpenAPI spec the frontend can generate its schemas from.
