# Sanjid R Portfolio — Project Handover

This document is the operating brief for anyone continuing the website, including the Hermes agent.

## 1. Source of truth

- Local project: `D:\Sanjid R\projects\fourteen-v2`
- GitHub: `https://github.com/sreza756742/SR-Portfolio`
- Primary branch: `main`
- Latest verified commit at handover: `ef6be29` (`Keep essential content visible during motion`)
- Public Netlify URL: `https://sanjid-r-portfolio.netlify.app/`

The GitHub `main` branch and local project are the source of truth. At handover time, Netlify is still serving an older version that contains “Sanjid R — Portfolio” instead of “Gorgeous”. Netlify production deploys were paused after the account exhausted its deployment credits. Resume/retry the deploy before treating the public URL as current.

## 2. Product and design intent

This is Sanjid R’s personal portfolio for prospective branding and web-design clients. The chosen direction is a single, editorial, image-led landing page influenced by the spatial confidence of Grid Agency without copying its branding or composition.

Core qualities:

- Black-led, high-contrast visual system
- Large editorial typography with generous spacing
- Red/cobalt abstract hero artwork
- Work shown before biography and process
- Strong imagery with restrained interface chrome
- Responsive from mobile through wide desktop
- Honest portfolio copy with no fabricated clients, awards, statistics, or testimonials

Read these before changing the visual system:

- `PRODUCT.md` — product intent and truth constraints
- `DESIGN.md` — visual tokens, layout, imagery, and motion direction

Note: `PRODUCT.md` still contains an early requirement for three design directions and a comparison page. The approved implementation is now one homepage. Do not recreate the three-option prototype unless Sanjid explicitly asks for it.

## 3. Technology

- Astro 5 static site
- TypeScript inside Astro page scripts
- Manrope Variable via Fontsource
- GSAP 3 with ScrollTrigger and ScrollSmoother
- Plain CSS; no component library or CSS framework
- No backend, database, CMS, forms service, or authentication
- Netlify static hosting
- Node version on Netlify: 22

Key dependencies are in `package.json`.

## 4. File map

```text
fourteen-v2/
├─ src/
│  ├─ pages/index.astro       # All homepage content, arrays, markup, and motion
│  └─ styles/global.css       # Entire responsive visual system
├─ public/assets/
│  ├─ art/                    # Hero, studio, contact, and process artwork
│  ├─ brand/                  # SR mark and wordmark assets
│  └─ work/                   # Portfolio case-study images
├─ PRODUCT.md                 # Product constraints and positioning
├─ DESIGN.md                  # Design system documentation
├─ HANDOVER.md                # This file
├─ astro.config.mjs           # Static Astro output
├─ netlify.toml               # Build and Node configuration
├─ package.json               # Scripts and dependencies
└─ tsconfig.json
```

`dist/`, `.astro/`, and `node_modules/` are generated and must not be committed.

## 5. Current homepage structure

The homepage in `src/pages/index.astro` contains:

1. Fixed header with SR mark, desktop navigation, mobile menu, and contact link
2. Full-viewport red/cobalt hero
3. Selected Work grid
4. Studio/about section
5. Services rows
6. Four-step Process section
7. Contact banner
8. Footer

Current projects:

1. Effulgent — Brand identity · Art direction
2. Forge Media — Brand strategy · Web design
3. Gorgeous — Brand design · Visual identity
4. Sanjid R — Identity — Personal brand · Digital system

Project entries are maintained in the `projects` array at the top of `src/pages/index.astro`.

## 6. Asset inventory

### Art

- `public/assets/art/hero-mockup-recreated.png` — current hero image
- `public/assets/art/hero-material.png` — contact artwork
- `public/assets/art/about-studio.png` — Studio image
- `public/assets/art/process-materials.png` — four process crops

### Brand

- `public/assets/brand/sanjid-r-mark-white.png` — header mark
- `public/assets/brand/sanjid-r-mark.png` — favicon/light variant
- `public/assets/brand/sanjid-r-wordmark-white.png` — footer wordmark

### Work

- `public/assets/work/effulgent.jpg`
- `public/assets/work/forge-media.jpg`
- `public/assets/work/gorgeous-brand-design.jpg`
- `public/assets/work/sanjid-r-identity.jpg`
- `public/assets/work/sanjid-r-website.jpg` — retained but no longer used on the homepage

The repository’s `.gitignore` includes `assets/`, which also matches new files under `public/assets/`. Existing tracked images remain tracked, but a newly added image may require:

```powershell
git add -f public/assets/path/to/new-image.jpg
```

Do not assume an image is committed merely because it exists locally; always check `git status` and `git ls-files`.

## 7. Motion architecture and critical warning

GSAP ScrollSmoother requires this structure:

```html
<div id="smooth-wrapper">
  <div id="smooth-content">
    <!-- scrolling page -->
  </div>
</div>
```

The fixed header deliberately sits outside those wrappers.

ScrollSmoother is created before ScrollTrigger instances. ScrollTrigger powers section movement, image parallax, and process effects. Anchor navigation uses `smoother.scrollTo()`.

### Do not hide essential content as an animation starting state

Commit `ef6be29` fixed a serious failure where the logo, navigation, and hero copy disappeared when GSAP remained on its initial frame in a reduced-motion browser. Essential content must remain visible in the HTML/CSS default state.

Do not reintroduce any of these patterns for critical content:

```js
gsap.set(element, { autoAlpha: 0 });
gsap.from(element, { opacity: 0 });
gsap.from(header, { yPercent: -120 });
```

Safe motion starts from visible content and uses non-destructive movement. If GSAP fails, pauses, or is blocked, the full site must still be readable and navigable.

After motion changes, test with `prefers-reduced-motion: reduce` as well as the normal setting.

## 8. Responsive system

Main breakpoints in `src/styles/global.css`:

- Below `900px`: mobile navigation and simplified grids
- Below `640px`: single-column work, compact typography, stacked services/process, mobile contact/footer

Important requirements:

- Preserve at least 44px touch targets for mobile controls
- Keep hero copy readable over the artwork
- Never hide core content on small screens
- Test portrait and landscape layouts
- Keep project images legible without stretching
- Use `object-position` per project when crop adjustment is needed

The latest hero visibility fix was verified at approximately `722 × 478`, the viewport where the failure was reported.

## 9. Local setup

From PowerShell:

```powershell
cd 'D:\Sanjid R\projects\fourteen-v2'
npm install
$env:ASTRO_TELEMETRY_DISABLED='1'
npm run dev -- --host 0.0.0.0 --port 4323
```

Desktop URL:

```text
http://localhost:4323/
```

For another device on the same Wi-Fi, run `ipconfig`, find the IPv4 address under `Wireless LAN adapter Wi-Fi`, and use:

```text
http://<wifi-ip>:4323/
```

Windows Firewall must allow Node.js on private networks.

Production build:

```powershell
$env:ASTRO_TELEMETRY_DISABLED='1'
npm run build
npm run preview -- --host 0.0.0.0
```

The build output is `dist/`.

## 10. Validation checklist

Before confirming any update:

```powershell
$env:ASTRO_TELEMETRY_DISABLED='1'
npm run build
git diff --check
git status --short
```

Then visually verify:

- Desktop around 1440px wide
- Compact desktop/tablet around 720px wide
- Mobile around 390px wide
- Hero logo, navigation, service labels, headline, and scroll cue visible on first load
- Mobile menu opens, closes, and restores scrolling
- Smooth scrolling works without trapping native scrolling
- Work, Studio, Services, Process, Contact, and footer remain accessible
- Section reveals do not leave content invisible
- Effulgent and Forge Media use contained board presentation
- Gorgeous and Sanjid R Identity crops remain intentional
- No console errors
- Keyboard navigation and focus remain usable
- Reduced-motion mode still shows every piece of content

## 11. Git workflow and user-owned files

The worktree currently contains this unrelated untracked file:

```text
LOGO-CREATIVE-BRIEF.md
```

Treat it as user-owned. Do not delete, overwrite, stage, or commit it unless Sanjid explicitly requests that action.

Recommended workflow:

```powershell
git status --short
git add <only the intended files>
git commit -m "Describe the website change"
git push origin main
```

Never use `git reset --hard`, `git clean`, or checkout commands that discard user changes.

## 12. Deployment

Netlify configuration:

```toml
[build]
command = "npm run build"
publish = "dist"

[build.environment]
NODE_VERSION = "22"
```

Netlify is connected to GitHub `main` and normally publishes automatically. At handover time:

- GitHub latest: `ef6be29`
- Public Netlify site: older build; it still contains “Sanjid R — Portfolio”
- Cause: production deploys were paused due to exhausted Netlify deployment credits

When credits are available:

1. Open the Netlify project deploys page.
2. Retry the latest skipped deploy or trigger a new deploy from `main`.
3. Confirm the published commit is `ef6be29` or newer.
4. Verify the public HTML contains “Gorgeous”.
5. Test the public site on desktop and mobile before announcing completion.

Do not claim the public site is updated until those checks pass.

## 13. Content requiring owner confirmation

- Contact email currently used: `hello@sanjid-r.com`
- Location copy: Auckland, New Zealand
- Project descriptions and dates are portfolio editorial content

Ask Sanjid before changing factual claims, contact information, location, project authorship, or client-facing service promises.

## 14. Recommended Hermes operating rules

Hermes should:

- Read `HANDOVER.md`, `PRODUCT.md`, and `DESIGN.md` before editing
- Preserve the current editorial visual direction unless explicitly asked to redesign
- Inspect existing code before making assumptions
- Make narrow changes when the request is narrow
- Use supplied assets rather than inventing client work
- Keep essential content visible without JavaScript
- Build and visually test responsive behavior before confirming
- Preserve user-owned/unrelated worktree files
- Commit only intended files
- State clearly whether a change is local, pushed to GitHub, and actually published

## 15. Ready-to-paste Hermes prompt

```text
Work on my Sanjid R portfolio at:
D:\Sanjid R\projects\fourteen-v2

Before changing anything, read HANDOVER.md, PRODUCT.md, and DESIGN.md completely. Treat GitHub main as the source of truth. Preserve the existing editorial black/red/cobalt design direction and responsive behavior unless I explicitly ask for a redesign.

Important: essential content must remain visible without GSAP. Do not animate the header or hero from opacity 0 or from an off-screen hidden state. Preserve LOGO-CREATIVE-BRIEF.md as an unrelated user-owned file and do not stage it.

For each requested change: inspect the relevant code, implement it, run npm run build and git diff --check, verify desktop and mobile rendering, report the files changed, and distinguish between local completion, GitHub push, and Netlify publication. Do not claim the public site is updated unless you verify the deployed commit.
```

