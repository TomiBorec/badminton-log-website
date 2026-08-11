# Scorius — Marketing site

Marketing website for **Scorius** (formerly Badminton Log) — the multi-sport score keeper for iPhone, iPad, and Apple Watch that keeps score across badminton, tennis, basketball, football and golf.

The site URL — `badmintonlog.com` — is preserved while the brand transitions.

Stack: Next.js 16 (App Router) · React 19 · TypeScript · Tailwind v4, deployed to
Cloudflare via the OpenNext adapter.

## Pages

- `/` — landing: hero, sport switcher, features, how-it-works, privacy band, CTA
- `/features` — feature detail blocks + per-sport rules table
- `/support` — FAQ accordion + contact card
- `/accessibility` — supported accessibility features
- `/privacy` — privacy policy
- `/terms` — terms of use
- `/imprint` — imprint

## Signature interactions

- **Sport switcher** — a single `data-sport` attribute on `<html>` re-tints every
  `--accent*` token (per-sport, light + dark) and swaps the live device-mock content.
  Persisted to `localStorage['scorius-sport']`. The accent props are registered with
  `@property` so Chromium repaints them on attribute change.
- **Live-match engine** — `src/hooks/useMatch.ts` is a per-sport state machine (badminton
  rally cap, tennis 0/15/30/40/AD + sets, basketball clock + 2/3-pointers, football count-up
  halves, golf strokes/holes) driving the iPhone, Watch and Live-Activity mocks.
- **Theme** — light/dark toggle, `localStorage['scorius-theme']`, defaults to
  `prefers-color-scheme`. Both theme and sport are applied pre-paint by an inline bootstrap
  script in `app/layout.tsx`.

The design system (tokens, devices, layouts) lives in `src/app/globals.css`. UI type is the
platform system face (SF Pro on Apple devices) — no webfont, so optical sizing and tracking
tables come for free; only JetBrains Mono, which carries the scoreboard numerals, is loaded
via `next/font`.

Motion uses `src/lib/spring.ts` — springs in Apple's damping/response parameterisation, plus
momentum projection and rubber-banding. Gesture-driven UI (sport switcher, nav sheet) animates
from its current on-screen value so it can be grabbed and reversed mid-flight.

## Develop

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Build

```bash
npm run build
```

Compiles and prerenders into `.next`. This is **not** a static export — there is no
`output: 'export'` in `next.config.ts`, so `next build` alone does not produce a
deployable directory.

The deployable bundle is produced by the OpenNext adapter, which reads `.next` and writes
`.open-next`:

```bash
npx opennextjs-cloudflare build
```

## Deploy

Deployed automatically by **Cloudflare** on every push to `main`.

`wrangler.toml` is the source of truth for the output location:

| Setting | Value | Where it's defined |
|---|---|---|
| Worker / project name | `scorius` | `wrangler.toml` |
| Build output directory | `.open-next` | `wrangler.toml` (`pages_build_output_dir`) |
| Build command | `npx opennextjs-cloudflare build` | Cloudflare dashboard |
| Root directory | `/` | Cloudflare dashboard |
| Node version | 20 | Cloudflare dashboard |

The dashboard build command must be the OpenNext one above — `npm run build` on its own
leaves `.open-next` empty.

Live URL: https://badmintonlog.com
