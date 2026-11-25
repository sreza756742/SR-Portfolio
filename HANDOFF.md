# Sanjid R Portfolio — Hermes Handoff

Last audited: 26 November 2026 (Pacific/Auckland)

Repository root: `D:\Sanjid R\projects\fourteen-v2`

GitHub: `https://github.com/sreza756742/SR-Portfolio`
Application baseline audited: `main` at `22ac134` (`Add Hermes project handover`)

This is the current operational handoff for Hermes. It records the repository exactly as audited. `HANDOVER.md` contains useful earlier context, but this file is newer and should be read first.

## 1. Purpose and architecture

This is Sanjid R's public-facing personal portfolio for prospective brand identity, art direction, and web design clients. It is a single editorial landing page rather than a multi-page application.

The architecture is deliberately small:

- Astro produces a fully static site.
- `src/pages/index.astro` contains all homepage data, semantic markup, navigation behavior, mobile-menu behavior, and GSAP animation code.
- `src/styles/global.css` contains the complete visual and responsive system.
- All images and brand files served by the page live in `public/assets/`.
- There is no backend, API, database, CMS, authentication, or form handler.
- Contact is a `mailto:` link.
- Netlify builds `main` and serves the generated `dist/` directory.

Runtime structure:

```text
fixed header (outside the smoother)
└─ #smooth-wrapper
   └─ #smooth-content
      ├─ main
      │  ├─ hero
      │  ├─ work
      │  ├─ studio/about
      │  ├─ services
      │  ├─ process
      │  └─ contact
      └─ footer
```

The header must remain outside the GSAP ScrollSmoother wrappers so it stays fixed.

## 2. Framework, package manager, and dependencies

- Framework: Astro 5, static output
- Language: Astro templates, TypeScript in the page script, plain CSS
- Package manager: npm; `package-lock.json` is committed and should be treated as authoritative
- Expected Node version: Node 22 on Netlify (`netlify.toml`)
- Styling: handwritten CSS, no framework or component library
- Hosting: Netlify, connected to GitHub `main`

Direct dependencies declared in `package.json`:

- `astro` `^5.16.4`
- `gsap` `^3.13.0`
- `@fontsource-variable/manrope` `^5.2.7`

Versions resolved by the audited lockfile/install:

- Astro `5.18.2`
- GSAP `3.15.1`
- Manrope Variable `5.3.0`

Important GSAP plugins imported from the `gsap` package:

- `ScrollTrigger`
- `ScrollSmoother`

## 3. Install, run, build, lint, and test

Use PowerShell from the project root.

### Install

```powershell
cd 'D:\Sanjid R\projects\fourteen-v2'
npm ci
```

Use `npm ci`, not `npm install`, for a reproducible install from the lockfile.

### Development server

```powershell
$env:ASTRO_TELEMETRY_DISABLED='1'
npm run dev -- --host 0.0.0.0 --port 4323
```

- Same computer: `http://localhost:4323/`
- Same Wi-Fi: `http://<computer-ipv4>:4323/`
- Windows Firewall must permit Node.js on private networks.

### Production build

```powershell
$env:ASTRO_TELEMETRY_DISABLED='1'
npm run build
```

Output: `dist/`.

### Preview the production build

```powershell
$env:ASTRO_TELEMETRY_DISABLED='1'
npm run preview -- --host 0.0.0.0
```

### Lint

There is currently no lint script or lint dependency. `npm run lint` fails with `Missing script: "lint"`.

### Test

There is currently no test script or test framework. `npm test` fails with `Missing script: "test"`.

### Existing integrity check

```powershell
git diff --check
```

This checks whitespace errors only; it is not a substitute for linting or tests.

## 4. Current implementation status

The latest local/GitHub implementation is a complete responsive homepage and builds successfully. It includes the approved red/cobalt hero, selected work, studio, services, process, contact banner, footer, smooth scrolling, section-triggered motion, mobile navigation, and reduced-motion CSS.

Source state at the end of this audit:

- Local `main`: one documentation-only handoff commit ahead of GitHub
- GitHub `origin/main`: `22ac134`
- Latest application-code fix: `ef6be29`
- Latest public Netlify deployment: `084df72`

The public Netlify URL is `https://sanjid-r-portfolio.netlify.app/`, but it is currently stale. Netlify received newer GitHub commits and skipped them because the account exhausted its production deploy credits. On 26 November 2026, deploy `main @22ac134` was shown as `Skipped due to account credit usage exceeded`. Do not claim the public URL contains the current code until Netlify publishes `22ac134` or newer.

## 5. Complete features

- One-page portfolio with semantic section landmarks and anchor navigation
- Fixed desktop header with brand mark, navigation, and contact link
- Full-screen red/cobalt abstract hero artwork
- Four selected projects:
  1. Effulgent
  2. Forge Media
  3. Gorgeous
  4. Sanjid R — Identity
- Board-style contained presentation for Effulgent and Forge Media
- Detail-style cover crops for Gorgeous and Sanjid R Identity
- Studio/about section with image, biography, and facts
- Four services rows
- Four-step process using one sprite-like process image with CSS crops
- Contact banner and email CTA
- Responsive layouts at `<900px` and `<640px`
- Mobile full-screen menu with scroll pausing and close-on-navigation
- GSAP ScrollSmoother anchor scrolling
- ScrollTrigger section, project, service, process, hero, project-image, contact, and about motion
- Core content remains visible when animation does not run
- Skip link and semantic headings
- Reduced-motion CSS override
- Static Netlify build configuration

## 6. Incomplete, broken, or unverified features

### Deployment

- Current Netlify production deploy is stale at `084df72`.
- Commits `fc0d3e0`, `ef6be29`, and `22ac134` were skipped because the Netlify account had no production deploy credits.
- The public site therefore does not yet include Gorgeous or the latest non-destructive motion fix.

### Quality automation

- No lint command is configured.
- No automated tests are configured.
- No Astro type-check command is configured; `@astrojs/check` is not installed.
- No CI workflow is present in the repository.
- Visual and interaction QA is manual.

### Content/product gaps

- The project cards are static articles, not links to full case-study pages.
- Social links are absent.
- There is no contact form or delivery service; contact relies on `mailto:`.
- `public/assets/work/sanjid-r-website.jpg` is tracked but unused.
- `PRODUCT.md` still describes an abandoned three-option comparison requirement. The approved product is the single homepage; do not revive the three-option work unless requested.

### Verification gaps

- The successful audit covered dependency installation, static production build, and Git checks.
- Full browser regression across desktop, tablet, mobile, keyboard, and reduced-motion modes was not rerun during this documentation-only audit.
- The GSAP scroll/reveal behavior has had browser-specific issues historically; the latest source is designed to fail visibly rather than hide content, but should still be manually tested after any motion change.

## 7. Exact files changed recently

Recent commits and their file changes, newest first:

### `22ac134` — Add Hermes project handover

- Added `HANDOVER.md`

### `ef6be29` — Keep essential content visible during motion

- Modified `src/pages/index.astro`

This removed opacity/visibility starting states and the off-screen header entrance so content remains visible if GSAP does not advance.

### `fc0d3e0` — Add Gorgeous brand design case study

- Added `public/assets/work/gorgeous-brand-design.jpg`
- Modified `src/pages/index.astro`

### `084df72` — Use GSAP ScrollSmoother for site motion

- Modified `DESIGN.md`
- Modified `package-lock.json`
- Modified `package.json`
- Modified `src/pages/index.astro`
- Modified `src/styles/global.css`

### `2e35170` — Make scrolling and reveals browser independent

- Modified `DESIGN.md`
- Modified `src/pages/index.astro`
- Modified `src/styles/global.css`

### `9314d4d` — Fix desktop scrolling reveals and project crops

- Modified `src/pages/index.astro`
- Modified `src/styles/global.css`

### `38dd22e` — Replace Effulgent and Forge Media artwork

- Modified `public/assets/work/effulgent.jpg`
- Modified `public/assets/work/forge-media.jpg`

### `7b0b777` — Use SR mark in navigation

- Modified `src/pages/index.astro`
- Modified `src/styles/global.css`

This audit adds only `HANDOFF.md`. It does not change application code.

## 8. Known bugs, warnings, and technical debt

1. **Netlify is blocked by account credits.** New GitHub commits cannot become the production site until credits reset or the team plan changes.
2. **Dependency audit reports five vulnerabilities:** 1 low, 3 high, and 1 critical. Do not run `npm audit fix --force` blindly; it may introduce breaking dependency changes. Review `npm audit` output and upgrade deliberately.
3. **Install warnings:** `tsconfck@3.1.6` is deprecated/unmaintained. npm also warned that install scripts for `esbuild` and `sharp` are not covered by `allowScripts` in this environment.
4. **Telemetry filesystem issue:** without `ASTRO_TELEMETRY_DISABLED=1`, Astro tried to create `C:\Users\sanji\AppData\Roaming\astro\Config` and failed with `EPERM` in the managed environment. Keep telemetry disabled for automated work here.
5. **No test/lint/type-check safety net.** Motion, responsive changes, and accessibility regressions can reach production undetected.
6. **Monolithic page:** content, markup, menu behavior, and animation all live in `src/pages/index.astro`. This is manageable at the current size, but case-study pages or a CMS would justify extracting components/data.
7. **Asset-ignore footgun:** `.gitignore` contains `assets/`, which can match newly created files under `public/assets/`. Existing assets remain tracked, but new ones may require `git add -f`. Always verify with `git status` and `git ls-files`.
8. **Large unoptimized raster assets:** several art files are 1–2.2 MB, and there is no responsive image pipeline in the page markup. This can affect mobile loading and Core Web Vitals.
9. **Duplicate source/working assets:** ignored `assets/` and `mockups/` folders contain source/reference files not represented in Git. They are local-only and must not be assumed available to another clone.
10. **Documentation drift:** `HANDOVER.md` says the latest verified code was `ef6be29`, while this audit is at `22ac134`. Read this `HANDOFF.md` first.
11. **Contact data is hard-coded:** `hello@sanjid-r.com` and Auckland location text are in the page. Confirm ownership/accuracy before changing or publishing factual claims.
12. **Reduced motion is CSS-only:** GSAP is still created even when the OS requests reduced motion. CSS prevents visible animation duration, but a future improvement should conditionally skip ScrollSmoother/ScrollTrigger animation setup.

## 9. Environment variables

No secret environment variables are required to build or run the current site.

Variables/configuration used:

- `ASTRO_TELEMETRY_DISABLED=1` — recommended for local/agent builds in this managed Windows environment; not secret.
- `NODE_VERSION=22` — configured in `netlify.toml` under `[build.environment]`; not secret.

There are no API keys, tokens, database URLs, CMS credentials, or form-service credentials in the current architecture. Do not add secret values to this file or commit them to Git.

## 10. Next best tasks, in priority order

1. **Restore deployment:** resolve the Netlify credit pause, publish GitHub `main @22ac134` or newer, and verify the public site contains Gorgeous and the hero visibility fix.
2. **Run a full browser regression:** test normal and reduced motion at roughly 1440px, 900px, 720px, and 390px; confirm header/hero visibility, smooth wheel scrolling, anchor scrolling, reveals, mobile-menu locking, keyboard focus, and console cleanliness.
3. **Add quality scripts:** install/configure `@astrojs/check`, a linter/formatter, and a minimal test setup. Add `check`, `lint`, and `test` scripts and run them in CI.
4. **Review dependency vulnerabilities:** run `npm audit`, identify whether issues affect the built client, and upgrade safely without `--force` unless the breaking change is reviewed.
5. **Optimize imagery:** convert large art assets to modern formats and/or Astro image handling; add responsive dimensions and verify visual crops.
6. **Fix reduced-motion initialization:** skip ScrollSmoother and nonessential GSAP animation when `prefers-reduced-motion: reduce` is active while retaining working anchor navigation.
7. **Resolve documentation drift:** update `PRODUCT.md` to describe the approved single homepage and decide whether to retain or archive the older `HANDOVER.md`.
8. **Confirm factual content:** verify the email address, location, project authorship, dates, and client-facing service descriptions with Sanjid.
9. **Decide on case-study depth:** either make project cards non-interactive by design or add real case-study routes and accessible links.

## 11. Design and coding conventions to preserve

### Design

- Preserve the black-led editorial direction, warm off-white text, restrained gray, red/cobalt imagery, generous whitespace, rules, and large-but-readable Manrope typography.
- The reference influenced spatial confidence, not branding or exact layout. Do not copy Grid Agency's identity, copy, or compositions.
- Work should appear before biography and process.
- Use real supplied work only; do not invent clients, awards, testimonials, statistics, or outcomes.
- Keep Effulgent and Forge Media as contained board images (`object-fit: contain`), not cropped cover images.
- Use the current artwork unless the owner supplies or approves a replacement.

### Responsive layout

- Keep the two established breakpoints: 900px and 640px.
- Preserve fluid `clamp()` sizing and the shared `--gutter`/`--section-space` tokens.
- Core content must remain visible and readable at every width.
- Maintain at least practical touch-target sizing for mobile controls.

### Motion

- Motion is progressive enhancement. HTML/CSS defaults must show all essential content.
- Never animate critical content from `opacity: 0`, `visibility: hidden`, `autoAlpha: 0`, or a fully off-screen state.
- Keep the fixed header outside `#smooth-wrapper` and `#smooth-content`.
- Create ScrollSmoother before ScrollTrigger instances.
- Refresh ScrollTrigger after fonts and lazy images settle.
- Test reduced motion after every motion change.

### Code/Git

- Prefer narrow changes over rewrites.
- Keep content arrays at the top of `index.astro` unless a real content architecture is introduced.
- Preserve semantic headings, section IDs, skip link, and accessible menu state.
- Do not commit generated `dist/`, `.astro/`, or `node_modules/`.
- Treat `LOGO-CREATIVE-BRIEF.md` as unrelated user-owned work. It was untracked before this audit; do not delete, overwrite, stage, or commit it without explicit approval.
- Check that new `public/assets/` files are actually tracked because of the broad `assets/` ignore rule.

## 12. Commands run during this audit and results

All commands were run from `D:\Sanjid R\projects\fourteen-v2` unless noted.

### Repository and file inspection

```powershell
Get-ChildItem -Force
if (Test-Path AGENTS.md) { Get-Content -Raw AGENTS.md }
rg --files -g '!node_modules' -g '!dist' | Sort-Object
```

Result: project root and source inventory captured; no `AGENTS.md` exists. `rg --files` omitted ignored local folders by design.

```powershell
git status --short
git diff --stat
git diff
git log --oneline --decorate -12
git show --stat --oneline HEAD
git ls-files
```

Result before this handoff file: `main` and `origin/main` were at `22ac134`; no tracked changes; one pre-existing untracked file, `LOGO-CREATIVE-BRIEF.md`.

```powershell
Get-Content -Raw .gitignore
Get-Content -Raw package.json
Get-Content -Raw astro.config.mjs
Get-Content -Raw netlify.toml
Get-Content -Raw tsconfig.json
Get-Content -Raw src\pages\index.astro
Get-Content -Raw src\styles\global.css
Get-Content -Raw HANDOVER.md
Get-Content -Raw DESIGN.md
Get-Content -Raw PRODUCT.md
```

Result: all tracked text/config/source files inspected.

```powershell
Get-ChildItem -Recurse -File public,assets,mockups,.impeccable |
  Select-Object FullName,Length,LastWriteTime
```

Result: public and local-only asset inventories inspected. No asset files were changed.

```powershell
git log -8 --format="COMMIT %h %s" --name-status
git diff 084df72..HEAD --stat
git diff 084df72..HEAD -- src/pages/index.astro src/styles/global.css
```

Result: recent application and documentation changes identified and summarized in section 7.

### Dependency installation

```powershell
npm run
```

Result: only `dev`, `build`, and `preview` scripts exist.

```powershell
npm ci
```

First sandboxed result: failed with `ENOTFOUND registry.npmjs.org` after the managed environment blocked registry access.

```powershell
Get-Process node -ErrorAction SilentlyContinue | Select-Object Id,ProcessName,StartTime
npm ls --depth=0
```

Result while the first install was incomplete: `npm ls` failed with `ELSPROBLEMS` and reported the partially installed dependency tree as extraneous/invalid. No source files were affected. The clean install was then rerun to completion.

The same command was rerun with approved network access.

Result: success; 279 packages added and 280 audited. npm reported 5 vulnerabilities (1 low, 3 high, 1 critical), deprecated `tsconfck@3.1.6`, and install-script policy warnings for `esbuild` and `sharp`.

```powershell
npm ls --depth=0
```

Result: success; direct dependencies resolve to Manrope `5.3.0`, Astro `5.18.2`, and GSAP `3.15.1`.

### Build, lint, test, and integrity checks

```powershell
npm run build
```

First result: failed with `EPERM` while Astro telemetry attempted to create `C:\Users\sanji\AppData\Roaming\astro\Config`.

```powershell
$env:ASTRO_TELEMETRY_DISABLED='1'
npm run build
```

Result: success. Astro generated one static page in `dist/`; the client JavaScript bundle was 131.54 kB (51.30 kB gzip). Total reported build time was 1.65 seconds.

```powershell
npm run lint
```

Result: failed honestly because the repository has no `lint` script.

```powershell
npm test
```

Result: failed honestly because the repository has no `test` script.

```powershell
git diff --check
```

Result before writing this file: success with no whitespace errors.

### Handoff-file and final Git preparation

```powershell
git add HANDOFF.md
```

Result: only `HANDOFF.md` was staged. Git warned that LF will be converted to CRLF when Git next touches the file; this is a line-ending warning, not content loss.

```powershell
git diff --cached --check
```

First result: found trailing whitespace on the three metadata lines at the top of this file. Those spaces were removed before the final check.

```powershell
git diff --cached --stat
git status --short
```

Pre-fix result: `HANDOFF.md` was the only staged file; `LOGO-CREATIVE-BRIEF.md` remained untracked and untouched.

The final staged whitespace check passed. A local commit with message `Add Hermes repository handoff` was created. The final status showed local `main` one commit ahead of `origin/main`, with only the pre-existing `LOGO-CREATIVE-BRIEF.md` untracked. These results can be reproduced with:

```powershell
git diff --cached --check
git commit -m "Add Hermes repository handoff"
git status --short
git log -1 --oneline
```

## 13. Final repository state

Expected state after this documentation-only audit:

- `HANDOFF.md` is the only intended new project file from this audit.
- Application source and assets are unchanged.
- Generated `node_modules/`, `.astro/`, and `dist/` remain ignored.
- `LOGO-CREATIVE-BRIEF.md` remains a pre-existing untracked user file and is intentionally untouched.

Before any future commit, stage only the intended files. Never use destructive cleanup commands against this worktree.
