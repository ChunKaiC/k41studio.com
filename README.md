# k41studio.com

Personal portfolio website, built to learn Next.js and React, containers, and AWS, with tools common in job postings so the project itself supports job applications.

## Pages

| Tab | Type |
| --- | --- |
| About Me | Static |
| Experience | Static |
| Projects | Static |
| Contact | Static |
| Hobbies | Static. Designed but left out of the site for now: no nav tab links to it. |
| Aquarium | Dynamic: visitors upload a photo of a fish they caught, and it swims around the screen. Fish persist. There is a new tank each month: visitors add fish to this month's tank, and earlier months stay viewable but closed. |

## Architecture

```mermaid
flowchart LR
    User((User)) -->|k41studio.com| R53[Route 53]
    R53 -->|alias record| CF[CloudFront]
    CF -->|pages and assets| S3[(S3, private<br/>Next.js static export)]
    CF -->|/api/*| API[Backend<br/>containers on AWS]
```

- **Domain:** `k41studio.com`, registered and DNS-hosted in Route 53. Alias records point the root domain and `www` to CloudFront. The HTTPS certificate comes from ACM in us-east-1.
- **Frontend:** Next.js (App Router) with React, TypeScript and Tailwind CSS, built as a static export (one HTML file per page) and hosted in a private S3 bucket that only CloudFront can read. A CloudFront Function maps page paths like `/experience` to their HTML files. GitHub Actions builds and deploys it. The full plan, including the visual style, is in [docs/FRONTEND.md](docs/FRONTEND.md).
- **Backend:** runs in containers on AWS. The API contract is in [docs/BACKEND.md](docs/BACKEND.md).
- **CDN:** CloudFront is the only intended way in, for the site and the API. The frontend calls the API through relative `/api/...` paths on the same domain, and a CloudFront behavior routes `/api/*` to the backend.

## Future work

- **Image quality:** check whether browser compression makes fish look bad in the aquarium, and tune the target size.
- Backend items are in [docs/BACKEND.md](docs/BACKEND.md#future-work).
