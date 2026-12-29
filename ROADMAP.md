# ToolNest — Roadmap

A living plan for building ToolNest during OPT self-employment. The goal is steady, real progress: **one or two things a day, done in depth, with a 4.5-hour planned workday**, learning while building. Simple tools take a day; more complex ones are split across 2–3 days. Learning days, infrastructure days, and company-admin tasks are mixed in so the work stays honest and sustainable over 1–2 months.

This file is updated as things change — it's a guide, not a contract.

## Principles

- **Front-end first.** Everything runs in the browser (Next.js + TypeScript + Tailwind, deployed on Vercel). No sign-up, no backend unless a tool truly needs it.
- **Learn as I go.** I'm starting as a beginner; hitting a new concept and spending a day learning it is expected and worth logging.
- **Ship small and often.** Every finished tool gets committed and deployed, so the live site and the commit history both grow daily.
- **Simple, fast, useful.** Clean UI, quick to load, genuinely helpful for everyday tasks.

## Daily Rhythm (mixed pace)

- **Workdays only:** Monday through Friday, using America/New_York dates. No scheduled development or work logs on Saturday or Sunday. Check the date before assigning a task; ask when a requested date conflicts with this rule.
- **Hours:** 4.5 hours is the daily allocation, not an automatically verified time entry. Record actual owner work and learning time when confirmed.
- **Simple tool** → ~1 day (learn the idea + build + style + ship)
- **Complex tool** → 2–3 days (day 1: learn + scaffold page, day 2: build the logic, day 3: polish, mobile, test, ship)
- **Learning day** → when a tool needs a new technique
- **Infrastructure day** → homepage, navigation, categories, search, about/legal pages
- **Company admin** → branding, domain, privacy policy, formation follow-up (sprinkled in)

---

## Phase 0 — Founding & Foundation ✅ (done, Jun 29 – Jul 2)

- Jun 29 — SSN application; defined the business
- Jun 30 — self-study: how websites are built, front-end basics
- Jul 1 — researched similar tool sites (features + design)
- Jul 2 — chose tech stack, scaffolded the site framework, deployed live on Vercel

## Phase 1 — First Tools + Site Skeleton (Week 1–2, ~Jul 3 onward)

Get the site usable: a homepage, a way to navigate to tools, and the first few working tools.

- First simple tool (e.g. **Word / Character Counter**) — learn the flow end to end
- Homepage layout + tool directory/navigation
- 2–3 more text tools (case converter, remove duplicate lines, text sorter)
- A shared page layout / component style so every tool looks consistent
- About page + footer

## Phase 2 — Grow the Tool Library (Week 3–4)

Add tools across categories, one (or one every couple of days for the harder ones).

- **Encoding:** Base64 encode/decode, URL encode/decode
- **JSON:** formatter / validator, JSON ↔ CSV
- **Color:** hex ↔ rgb, color picker, contrast checker
- **Generators:** password generator, UUID, QR code, hash (MD5/SHA)
- **Time:** unix timestamp converter, timezone converter
- Add tool **categories** and a simple **search** as the list grows

## Phase 3 — Richer Tools + Polish (Week 5–6)

Take on tools that need more learning, and tighten up quality.

- **Image tools** (client-side): compressor, resizer, format converter (PNG/JPG/WebP), favicon generator
- **Markdown** preview/editor
- Mobile/responsive pass across all tools
- **SEO** basics (titles, descriptions, sitemap), performance check
- Analytics to see which tools get used

## Ongoing / Company Admin (interspersed)

- Branding: name treatment, simple logo, favicon
- Custom domain — still open
- ~~Privacy policy~~ ✅ (Aug 21) + ~~Terms of Use~~ ✅ (Sep 10)
- Company formation follow-up (post-SSN steps)

---

## Near-term Execution Plan (Jul 12 onward)

Two-part plan: **finish the current tool library first, then internationalize (zh/en).**
Same daily rhythm as before — ship to `toolnest`, write an English work log to
`toolnest-record` each day.

> **Status: Parts 1 & 2 complete (Jul 13–17).** Tool library finished (7 tools), and the
> site is now bilingual (`/en`, `/zh`, English default) with a language switcher and a
> bilingual sitemap. Phase 3 below is the current plan.

### Part 1 — Finish the tool library ✅

- **Day 1 — QR code generator (publish).** Last tool in the current registry.
  Decision: use a small, mature QR library (e.g. `qrcode`) rather than hand-rolling
  the encoder — the project is already taking on a dependency (next-intl) for i18n,
  so zero-dep is no longer a hard constraint. Render to canvas, support download as
  PNG. Flip `available: true`. **Tool library complete (7 tools).**

### Part 2 — Chinese/English internationalization (next-intl) ✅

Chosen approach: **next-intl** with locale-prefixed URLs (`/en/...`, `/zh/...`).
Confirmed compatible with Next 16 (peerDeps allow `^16.0.0`). **Default locale: English**
(`/` redirects to `/en`) to lean into the "open to the world" goal and international SEO.
Note: Next 16 deprecated `middleware` → renamed to `proxy`; the locale redirect must use
the new `proxy.ts` convention (verify next-intl wiring against it during setup).

- **Day 2 — i18n infrastructure (no visible change).** Install next-intl; add
  `i18n/routing.ts` + `request.ts` + `navigation.ts`; wrap `next.config`; set up the
  `proxy.ts` redirect; move everything in `app/` under `app/[locale]/`. Site still
  builds and renders (English default). URLs become `/en/...`.
- **Day 3 — Externalize copy into a dictionary.** Create `messages/en.json` with every
  UI string (navbar, home, footer, ToolLayout, all 6 tool pages, plus tool
  names/descriptions/categories from `lib/tools.ts`). Refactor components/pages to read
  from translations via `useTranslations`. Still English-only, but data-driven.
- **Day 4 — Chinese translation.** Create `messages/zh.json`, translating every entry
  (including tool names, descriptions, and error messages).
- **Day 5 — Language switcher + SEO.** Add a locale switcher in the navbar (reuse the
  ThemeToggle localStorage pattern). Per-locale `<html lang>`, localized metadata
  (title/description), `hreflang` tags, and a bilingual sitemap. QA both locales,
  mobile pass, deploy.

---

## Phase 3 — Grow the Library + Restructure Navigation (Jul 18 onward)

> **Status: complete (Jul 20 – Aug 14).** All five waves shipped and the navigation
> restructure is done. The site went from 7 tools to 23 across 8 categories, with three
> ways to get around (instant search, category menu + category pages, and a full
> `/tools` listing). What followed is recorded under "After Phase 3" at the end of
> this file.

Goal: add a batch of everyday-useful tools, and — because a single long home page stops
scaling past ~10 tools — restructure the front-end around **category navigation** (not
numeric pagination). Every new tool now needs both `en` and `zh` messages; the i18n
scaffolding is already in place, so this is just an extra step per tool, not new plumbing.

Ordering rationale: ship one wave of quick, high-traffic tools first (to reach ~12 tools,
enough to make navigation worthwhile and testable), then do the navigation restructure so
every later tool slots into it automatically, then continue with the remaining waves.

### Wave 1 — Quick, high-traffic tools ✅ (Jul 20–24)

- **Password generator** — `crypto.getRandomValues`; length + character-set options. High search volume.
- **UUID generator** — `crypto.randomUUID`; v4, optional bulk count.
- **Word / character counter** — counts, lines, reading time.
- **Case converter** — UPPER/lower/Title/camelCase/snake_case/kebab-case.
- **Number base converter** — bin / oct / dec / hex, live cross-conversion.

New categories introduced: **Text**. (Password/UUID join **Generators**; base converter joins **Developer**.)

### Front-end restructure — Category navigation ✅ (Jul 27–28)

Do this after Wave 1. Builds on the existing `lib/tools.ts` registry (category pages
generate from `categoryKey`, so adding a tool stays a one-line registration).

- **Navbar**: replace the single "All Tools" link with a **categories menu** (dropdown on
  desktop, collapsible on mobile) listing each category.
- **Category pages** at `/[locale]/c/<category>` — each lists only that category's tools.
  Shorter pages, and each category gets its own indexable URL (good international SEO);
  category names come from the messages. Add these to the sitemap generator too.
- **Home** becomes a proper landing page: hero + a compact category overview / popular
  tools that link into the category pages, instead of dumping every tool.
- **Search**: a client-side instant filter over the registry (no backend), increasingly
  useful as the list grows.
- Keep a full "All tools" browse page (the current grouped view) for browse-everything users.

### Wave 2 — Time cluster ✅ (Jul 29–31)

- **World clock** — common cities' current time at a glance, live-updating.
- **Timezone meeting planner** — find overlapping working hours across a few zones.
- **Countdown / date-diff** — time until a date, or duration between two dates.

### Wave 3 — Developer tools ✅ (Aug 3–6)

- **JWT decoder** — split and show the base64 segments (decode only, no verification).
- **Regex tester** — live match highlighting against sample text.
- **Cron expression explainer** — human-readable description of a cron string.
- **Text diff** — line-by-line comparison of two texts.

### Wave 4 — Colour / design ✅ (Aug 7–10)

- **Color converter** — hex ↔ rgb ↔ hsl, with a picker.
- **Contrast checker** — WCAG AA/AAA pass/fail for a text/background pair.
- **Gradient generator** — build a CSS gradient and copy the code.

### Wave 5 — Higher effort / dependencies ✅ (Aug 11–14)

- **Markdown preview** (needs a markdown library), **image compressor/resizer** (canvas),
  **unit converter**. Take these on once the higher-value, lower-effort waves are shipped.

---

## After Phase 3 — Polish + Continued Backlog (Aug 17 onward)

No new wave plan; work is picked from the backlog below, with polish days mixed in.

- **Aug 17 — SEO / metadata pass.** Found that all 26 tool pages shared one title: metadata
  can only be exported from a Server Component, and every tool page is a Client Component.
  Fixed with a thin server `layout.tsx` per tool over a shared `lib/metadata.ts` — per-page
  titles, descriptions, canonicals, `hreflang` for both locales, Open Graph/Twitter, and
  JSON-LD structured data (`SoftwareApplication` per tool, `WebSite` on the home page).
  Two real narrow-screen overflows fixed along the way.
- **Aug 18 — JSON ↔ CSV converter** (27th tool). A hand-written RFC 4180 parser (quoted
  fields, doubled quotes, embedded newlines, CRLF/CR/LF), conservative type detection, 31 tests.
- **Aug 19 — Test suite.** The ad-hoc tests written for the trickier modules lived in temp
  files and were lost after each run. Added a checked-in suite using Node's built-in
  `node:test` runner and TypeScript stripping — `npm test`, no new dependencies — covering
  calc, md5, colour, units, markdown and csv (34 tests, later 42). Required rewriting
  `CalcError` without constructor parameter properties, which Node's strip-only mode can't run.
- **Aug 20 — Find & replace** (28th tool). Literal or regex, case sensitivity, whole-word
  matching, live highlighted preview; 19 tests. The interesting part is escaping in both
  directions — the search text and the replacement string.
- **Aug 21 — About + Privacy pages.** The two pages promised back in Phase 1: what the site
  is and how it's built, and a plain-language privacy note stating exactly what is stored
  (a `theme` value in local storage, a `NEXT_LOCALE` cookie) and what is not (no analytics,
  no ads, no third-party scripts, no uploads). Both bilingual, linked from the footer and
  listed in the sitemap. Roadmap brought up to date the same day.
- **Aug 24 — HTML entity encoder / decoder** (29th tool). Escapes the five structural HTML
  characters while leaving normal Unicode readable; decodes common named entities plus decimal
  and hexadecimal numeric entities. Added tests for one-layer decoding and malformed entities.
- **Aug 25 — Remove duplicate lines** (30th tool). Text cleanup utility that keeps the first
  occurrence, with options for case sensitivity, whitespace trimming and blank-line handling.
  Shared line-processing logic added with tests.
- **Aug 26 — Text sorter** (31st tool). Sorts lines ascending or descending, alphabetically or
  numerically, with optional duplicate removal. Reuses the shared line module and ships with
  bilingual metadata, category/search wiring and tests.
- **Aug 27 — Unix timestamp converter** (32nd tool). A focused Time tool for converting Unix
  seconds/milliseconds to readable local time, UTC, ISO 8601 and back again. Added strict integer
  parsing, JavaScript Date-range guards, negative timestamp coverage and per-locale page wiring.
- **Aug 28 — JSON ↔ YAML converter** (33rd tool). Added a library-backed Data/Developer tool
  using `yaml@2.9.0` rather than hand-rolling YAML parsing. Supports JSON → YAML, YAML → formatted
  JSON, one-document-at-a-time validation, bilingual UI/metadata and tests for invalid JSON/YAML
  plus multi-document rejection.
- **Aug 31 — Percentage calculator** (34th tool). Added three clearly labelled modes for percentage
  of a number, part-to-whole ratio and percentage change. Handles zero denominators explicitly,
  includes copy support, bilingual UI/metadata and shared calculation tests.
- **Sep 1 — BMI calculator** (35th tool). Added metric and imperial adult BMI calculations,
  standard screening categories and a clear non-diagnostic health note. Browser QA caught and fixed
  a unit-switch rounding issue so the displayed result remains stable across measurement systems.
- **Sep 2 — Tip calculator** (36th tool). Added custom/preset tip rates, currency formatting,
  1–100-person splitting and copyable totals. Integer-cent arithmetic rounds tips once and
  distributes remainder cents so payments add up exactly. Eight new tests include 2,400
  amount/rate/party-size combinations. Browser QA also fixed a shared narrow-screen navbar overflow
  and verified localized routes, copy, validation, category navigation and metadata.

September 3–4 catch-up completed on **September 4, 2026** (`150fee5`):

- **Sep 3 assigned task — Image Resizer** (37th tool). The owner reported no work on Sep 3;
  the task was implemented in the Sep 4 catch-up session. Exact dimensions, original aspect lock,
  previews, PNG/JPEG/WebP export, input limits and stale-result protection.
- **Sep 4 task — Image Format Converter** (38th tool). Implemented in the same session with
  quality controls, JPEG background colour, verified MIME types and bilingual metadata. Real
  downloads were checked for format, dimensions and alpha. Combined verification: 83 tests,
  lint clean, 105 static pages. Planned daily allocations do not establish actual owner hours.

September 7–9 work completed in the **September 9, 2026** AI-assisted catch-up session:

- **Sep 7 assigned task — Image Cropper** (39th tool, `2c0b988`). Added exact pixel bounds,
  centered aspect presets, a live selection preview and verified PNG/JPEG/WebP export. A real
  four-colour fixture produced the expected 60 × 40 source quadrant.
- **Sep 8 assigned task — Favicon Generator** (40th tool, `9293893`). Generates a multi-size
  `favicon.ico` plus browser, Apple Touch and PWA PNG files. ICO offsets and payload lengths are
  covered by binary-structure tests.
- **Sep 9 — Image Compressor reliability pass** (`c844ce4`). Unified it with the verified image
  encoder, added input/error/race protections and JPEG backgrounds, then completed the deferred
  real-file browser test. Final verification: 87 tests, lint clean, 109 static pages.

September 7 and 8 entries document assigned work completed on September 9; their 4.5-hour planned
allocations do not establish actual owner hours on those dates.

- **Sep 10 — Terms of Use** (`facc5b7`). Added English and Chinese terms covering service scope,
  user responsibility, acceptable use, source-code rights, availability, liability, third parties,
  privacy and changes. Added footer and sitemap integration, corrected the About page's unsupported
  “open source” wording, and verified 87 tests, lint, 111 static pages and phone-width rendering.

---

## Next Tool Wave — Dates + Local Data (Sep 11–24)

> **Status: complete (10/10; 50 tools total).** Ten 4.5-hour workday allocations,
> Monday through Friday only. This wave
> deliberately stays front-end-only: calculations and file parsing run in the browser, with no
> uploads, accounts, paid APIs or additional server workload. Each tool includes English and Chinese
> copy, metadata, registry/category/search wiring, focused logic tests and responsive browser QA.

### Date and Calendar Tools (6 workdays)

- **Sep 11 (Fri) — Date Add/Subtract Calculator** ✅ (`5c6c33e`). Adds or subtracts days, weeks,
  months or years from a selected date. Month/year calculations clamp to the target month's last
  valid day, while UTC calendar fields keep date-only results stable across time zones and
  daylight-saving changes. Shipped bilingually with five focused tests and responsive browser QA.
- **Sep 14 (Mon) — Business Days Between Dates** ✅ (`5a9eb5c`, completed Sep 15). Counts dates after
  the start with an include-end option, configurable 0–6-day weekends and no holiday-service
  dependency. Shows working, skipped and total dates with bilingual responsive UI.
- **Sep 15 (Tue) — Business Date Calculator** ✅ (`5a9eb5c`). Moves forward or backward by up to
  9,999 working days using the shared configurable-weekend logic. Reports the resulting date,
  calendar distance and skipped weekend days.
- **Sep 16 (Wed) — Week Number Calculator** ✅ (`b1edad7`, submitted Sep 17). Shows ISO week number,
  ISO week-year and Monday-to-Sunday range, including cross-year weeks.
- **Sep 17 (Thu) — Weekday Calculator** ✅ (`b1edad7`). Shows a date's weekday and the next date on
  a selected weekday, searching strictly after the chosen date.
- **Sep 18 (Fri) — Age Calculator** ✅ (`e619901`). Calculates calendar age in years, months and days,
  total days lived, next birthday and days remaining. February 29 birthdays use February 28 in
  non-leap years. Presented as a general date utility, not a medical or legal age claim.

### Text and Data Tools (4 workdays)

- **Sep 21 (Mon) — CSV Table Viewer** ✅ (`721b5ca`). Opens or accepts pasted CSV locally and presents
  a searchable, sortable, paginated table. Reuses the tested RFC 4180 parser and limits input to
  2 MB, 5,000 data rows and 100 columns for predictable browser-side performance.
- **Sep 22 (Tue) — List Comparison Tool** ✅ (`da80c1a`). Compares two line-based lists and shows
  intersection, left-only, right-only and combined unique results. Case and surrounding-whitespace
  options use the existing shared line-processing rules; output keeps first-occurrence order.
- **Sep 23 (Wed) — Slug Generator** ✅ (`f620516`). Converts titles or phrases into readable slugs
  and URL-encoded path segments with separator, lowercase and repeated-separator controls. Common
  Latin accents become plain letters; Chinese text stays in the readable slug and is encoded in the
  URL version.
- **Sep 24 (Thu) — Random Picker** ✅ (`cc94b51`). Draws one or more entries from a pasted list using
  `crypto.getRandomValues`, with duplicate-removal and without-replacement options. Shows input and
  eligible counts, validates draw size and numbers repeated draws without storage or accounts.

**Remaining work:**

- **Sep 25 (Fri) - Post-wave CSV reliability checks** completed Sep 26 after the reported Codex
  failure (`17cb364`). Fixed leading-BOM parsing and stale asynchronous file reads; added regression
  coverage. All 125 tests, lint and the production build passed. This is maintenance after the
  completed wave, not an additional pre-planned tool or a new Saturday workday.

- Custom domain (once chosen, `NEXT_PUBLIC_SITE_URL` replaces the `toolnest.vercel.app`
  fallback used by the sitemap and canonicals).
- Repository license decision: the source is public, but there is currently no `LICENSE` file.
  Choose whether to adopt MIT or another license before describing the project as open source.
- Execute the Sep 28-Oct 9 lightweight tool wave below. PDF, video and API-backed AI tools
  remain deferred as higher-cost options.
- Analytics deliberately **not** added — the privacy page now promises there is none, so
  adding any would be a documented change, not a quiet one.

---

## Next Tool Wave - Links, Data and CSS (Sep 28-Oct 9)

**Status: 10/10 complete; 60 tools live; no planned workdays remain in this wave.**

Ten workdays, Monday-Friday only: Sep 28-Oct 2 and Oct 5-9. Each day has a standard
4.5-hour allocation, 45 hours total; allocations are not measured actual work time.
Weekend dates Oct 3-4 are excluded. All tools run locally in the browser with no
accounts, paid APIs, file uploads or additional server infrastructure. Starting count: 50 tools.

Every day's definition of done includes English/Chinese UI, accessible input/error/empty states,
copyable output, registry/search/category integration, metadata/structured data/sitemap,
focused regression tests, lint/build and desktop/phone browser checks. Scope can be reduced
before release if a day's testing reveals complexity; unsupported behavior must not be guessed.

| Day | Date | Task | Bounded scope and learning focus | Status |
| --- | --- | --- | --- | --- |
| 1 | Sep 28 (Mon) | URL Parser | Native URL parsing; optional absolute base; components and ordered decoded query pairs, preserving duplicates and empty values. Never fetch or navigate to input URLs. Learn URL normalization and relative resolution. | Complete (`344b74c`) |
| 2 | Sep 29 (Tue) | UTM Link Builder | Source, medium, campaign and optional term/content; preserve unrelated existing query parameters and fragments; replace only selected UTM keys. Local link construction, no campaign tracking. Learn query encoding. | Complete (`334e2e3`) |
| 3 | Sep 30 (Wed) | JSON Flatten / Unflatten | Convert nested JSON to a JSON Pointer-keyed map and back; preserve arrays, empty containers and escaped keys; reject conflicting paths. Limits on size/depth. Learn reversible data structures. | Complete (`053a95b`) |
| 4 | Oct 1 (Thu) | JSON Path Explorer | Browse JSON as a collapsible tree, search keys, copy selected values and JSON Pointer paths. No arbitrary JSONPath evaluator or code execution. Learn recursive rendering and accessible tree navigation. | Complete (`886f2ab`) |
| 5 | Oct 2 (Fri) | String Escape / Unescape | Plain text to/from a JSON string literal, with validated errors and Unicode/newline/quote examples. Distinct from URL, HTML and Base64 encoding. Learn literal serialization. | Complete (`a7599d2`) |
| 6 | Oct 5 (Mon) | PX / REM Converter | Two-way numeric conversion with configurable positive root font size; a bounded list mode for multiple values. No page scraping or CSS parsing. Learn input validation and decimal formatting. | Complete (`71e5404`) |
| 7 | Oct 6 (Tue) | CSS Box Shadow Generator | Offset, blur, spread, color, opacity and inset; live preview and copyable CSS; up to three layers. Learn shadow composition and controlled sliders. | Complete (`177b374`) |
| 8 | Oct 7 (Wed) | CSS Border Radius Generator | Four independent corner radii with linked/unlinked mode and px/% units; live preview and copyable CSS. No complex elliptical eight-value mode in v1. Learn CSS shorthand. | Complete (`dfc2b4e`) |
| 9 | Oct 8 (Thu) | Aspect Ratio Calculator | Reduce integer width/height to a ratio and solve a missing dimension using common/custom ratios; explicit rounding. Numeric calculation only, no image/video processing. Learn greatest common divisor. | Complete (`0c946df`) |
| 10 | Oct 9 (Fri) | Duration Calculator | Add/subtract bounded nonnegative HH:MM:SS durations, convert totals to seconds/minutes/hours, handle results longer than 24 hours. No time zones or calendar-date arithmetic. Learn duration parsing and carry/borrow rules. | Complete (`fe37bcb`) |

**Research and scope decisions (Sep 28):**

- [MDN URL API](https://developer.mozilla.org/en-US/docs/Web/API/URL) and
  [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams) support a
  dependency-free link utility, including ordered repeated parameters. Native parsing is preferred
  over a handwritten URL grammar.
- MDN's [box-shadow reference](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow) and
  [border-radius reference](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) provide
  established CSS workflows that fit local previews.
- [Omni's aspect ratio calculator](https://www.omnicalculator.com/other/aspect-ratio) is a reference
  for ratio/dimension calculation, not a requirement for media conversion.
- Existing ToolNest covers data-size units, image resizing, generic text diff and many date tools;
  those are not added again. The URL parser is distinct from the existing URL encoder/decoder.
- No traffic or revenue uplift is claimed. PDF/video/backend AI remain deferred. Domain, license
  and analytics policies are unchanged. The target is 60 tools if all ten items ship.

---

## Post-wave Maintenance (Oct 12)

**Complete (`88797f9`); 60 tools remain live.** User-approved maintenance after the
completed wave, not day 1 of a new ten-workday plan.

- Prevented PX/REM numeric overflow and bounded converted results to +/-1,000,000,000,000.
  Invalid results are cleared, copy is disabled, and batch errors identify the source line.
- JSON Flatten/Unflatten and JSON Path Explorer now reject nonfinite numbers instead of
  silently serializing overflowing numeric values as null.
- Added three regression tests; all 187 tests, lint and the production build passed.
  Checked all 20 localized routes from the last wave and browser error/recovery behavior.
- A new development wave still needs agreement. No domain, license, analytics, dependency
  or infrastructure decisions were changed.

---

## Shared Copy Feedback Maintenance (Oct 13)

**Complete (`484eb27`); 60 tools remain live.** Continued post-wave maintenance.

- Bound the shared CopyButton success indicator to the text actually copied, so changing
  output no longer labels the new, uncopied result as copied.
- Replaced the prior feedback timer on every copy; cleaned up timers on unmount and ignored
  superseded asynchronous clipboard completions.
- All 187 existing tests, lint and the production build passed. Browser checks covered both
  languages, edited results, clearing, repeated copies, empty root JSON Pointer copying
  and independent pointer/value buttons.
- No new development wave or infrastructure changes were introduced.

---

## CSV Column Fidelity Maintenance (Oct 14)

**Complete (`ab2b836`); 60 tools remain live.** Continued post-wave maintenance.

- Preserved CSV headers named __proto__ as ordinary own properties without changing
  the generated record's prototype.
- JSON-to-CSV now reads own fields only, so missing constructor/toString columns stay
  blank instead of exporting inherited native functions.
- Added three regression tests for special headers, missing fields and quoted/multiline
  round trips. All 190 tests, lint and the production build passed.
- Browser checks covered both directions, both languages, type inference, copy and mobile
  layout. No dependencies or infrastructure changes were introduced.

---

## CSV Record Preservation Maintenance (Oct 15)

**Complete (`52f33b9`); 60 tools remain live.** Maintenance assigned to this workday.

- Preserved explicitly quoted empty single-column records while still ignoring bare blank lines.
- Quoted single-column empty exported values so importing the CSV does not drop those rows;
  existing multi-column empty-cell formatting is unchanged.
- Counted parsed CSV records instead of physical lines in the converter's row summary.
- Added four regression tests; all 194 tests, lint and the production build passed.
  Browser checks covered bilingual round trips, copying, multiline row counts and the CSV viewer.
- No new tool wave, dependencies or infrastructure changes were introduced.

---

## CSV Duplicate Header Maintenance (Oct 16)

**Complete (`d550756`); 60 tools remain live.** Continued post-wave maintenance.

- CSV-to-JSON now rejects duplicate resolved header names instead of silently overwriting
  earlier columns. Checks include trimmed names and generated empty-header names.
- Added localized conflict details with the column position and resolved name. Users can
  rename headers or disable header mode; headerless data and case-distinct names remain valid.
- Added four regression tests. All 198 tests, lint and production build passed; English and
  Chinese browser checks verified errors, disabled copy and recovery with correct output.
- No new tools, dependencies, infrastructure or development wave were added.

---

## CSV Integer Fidelity Maintenance (Oct 19)

**Complete (`929fc1a`); 60 tools remain live.** Continued workday maintenance.
October 17-18 were weekend rest days.

- CSV automatic type detection now retains unsafe integer values as original strings instead
  of silently rounding long identifiers. Safe integers and ordinary inferred types remain supported.
- Added two regression tests covering signed long IDs, exponent forms, whitespace preservation,
  safe integer boundaries and disabled inference.
- All 200 tests, lint and production build passed. Bilingual browser checks verified displayed
  and copied values, safe boundaries and the inference toggle.
- Scope is CSV inference, not arbitrary-precision JSON parsing. No new tools or dependencies.

---

## Calculator Factorial Maintenance (Oct 20)

**Complete (`d1b15e1`); 60 tools remain live.** Continued workday maintenance.

- Reject factorial inputs above 170 before looping: their factorial exceeds the finite
  Number range. This prevents large inputs from freezing the browser.
- Recognize postfix factorial as a completed value for following plus/minus operators
  and implicit multiplication.
- Added four regression tests; all 204 tests, lint and production build passed.
  Bilingual browser QA verified overflow rejection, boundary recovery, arithmetic and copy.
- No new tools, dependencies or infrastructure changes were introduced.

---

## HTML Entity Decode Maintenance (Oct 21)

**Complete (`2834221`); 60 tools remain live.** Continued workday maintenance.

- Strictly validated decimal versus hexadecimal digits before parsing numeric entities,
  preventing partial decoding of malformed decimal sequences.
- Limited named-entity lookup to own entries, so unknown constructor-like names stay unchanged.
- Added three regression tests; all 207 tests, lint and production build passed.
  Bilingual browser QA verified mixed input, copying, clearing and single-layer decoding.
- No new tools, dependencies, infrastructure or development wave were added.

---

## CSV Blank Sorting Maintenance (Oct 22)

**Complete (`4834d59`); 60 tools remain live.** Continued workday maintenance.

- Treat whitespace-only cells as blank for sorting, keeping them last in ascending and
  descending order while preserving original cell content and stable order.
- Keep numeric zero distinct from blank values.
- Added two regression tests; all 209 tests, lint and production build passed.
  Bilingual browser QA verified numeric ordering and blank placement.
- No tools, dependencies, infrastructure or new development wave were added.

---

## CSV Quote Validation Maintenance (Oct 23)

**Complete (`043bd0d`); 60 tools remain live.** Maintenance assigned to Friday.

- Reject malformed quote placement rather than silently joining text after a quoted field
  or accepting quotes inside an unquoted field.
- Added localized physical-line diagnostics in the converter and viewer, with correct
  quoted CR/LF/CRLF line tracking.
- Added four regression tests; all 213 tests, lint and production build passed.
  Browser QA verified rejection, valid escaped/multiline recovery and copying.
- No Saturday workday, new tools, dependencies or infrastructure changes were added.

---

## YAML Conversion Maintenance (Oct 26)

**Complete (`fd2d9fd`); 60 tools remain live.** Continued workday maintenance after
the October 24-25 weekend rest days.

- Handle empty/comment-only YAML documents as JSON null rather than accessing a missing document.
- Reject nonfinite YAML numbers before JSON serialization silently changes them to null.
  Added dedicated English/Chinese error messages; quoted strings remain supported.
- Added three regression tests; all 216 tests, lint and production build passed.
  Browser QA verified comment-only output/copy, rejection, recovery and both languages.
- No new tools, dependencies, infrastructure or development wave were added.

---

## Unit Conversion Maintenance (Oct 27)

**Complete (`f1f27ba`); 60 tools remain live.** Continued workday maintenance.

- Calculate linear conversion ratios before multiplying to avoid unnecessary intermediate
  overflow when the final result is finite.
- Preserve valid same-unit conversions exactly and reject unknown temperature symbols.
- Added three regression tests; all 219 tests, lint and production build passed.
  Bilingual browser QA verified large values, identity conversion, temperature and copy.
- No new tools, dependencies, infrastructure or development wave were added.

---

## Unicode Whole-word Maintenance (Oct 28)

**Complete (`289d0b2`); 60 tools remain live.** Continued workday maintenance.

- Replaced ASCII-only whole-word boundaries with Unicode letter/number/mark/underscore
  boundaries, supporting standalone Chinese and accented words without matching inside longer words.
- Used native match iteration to advance zero-length Unicode matches safely while retaining
  UTF-16 highlight offsets.
- Added four regression tests; all 223 tests, lint and production build passed.
  Bilingual browser QA verified matching, option switching, counts and copied output.
- No new tools, dependencies, infrastructure or development wave were added.

---

## Timestamp Date-control Maintenance (Oct 29)

**Complete (`b4bc810`); 60 tools remain live.** Continued workday maintenance.

- Preserve milliseconds in local date input formatting and permit 0.001-second input steps.
- Pad positive years to at least four digits; return an empty control value for invalid dates
  and nonpositive local years that the date input cannot represent.
- Added three regression tests; all 226 tests, lint and production build passed.
  Bilingual browser QA verified positive/negative millisecond mode changes and copying.
- No new tools, dependencies, infrastructure or development wave were added.

---

## Business Date Performance Maintenance (Oct 30)

**Complete (`07c033c`); 60 tools remain live.** Continued workday maintenance.

- Skip complete weeks before counting the remaining working days, preserving signed
  movement, custom weekends and moved/skipped-day totals within years 1–9999.
- Keep the existing page input limit of 9999 business days.
- Added three regression tests, including 27,559 comparisons against daily counting
  across all valid weekend sets; all 229 tests, lint and production build passed.
  Bilingual browser QA verified the maximum page input, reverse movement, a one-day
  working week and copying.
- No new tools, dependencies, infrastructure or development wave were added.
- Next workday: November 2 (Monday), after the October 31–November 1 weekend.

---

## JSON-to-YAML Numeric Range Maintenance (Nov 2)

**Complete (`d6f39be`); 60 tools remain live.** Continued maintenance after the
October 31–November 1 weekend rest days.

- Reject JSON numbers that parse to Infinity before they become YAML .inf,
  including root values and nested containers.
- Share the nonfinite validator across both conversion directions and provide
  English/Chinese diagnostics; quoted numeric text remains supported.
- Added three regression tests; all 232 tests, lint and production build passed.
  Bilingual browser QA verified rejection, recovery, round trips and copying.
- No new tools, dependencies, infrastructure or development wave were added.
- Next workday: November 3 (Tuesday).

---

## Stable Descending Text Sort Maintenance (Nov 3)

**Complete (`56c4720`); 60 tools remain live.** Continued workday maintenance.

- Apply descending direction inside the line comparator, preserving the original
  order of equal case-insensitive or trimmed comparison keys.
- Keep original line text, first-occurrence deduplication and requested line endings.
- Added three regression tests; all 235 tests, lint and production build passed.
  Bilingual browser QA verified equal-key ordering, counts, deduplication and copying.
- No new tools, dependencies, infrastructure or development wave were added.
- Next workday: November 4 (Wednesday).

---

## Markdown Inline-code Maintenance (Nov 4)

**Complete (`dd76336`); 60 tools remain live.** Continued workday maintenance.

- Protect inline code from subsequent emphasis/link parsing so its syntax stays
  literal while surrounding formatting continues to render.
- Preserve prior HTML escaping and prevent temporary delimiter collisions.
- Added three regression tests; all 238 tests, lint and production build passed.
  Bilingual browser QA verified literal code, surrounding formatting and escaped HTML.
- No new tools, dependencies, infrastructure or development wave were added.
- Next workday: November 5 (Thursday).

---

## Percentage-change Numeric Maintenance (Nov 5)

**Complete (`a66bdb8`); 60 tools remain live.** Continued workday maintenance.

- Avoid subtraction overflow for large opposite-sign finite inputs when the
  resulting percentage change is finite.
- Retain direct subtraction for ordinary small deltas, zero-baseline rejection
  and existing negative-baseline behavior.
- Added two regression tests; all 240 tests, lint and production build passed.
  Bilingual browser QA verified signed/asymmetric large changes, copying and zero rejection.
- No new tools, dependencies, infrastructure or development wave were added.
- Next workday: November 6 (Friday).

---

## Base64 Text Preservation Maintenance (Nov 6)

**Complete (`ff740e9`); 60 tools remain live.** Continued workday maintenance.

- Encode whitespace-only plain text and preserve leading BOM characters during
  UTF-8 decoding, allowing those text values to survive conversion round trips.
- Retain pasted Base64 whitespace tolerance and malformed UTF-8 rejection.
- Added three regression tests; all 243 tests, lint and production build passed.
  Bilingual browser QA verified whitespace, BOM, Unicode, copying and invalid input.
- No new tools, dependencies, infrastructure or development wave were added.
- Next workday: November 9 (Monday), after the November 7–8 weekend.

---

## URL, Markdown and UTM Maintenance (Nov 9–12)

- Nov 9 (`ec39a52`): URL whitespace preservation. URL encoding now accepts whitespace-only text. Decoding preserves literal spaces and newlines at the edges of the input. Component and whole-URL delimiter rules still apply.
- Nov 10 (`a2e2f51`): Markdown ordered-list numbering. The preview uses the first marker as the start number for each ordered list. Later items count up in sequence. A start outside the supported integer range falls back to 1.
- Nov 11 (`1817f5e`): UTM query encoding. The builder replaces existing tracking keys, including percent-encoded spellings, while retaining the order and original encoding of unrelated query entries.
- Nov 12 (`683ef00`): UTM generated-link length validation. The builder checks the final encoded URL against its 20,000-character limit. An oversized result shows a localized message and disables copying.
- All 249 tests, lint and production build passed. Browser checks covered URL
  round trips, list numbering, query encoding, copying and both length messages.
- Next workday: November 13 (Friday).

---

## Hash Result Maintenance (Nov 13)

- Completed (`06d33f1`). The hash generator clears previous results on edits and shows only digests for the current input.
- Added pending and failure messages in both languages. All 249 tests, lint and the production build passed. Browser verification covered known digest values, edits, clearing and copying.
- Next workday: November 16 (Monday).

---

## JWT Decoder Maintenance (Nov 16–17)

- Nov 16 (`9d66be3`), validated decoded header and payload objects and handled null, array and scalar input through the error display.
- Nov 17 (`05889b2`), guarded timestamp date formatting and added localized range diagnostics.
- Added four regression tests. All 253 tests, lint and production build passed. Bilingual browser QA covered errors, recovery, Unicode payload copying and timestamp ranges.
- Next workday is November 18 (Wednesday).

---

## Duration Calculator Validation (Nov 18)

- Completed (`d49d561`). Format guidance appears under the affected input in both languages, and blank fields remain neutral while users enter durations.
- All 253 tests, lint and production build passed. Browser checks covered both fields, recovery, arithmetic and copying.

---

## QR Preview and Download (Nov 19)

- Completed (`cdb269c`). The QR generator shows the preview and PNG download for the current text, size and correction level, with bilingual feedback during generation.
- All 253 tests, lint and production build passed. Browser checks covered setting changes, download links, oversized input and clearing.

---

## JSON String Round Trips (Nov 20)

- Completed (`7565e7c`). The JSON string tool checks the escaped output against its reverse conversion limit and explains oversized results in both languages.
- All 254 tests, lint and production build passed. Browser checks covered the limit message, recovery and copying.

---

## Aspect Ratio Exact Fractions (Nov 23)

- Completed (`a203ba9`). The missing dimension is shown as a simplified exact fraction, consistent across equivalent ratios.
- All 255 tests, lint and the production build passed. Verified the exact fraction in the browser.

---

## Slug Combining Marks (Nov 24)

- Completed (`e0fc9a8`). Slugs drop unattached marks and preserve marks that are part of words.
- All 256 tests, lint and production build passed. Verified emoji-only input, multilingual output and copying in the browser.

---

## Small Percentage Results (Nov 25–26)

- Nov 25 (`1b07caf`). Prevented premature underflow in percentage multiplication and ratios.
- Nov 26 (`aac5134`). Displayed small nonzero results in scientific notation when two-decimal rounding would show zero.
- All 258 tests, lint and production build passed. The Chinese browser preview displayed and copied the expected small result.

---

## ISO Week Date Boundaries (Nov 27)

- Completed (`6dbe0cb`). The calculator returns the week of `9999-12-31` and pads early years in copied week identifiers.
- All 259 tests, lint and the production build passed.

---

## CSV Source Lines and Numeric Inference (Nov 30–Dec 2)

- Nov 30 (`f4a1985`). Report the source line for CSV-to-JSON column-count errors.
- Dec 1 (`bc05743`). Use the same source line information in the CSV table viewer.
- Dec 2 (`6a24e6a`). Preserve nonzero CSV numbers as strings when conversion would round them to zero.
- All 262 tests, lint and production build passed.

---

## Image Export Maintenance (Dec 3–4)

- Dec 3 (`96bc751`). Keep linked resize dimensions within the supported side and pixel limits.
- Dec 4 (`c6046b7`). Preserve dot-prefixed source names in generated image downloads.
- All 264 tests, lint and production build passed.

---

## Numeric Boundary Maintenance (Dec 7–10)

- Dec 7 (`908a76f`). Preserve tiny nonzero px/rem results in the output.
- Dec 8 (`0eb515c`). Reject px/rem input and conversion underflow instead of returning a false zero.
- Dec 9 (`8e4a15e`). Avoid intermediate overflow in temperature conversion.
- Dec 10 (`3ea7250`). Avoid intermediate overflow and underflow in metric and imperial BMI calculations.
- All 268 tests, lint and the production build passed.

---

## Text Sorting and Find and Replace (Dec 11, 14–16)

- Dec 11 (`56db832`). Sort numeric lines consistently when labels are mixed in.
- Dec 14 (`b1612d0`). Reuse one collator per sort.
- Dec 15 (`df76c78`). Share matches between the replacement count and preview.
- Dec 16 (`1b7ce4b`). Support Unicode case pairs in literal searches.
- The December 16 record review excluded weekends and avoided counting the December 7–10 changes twice. The four maintenance commits above were made on December 17.
- All 271 tests, lint and the production build passed.

---

## Text Tool Maintenance (Dec 17–18)

- Dec 17 (`a212ca9`). Preserve exact ordering for long decimal integer IDs.
- Dec 18 (`9a1d177`). Limit preview highlights to the first 1,000 matches while replacing every match.
- All 273 tests, lint and the production build passed.

---

## Word Counter Maintenance (Dec 21–22)

- Dec 21 (`5a30a57`). Count grapheme clusters in both character totals.
- Dec 22 (`b524986`). Keep combining marks and internal apostrophes within words when estimating reading time.
- All 275 tests, lint and the production build passed.

---

## Case Converter Maintenance (Dec 23–24)

- Dec 23 (`e402040`). Preserve combining marks and capitalize supplementary Unicode letters in naming styles.
- Dec 24 (`4a2f653`). Recognize sentence boundaries around quotes, brackets and Chinese punctuation.
- All 277 tests, lint and the production build passed.

---

## Text Formatting and Counting (Dec 25 and 28)

- Dec 25 (`77dc57d`). Capitalize single-quoted titles while preserving internal apostrophes.
- Dec 28 (`29ac411`). Count mixed line endings and Unicode paragraph separators.
- All 279 tests, lint and the production build passed.

---

## Tool Backlog (pick from here)

Built ones are struck through; the rest are still fair game.

Text: ~~word/char counter~~ · ~~case converter~~ · ~~remove duplicate lines~~ · ~~text sorter~~ · ~~find & replace~~ · ~~text diff~~ · ~~lorem ipsum~~
Encode: ~~Base64~~ · ~~URL~~ · ~~JWT decoder~~ · ~~HTML entities~~
Data: ~~JSON formatter~~ · ~~JSON ↔ CSV~~ · ~~JSON ↔ YAML~~
Color: ~~hex ↔ rgb~~ · ~~color picker~~ · ~~gradient generator~~ · ~~contrast checker~~
Image: ~~compressor~~ · ~~resizer~~ · ~~format converter~~ · ~~crop~~ · ~~favicon generator~~
Time: ~~unix timestamp~~ · ~~timezone converter~~ · ~~countdown~~ · ~~world clock~~ · ~~meeting planner~~
Generators: ~~password~~ · ~~UUID~~ · ~~QR code~~ · ~~hash~~
Dev: ~~number base converter~~ · ~~regex tester~~ · ~~cron explainer~~
Other: ~~markdown preview~~ · ~~unit converter~~ · ~~percentage calculator~~ · ~~BMI calculator~~ · ~~tip calculator~~
