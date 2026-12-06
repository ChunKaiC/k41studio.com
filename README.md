# k41studio.com

Personal portfolio website, built to learn Angular, TypeScript on AWS Lambda, and AWS.

## Pages

| Tab | Type |
| --- | --- |
| About Me | Static |
| Experience | Static |
| Contact | Static |
| Hobbies | Static. Designed but left out of the site for now: no nav tab links to it. |
| Aquarium | Dynamic: visitors upload a photo of a fish they caught, and it swims around the screen. Fish persist. |

## Visual style

Work in progress. The wireframes are on the "Portfolio Sketches" Design canvas, and the style will be locked down later.

- **Tried: forest palette** (from a second reference the user supplied). Hex values are estimated from the image:

  | Name | Hex | Used for |
  | --- | --- | --- |
  | Iron Forest | `#36504C` | Background base (with darker `#2C423F`, `#1A2624` and `#111A18`) |
  | Slate Harbor | `#6A9394` | Background bands |
  | Powdered Sky | `#B5CACB` | Muted text, the light glow at the bottom of the background |
  | Rust Ember | `#C24A10` | Accent fills (primary buttons with white text, badge, timeline dot); `#E8743A`, a lighter tint, for accent text and lines so it passes 4.5:1 on the dark green; `#A9400E` for button hover |
  | Frosted Pebble | `#DBDDD9` | Text, lightened to `#E8EAE6` for headings and body |
  | Urban Steel | `#949494` | Form placeholder text |

  Sketch notes are a soft ember `#E8A47E`, and the background glow has a warm ember touch `#D9A27F`.
- **Tried: forest light-sweep SVG**, saved at `design/background-sweep-forest.svg`. The same S-curve shapes, recoloured to the forest palette.
- **Tried: nautical palette** (from the user's first palette reference; hex values estimated). Hex values are estimated from the image:

  | Name | Hex | Used for |
  | --- | --- | --- |
  | Harbor Navy | `#1C3640` | Background base (with darker `#13262E` and `#0B171C`) |
  | Sea Cliff Blue | `#577680` | Background bands |
  | Driftwood Gray | `#A1A9AC` | Muted text, the light glow at the bottom of the background |
  | Signal Coral | `#E05E50` | Accent fills (primary buttons, badge, timeline dot); `#F07A6C`, a lighter tint, for accent text and lines so it passes 4.5:1 on navy |
  | Sailcloth Cream | `#F5F1EB` | Headings and body text |
  | Weathered Rope | `#DBC6BA` | Handwritten sketch notes, a warm highlight in the background |

  Text on coral buttons is near-black navy `#0B1418`.
- **Tried: nautical light-sweep SVG**, saved at `design/background-sweep-nautical.svg`. The same S-curve shapes as the blue sweep below, recoloured to the palette: a navy base, sea-cliff-blue bands, a driftwood glow rising from the bottom with a touch of rope.
- **Background: deep sea** (current), saved at `design/background-deepsea.svg` and inlined in the boards as a base64 data URI. A 1600×1000 SVG of blurred shapes, fixed in place, lit from above like water seen from below the surface:
  - a vertical base from dark teal `#0A3448` at the top through `#05192B` to near-black `#010309`;
  - a surface glow at the top (`#5FD4D9` → `#1F8FA6`) with four soft light shafts slanting down (`#9FE8EC`, fading out);
  - a midnight-blue band `#0C2A6B` across the middle, a teal-green current `#0B5C63` on the right and an indigo-violet mass `#1E1A5E` at the lower left, so it isn't all one blue;
  - the abyss darkening at the bottom, with a few blurred bioluminescent sparks in cyan `#5EF2E6` and violet `#9B7CFF`.

  The teals and cyans are the complement of the coral accent, so coral still stands out; the violet and indigo keep it from reading as one colour.
- **Tried: blue light-sweep SVG** (the background before deep sea), saved at `design/background-sweep.svg`. It is drawn to match the diagonal bands in a reference image the user supplied. It's a 1600×1000 SVG of blurred shapes (`feGaussianBlur`) on a black-to-navy diagonal base, scaled with `background-size: cover` and fixed in place. Every band's edge is drawn with S-curves (cubic Béziers), so they bend like brush strokes rather than running straight. Back to front:
  - a deep blue field (`#0E3FA8`, `#1652C8`) whose upper edge runs diagonally down to the right;
  - a navy band (`#10287E`) sweeping from the top edge to the right edge, with a lighter steel-blue streak (`#2A5C9E`) along its right side;
  - a near-black diagonal streak (`#000207`) separating the two;
  - a wide teal-cyan glow rising from the bottom (`#B4E8F2` → `#4AAEE0` → `#1C6CC8`).

  The boards inline it as a base64 data URI in the `.page` rule.
- **Tried: blue light-sweep gradient**, a pure-CSS approximation of the same reference. A mesh gradient in one colour family: a diagonal `linear-gradient(150deg)` base from black (top-left) to deep navy `#06155A` (bottom-right), with radial glows on top: a bright cyan-white glow rising from the bottom (`rgba(165,230,255,.9)` fading through `rgba(56,170,240,.55)`), royal blue `rgba(37,99,235,.85)` on the left, navy `rgba(30,58,160,.75)` upper right and a softer blue band on the right edge. The dark area between them reads as a diagonal sweep of light. Blue complements the coral accent. `background-attachment: fixed`. Search terms: "dark blue gradient blur", "blue light leak background".
- **Tried: blue-teal mesh gradient.** Blue and teal are the complements of the coral/orange accent. A deep navy-black base (`#050A14`) with layered `radial-gradient` orbs that fade to transparent: royal blue `rgba(37,99,235,.55)` top-left, teal `rgba(13,148,136,.5)` top-right, deep navy `rgba(30,58,138,.65)` bottom-right, cyan `rgba(6,182,212,.3)` bottom-left, and a faint coral glow `rgba(255,143,112,.10)` near the centre to tie it to the accent. `background-attachment: fixed`.
- **Tried: black rustic brick wall.** A repeating SVG tile (480×168px) of near-black charcoal bricks in running bond, with some bricks slightly warm, on faint grey mortar. Two `feTurbulence` noise layers give it a grainy, worn surface. On top are a warm light from above (`rgba(255,170,120,.10)`) and a dark vignette at the edges. `background-attachment: fixed` keeps it in place while content scrolls. Search terms: "dark brick wall background", "black brick texture".
- **Previous background: mesh gradient** (also called an aurora or blurry gradient). A near-black base (`#07070B`) with soft, blurred colour orbs drawn as layered `radial-gradient`s that fade to transparent: violet top-left, blue top-right, pink bottom-right, orange bottom-left and a faint teal in the middle. Like a macOS wallpaper.
- **Components: glassmorphism.** Frosted, see-through panels: a translucent white fill (`rgba(255,255,255,.06)`), a thin light border (`rgba(255,255,255,.16)`), `backdrop-filter: blur(20px) saturate(160%)`, an inner top highlight and a soft drop shadow.
- **Aquarium tank: clear glass.** No solid fill: the page background shows through, with only a faint white-to-blue tint and a light 3px `backdrop-filter` blur. A brighter rim (`rgba(255,255,255,.28)` border), soft light along the left and right edges and two diagonal glare streaks over the front. Nothing else is inside the tank except the fish, which are photo cutouts with transparent backgrounds and a soft drop shadow, not drawings. The wireframe uses sample photos from Wikimedia Commons (CC BY-SA 4.0, credited under the tank); the real site will show visitors' uploaded fish.
- **Theme:** dark mode first. Text is white or near-white (`#F4F4F6`), and muted text is `#A1A1AA`. (The palette tries used cream `#F5F1EB` with driftwood `#A1A9AC`, and pebble `#E8EAE6` with powdered sky `#B5CACB`.)
- **Accent: vivid coral `#FF7A45`** (current, restored; was a softer `#FF8F70`, and Signal Coral `#E05E50` and Rust Ember `#C24A10` were tried with the palettes). Used for "K41" in the logo, the selected nav tab, the sliding bar under it and the focus ring. Hover shows a faded mix of it. To make it pop on the blue background, "K41" and the selected tab have a soft coral glow (`text-shadow`), and the sliding bar is wider with a double glow. It is used sparingly elsewhere: primary buttons (coral fill, dark text, soft glow; one per view at most), the fish icon wherever the interface shows one (About me teaser, Aquarium count and fish list; visitors' photos bring the other colours), the current role's "Present" date and timeline dot, the Featured badge, link and contact-row hover, field focus and every focus ring. Headings, filter pills, chips and body text stay neutral. Violet `#A78BFA`, Aqua `#5EEAD4` and Amber `#FBBF24` were also considered.
- **Logo:** "K41" in Space Grotesk 700 (accent colour), with a smaller white "studio" on the baseline.
- **Type:** Space Grotesk for headings, Inter for body text. **Tried: Recursive** as a single family (casual style for headings, plain for body, monospace for dates); rejected.
- **Spacing:** generous. Gaps between sections, items and inside panels are about 1.5× the first wireframes, with 48–56px before each page's main content. On About me the text column has 24px between items and 72px between the text and the photo.
- **Phones (under 640px):** the nav tabs stay on one row that scrolls sideways instead of wrapping into a tall block, the page gutter drops to 20px, and grids fall to one column.
- **Page details:** Experience bullets are capped at about 70 characters per line. The Projects "Featured" badge is only as wide as its text. Contact's four links (email, GitHub, LinkedIn, résumé) form a 2×2 grid. The About me aquarium teaser names the current month, from today's date.
- **Tried: "v2" redesign.** This month's fish swimming across the About me hero behind a large greeting, Experience and Contact without panels, and larger page titles. Rejected: the site is a portfolio first, so the hero stays about Kai and the aquarium stays secondary (its own tab plus a small teaser).

Search terms for references: "mesh gradient dark", "aurora background", "glassmorphism dark UI".

## Architecture

```mermaid
flowchart LR
    User((User)) -->|k41studio.com| R53[Route 53]
    R53 -->|alias record| CF[CloudFront]
    CF -->|static assets| S3[(S3, private<br/>Angular app)]
    CF -->|images| IMG[(S3, private<br/>fish images)]
    CF -->|/api| APIGW[API Gateway<br/>HTTP API]
    APIGW -->|GET /fish| LGET[Lambda<br/>listFish]
    APIGW -->|POST /fish| LPOST[Lambda<br/>createFish]
    LGET --> DDB[(DynamoDB<br/>fish metadata + image key)]
    LPOST --> DDB
    LPOST -->|upload| IMG
```

- **Domain:** `k41studio.com`, registered and DNS-hosted in Route 53. Alias records point the root domain and `www` to CloudFront. The HTTPS certificate comes from ACM in us-east-1.
- **Frontend:** Angular, hosted in S3
- **Backend:** TypeScript (Node.js) Lambda functions behind API Gateway (HTTP API), one per endpoint. The functions run outside a VPC and reach S3 and DynamoDB through IAM permissions.
- **Storage:** Fish images go in S3. DynamoDB holds each fish's metadata plus its S3 object key (not a full URL).
- **CDN:** CloudFront is the only intended way in, for static assets, images and the API (`GET` and `POST`). The Angular app calls the API through relative `/api/...` paths on the same domain, so its traffic always goes through CloudFront. A CloudFront behavior routes `/api/*` to API Gateway. API Gateway's public `execute-api` URL is left open, since direct access is acceptable. Both S3 buckets are private and readable only by CloudFront. Images are cached indefinitely, since fish can't be modified. The cached `GET /fish` response is refreshed whenever a new fish is added.
- **Aquarium:** Each fish is a PNG bouncing around the screen. `GET /fish` returns all fish in one response.
- **Deployment:** AWS SAM. One template defines the functions, API Gateway and their permissions, and `sam deploy` ships them. `createFish` needs a timeout above the 3-second default, and the `cloudfront:CreateInvalidation` permission to refresh the cached `GET /fish` after each upload.
- **Debugging:** CloudWatch Logs

### Upload flow

The browser compresses the image to a target size before uploading. The image then goes through CloudFront and API Gateway to the `createFish` Lambda, so all errors are handled in one place on the backend. Lambda caps request payloads at 6 MB, so the function also enforces its own maximum size (the browser compression can be bypassed).

1. The Lambda writes the fish to DynamoDB with the default image key, pointing to a default fish image in S3. If that fails, it returns an error.
2. The Lambda uploads the image to S3. If that succeeds, it updates the fish's image key to the uploaded object.

If the upload fails or the function times out partway through, the fish keeps the default image. Metadata shows on hover, so the uploader can still find their fish.

## Learning choices

Parts of this design are deliberately more involved than a portfolio site needs. The simpler alternatives:

| Learning choice | Simpler alternative |
| --- | --- |
| Uploads go through the backend | S3 presigned URLs: the browser uploads directly to S3, with no 6 MB payload limit |
| API Gateway in front of Lambda | Lambda function URLs as CloudFront origins, if routing, throttling and auth aren't needed |

The original design (Spring Boot on two EC2 instances across two AZs, behind an internet-facing ELB in a VPC with gateway endpoints) is in this README's git history.

## Future work

- **Image quality:** check whether browser compression makes fish look bad in the aquarium, and tune the target size
- **Fish modification and deletion:** needs an auth model (admin, uploader) and cache invalidation
- **Pagination and virtual scrolling:** newest-first, cursor-based pages (`GET /fish?before=<createdAt>&limit=N`), with DynamoDB partition key `FISH` and sort key `createdAt#fishId`. Pages with a cursor are cached forever, and only page 1 is refreshed. The tab renders fixed-height blocks of fish, unrenders blocks out of view, and lazily fetches the next block.
- **Moderation:** AWS Rekognition to screen uploaded images.
- **AWS WAF:** body-size and per-IP rate-limit rules at the edge, to stop oversized or spam uploads before they reach the backend
