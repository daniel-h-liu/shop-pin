# shop-pin!

shop-pin! turns the pins on an existing Pinterest board into shopping
decisions and good deals. Paste a public board link: every pin is read, each
purchasable piece in it is spotted, and one click searches for that exact
piece, showing the original at any price and cheaper look-alikes next to it.

No Pinterest account, no cropping screenshots by hand, no searching piece by
piece.

## What it does

1. **Reads the board.** Public boards (and `pin.it` short links), up to the
   50 most recent pins, with no Pinterest sign-in.
2. **Spots the pieces.** Gemini looks at each pin and lists every purchasable
   piece separately (an outfit becomes jacket, top, jeans, shoes, bag…), with
   a box around each one. Pins appear in a Pinterest-style collage one by one
   as they're read.
3. **Finds the piece.** Clicking a pin opens its pieces. **Search** crops that
   piece out of the photo and looks it up with Google Lens (plus eBay, when
   configured). Results arrive in two steps:
   - **First matches** in about 3 seconds, straight from Lens.
   - **Checked matches** a few seconds later: Gemini compares each result's
     photo with the pin and splits them into **The original** (judged to be
     the exact piece, shown at any price, even when the page lists no price)
     and **Cheaper look-alikes** (similar, may not be the exact piece,
     cheapest first, top 5).
   - Listings from resale sites (Poshmark, Depop, Mercari, Vinted, ThredUp,
     The RealReal, Grailed, …) are tagged **secondhand**; used eBay items show
     their condition.
4. **Opens anything in Google Lens.** Every pin, and every searched piece, has
   a free "Open in Google Lens" link for digging further.

Searching a piece uses one search from a free monthly SerpApi allowance that
every visitor shares, so the page always shows how many are left. Reading
boards and spotting pieces keep working when that allowance runs out.

## Tech spec

| Layer | What we use |
|---|---|
| App | Next.js 16 (App Router, Turbopack) · React 19 · TypeScript (strict) |
| Styling | Tailwind CSS 4; design tokens in `app/globals.css` |
| Fonts | Self-hosted `.woff2` via `next/font/local` (Gloock, Lato, Literata, DM Mono; all SIL OFL), see `app/fonts/README.md` |
| Board reading | Pinterest's logged-out web JSON endpoints, RSS fallback (`lib/pinterest/scrapeBoard.ts`) |
| Piece detection | Gemini `gemini-3.5-flash-lite` via `@google/genai`, structured JSON output, one call per pin, returns a bounding box per piece (`lib/vision/detectItems.ts`) |
| Photo comparison | Gemini again: the pin, a close-up crop of the piece, and up to 10 candidate thumbnails in one call; scores type, color, pattern, and whether it's the exact product (`lib/vision/verifyMatches.ts`) |
| Visual search | SerpApi Google Lens (`engine=google_lens`), sent a crop of the piece served from `/api/crop` (`lib/retailers/googleLens.ts`) |
| Marketplace search | eBay Browse API: search by image (base64 crop) with a text-search top-up, Buy It Now only; OAuth client credentials (`lib/retailers/ebay.ts`, `lib/retailers/ebayAuth.ts`) |
| Image processing | `sharp` (crops and resizes, `lib/crop.ts`) |
| Bot check | Cloudflare Turnstile, verified server-side with action and hostname checks (`lib/turnstile.ts`) |
| Jobs and queues | In-memory job store and TTL caches (`lib/pipeline/`), `p-queue` pacing for Gemini and searches |
| Streaming | Item searches stream NDJSON: one line for first matches, one for the final result |
| Validation | `zod` for Gemini responses |
| Tests | Vitest (`tests/`) |
| Hosting | Render free web service (`render.yaml`), health check `/api/health` |

## How it works

```
Board link
   │  POST /api/board  (Turnstile-checked) → jobId
   ▼
Read board            lib/pinterest/scrapeBoard.ts — ≤50 public pins
   ▼
Spot pieces           lib/vision/detectItems.ts — 1 Gemini call per pin, paced to
   │                  GEMINI_RPM (default 15/min, the free tier). Each piece gets
   │                  a type, colors, pattern, search text and a bounding box.
   │                  The page polls GET /api/board/[jobId]/status every 1.5 s.
   ▼
Search a piece        POST /api/board/[jobId]/search {pinId, itemId}  (on click)
   │  Google Lens ← public URL of the piece's crop (GET /api/crop?src&box)
   │  eBay        ← the crop as base64 (when keys are set)
   │  → streams first matches
   ▼
Compare photos        lib/vision/verifyMatches.ts — 1 Gemini call; this request
   │                  jumps ahead of pin reading in the Gemini queue
   ▼
Split and rank        lib/pipeline/rank.ts — the original (any price) + cheaper
                      look-alikes, cheapest first, top 5 → streams final result
```

Details worth knowing:

- **Crops need a public address.** SerpApi fetches the crop from this
  server, so the per-piece crop only works when the app is reachable on the
  internet (on Render it uses `RENDER_EXTERNAL_URL`; elsewhere set
  `PUBLIC_BASE_URL`). Locally, Lens searches the whole pin photo with the
  piece's description as a text hint, which is less precise. `/api/crop`
  only crops Pinterest images (`i.pinimg.com`).
- **Cost per board:** 1 Gemini call per pin, automatically. Per piece you
  search: 1 SerpApi search, 1 Gemini call, and eBay calls (free) when
  configured. Repeat searches are cached for about an hour and cost nothing.
- **Limits:** at most `MAX_SEARCHES_PER_BOARD` (default 30) paid searches per
  board. Remaining SerpApi searches come from SerpApi's free account endpoint
  (`GET /api/usage`).
- **Errors say why.** External failures become a `ServiceError`
  (`lib/errors.ts`) with a kind (`quota`, `rate_limit`, `auth`, `timeout`, …)
  and a plain-English message. If Gemini's daily quota runs out mid-board,
  the remaining pins are marked "not read yet" with a retry button.
- **Not used:** Google Shopping text search (`lib/retailers/serpapi.ts`) and
  Amazon via Rainforest (`lib/retailers/rainforest.ts`, no free tier) are kept
  but left out of the adapter list in `lib/retailers/index.ts`. Text search
  gave off-target results and cost a second paid search.
- **API-only input:** `POST /api/board` also accepts `{ imageUrls: [...] }`
  instead of a board link; the site itself doesn't offer this.

## Quick start

```bash
npm install
cp .env.local.example .env.local   # fill in keys (see below)
npm run dev                        # http://localhost:3000
```

## Keys

| Key | Needed? | Notes |
|---|---|---|
| `GEMINI_API_KEY` (+ optional `GEMINI_MODEL`, `GEMINI_RPM`) | **Required** | Piece detection and photo comparison. Free tier at [aistudio.google.com](https://aistudio.google.com/apikey). |
| `SERPAPI_KEY` | **Required for search** | Google Lens. Free plan: 250 searches a month, shared by all visitors. |
| `EBAY_APP_ID` + `EBAY_CERT_ID` | Optional | eBay Browse API production keyset (App ID / Client ID and Cert ID / Client Secret) from developer.ebay.com → Application Keys. Free (default 5,000 calls a day). If eBay doesn't allow image search for the account, text search is used. |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` + `TURNSTILE_SECRET_KEY` (+ `TURNSTILE_HOSTNAMES`) | **Required in production** | Cloudflare Turnstile. Leave unset locally; the check is then skipped on both client and server. The site key is read at build time. |
| `MAX_SEARCHES_PER_BOARD` | Optional (default 30) | Paid searches one board may spend. |
| `PUBLIC_BASE_URL` | Optional (automatic on Render) | The site's public `https://` address, for Lens crops. |
| `RAINFOREST_API_KEY` | Optional, off by default | Amazon via Rainforest; also needs uncommenting in `lib/retailers/index.ts`. |

Keys are read from `process.env` only. `.env.local` is git-ignored.

## Deploying (Render, free)

`render.yaml` describes one free web service: `npm ci && npm run build`, then
`npm start`, health check `/api/health`, Node 22.

1. In Render, create a web service from this repo (or **New → Blueprint** to
   use `render.yaml`). A manually created service needs the build/start
   commands and environment variables entered by hand.
2. Set `GEMINI_API_KEY`, `SERPAPI_KEY`, the Turnstile keys and
   `TURNSTILE_HOSTNAMES` (your `*.onrender.com` host; add the same host to the
   Turnstile widget in Cloudflare). eBay keys are optional.
3. Every push to `main` redeploys.

Free-plan behavior: the service sleeps after about 15 idle minutes and takes
roughly 30–60 s to wake. Boards in progress live in memory, so a sleep,
redeploy, or page refresh drops them (run the board again).

## Scripts

```bash
npm run dev     # dev server
npm run build   # production build
npm start       # serve the production build
npm test        # Vitest suite
npm run lint    # ESLint
npm run smoke   # live check over 3 sample images: detects pieces and searches
                # the first piece of each (uses ~3 SerpApi searches)
```

## Known limits

- Public boards only, 50 most recent pins.
- Pinterest's logged-out endpoints are undocumented and may change.
- One server process: job state and caches are in memory. Running more than
  one instance would need a shared store (for example Redis).
- Refreshing the page loses the board in progress.

Not affiliated with Pinterest, Google, or eBay.
