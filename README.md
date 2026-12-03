# Korede Odubanjo — portfolio

Personal site for Korede Odubanjo, a software engineer at BNB Chain who also grows audiences with short-form content. It covers his experience at BNB Chain, Pudgy Penguins and FryingPan, and five projects with code and demo videos.

Built with Next.js (App Router), TypeScript, Tailwind CSS v4 and shadcn/ui. Motion drives the scroll and hover animations and Lenis handles smooth scrolling. Both turn off when the visitor prefers reduced motion. The page is fully static.

The look is a painted night sky: stars, a moon, clouds lit from below, layered hills and a cottage with its window lit. It's all hand-drawn SVG and CSS in `src/components/scene/`, with no image assets. Stars and fireflies come from a seeded generator (`src/lib/scene.ts`), so the server and the browser draw the same sky. Fonts are Fraunces (headings), Nunito (body) and Caveat (handwritten notes), all from Google Fonts. Colours are CSS variables at the top of `src/app/globals.css`.

## Run it

```bash
pnpm install
pnpm dev        # http://localhost:3000
pnpm test       # content and link checks (Vitest)
pnpm typecheck
pnpm lint
pnpm build
```

## Editing content

All copy lives in `src/content/`:

- `profile.ts`: intro, about (and the phrases underlined in it), stats and socials
- `experience.ts`: roles and dates
- `projects.ts`: the project cards
- `links.ts`: every project URL in one place
- `navigation.ts`: the nav links, in page order

### Changing a project link

Edit the value in `src/content/links.ts`. Only `https://` links are used, and an empty string hides the code button or the live address.

### Adding a link or demo to any card

Each project in `projects.ts` takes optional `links.live`, `links.code`, `demo` and `screenshots`. A card shows only the buttons it has data for. There is no live site button: `links.live` only names the preview frame's address bar. Without a demo or screenshots it shows a "demo coming soon" panel instead, with the project's `keyFacts` if it has any. `codePrivate` replaces the code button with a short note explaining why the code isn't shared.

`missingPieces()` in `src/lib/projects.ts` lists what a card still lacks.

## Media

Demos are H.264 (High profile, yuv420p) with the `moov` atom at the front (faststart). They're capped at 1280px wide and 30 fps, and each has a WebP poster. A video only loads when its dialog opens. Screenshots are WebP and served through `next/image`.

To regenerate everything from the original recordings:

```bash
scripts/prepare-media.sh <source-media-dir> [avatar-dir]
```

`source-media-dir` holds the original `*.mp4` and `*.png` files, plus `portfolio-assets/{saff,kikou,meme-monitoring-system}/`. `avatar-dir` is optional and holds the profile photo and company logos. The script needs `ffmpeg` and `ffprobe`.

## Deploying

The site deploys on Vercel from `main` to https://korede-odubanjo.vercel.app. Commits must be authored by Korede's GitHub identity, or Vercel blocks the deploy.

The address is `SITE_URL` in `src/content/links.ts`, and metadata, the canonical link and link previews are built from it. The first domain, portfolio-red-iota-81.vercel.app, still points at the project, and `next.config.ts` permanently redirects it to the same path on the new address.
