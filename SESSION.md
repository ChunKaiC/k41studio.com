# Session Log

Newest first. Only the latest entry is loaded as context for the next session (see `CLAUDE.md`).

## 2026-12-01

Design canvas: https://claude.ai/artifact/9yMrMrrhu1qyVBfmq92QnN (private).

- **README:** added a "Visual style" section recording the current look.
- **Look:** blue light-sweep background (`design/background-sweep.svg`, inlined in the boards), glass panels, vivid coral `#FF7A45` accent used sparingly (logo, selected tab, primary buttons, "Kai", the current job, Featured badge, hover and focus).
- **Site-wide:** sticky nav with a gradual blur behind it, direction-aware page slides, headings aligned on every page, 96px bottom padding. Hobbies is hidden from the nav but kept on the canvas.
- **About me:** résumé content and grouped skills. The avatar is a 3D coin with a silver rim: it wiggles every 5s until first clicked, flips to a video placeholder, and flips back when the video ends or on click.
- **Experience:** BrainRidge, Uncaught Exception, Spurry, Tenthline and Code Ninjas, each with its logo, plus an "At a glance" box.
- **Projects:** k41studio.com, Scribble, Distributed Key-Value Store, Restify.
- **Contact:** email, GitHub, LinkedIn, résumé, time zone (phone and citizenship left off).
- **Aquarium:** clear glass tank with real fish photo cutouts (Wikimedia, CC BY-SA, credited), a photo-upload form, and the recent-fish list under the tank.
- **Lesson:** images on a Design canvas must be uploaded as assets and referenced by `/_blob/<id>`.
- **Still placeholders:** BrainRidge details, the coin video, project code links, the Contact intro and reply time.
- **Open issue:** grey subtext is hard to read over the bright part of the background.

## 2026-11-30

- Removed the colour palette feature; all boards use one fixed colour set through CSS variables.
- Switched to a dark, glass look and added a coral accent (with an "Accent options" board comparing alternatives).
- Nav tabs show state by colour plus a sliding accent bar; no brackets.
- Added the user's `avatar.jpg` to About me as a canvas asset.
- **Lesson:** reload the canvas after Claude publishes and before editing there, or the two versions overwrite each other.

## 2026-11-21

- Created the "Portfolio Sketches" Design canvas with low-fi wireframes: About me, Experience, Projects, Contact, Hobbies and Aquarium, linked by a working nav.
- The Aquarium has monthly tanks with animated fish, an "Add a fish" panel and a recent-fish list.
- Added a Logo board; option A (Baseline: large "K41", smaller "studio") is the nav logo.
- Pages fill the screen with the header at the top.
- Open aquarium questions: a fish cap, a per-visitor rate limit and name moderation.

## 2026-10-26

- Added a placeholder `index.html` ("under construction") for the S3 bucket.
- Installed AWS CLI 2.38.5 and SAM CLI 1.170.0. Node.js 24.19.0 and Angular CLI 21.2.20 were already installed. Docker is still needed for `sam local start-api`.

## 2026-10-21

- Restarted the repo as a portfolio site for learning Angular and AWS; architecture is in `README.md` (CloudFront, private S3, TypeScript Lambdas behind API Gateway, DynamoDB, deployed with SAM).
- Registered `k41studio.com` in Route 53 and renamed the GitHub repo to `ChunKaiC/k41studio.com`.
- AWS account on a paid plan with $100 credits and a $20 budget; MFA on the root user.
- Created `TODO.md`, `SESSION.md` and `CLAUDE.md`.
