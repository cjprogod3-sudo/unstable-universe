# Claude handoff — Unstable Universe Experience

## Goal

Continue improving an unofficial Unstable Universe fan video library without breaking its live playlist, privacy model, or Cloudflare Worker deployment.

Live site: https://unstable-universe.cjprogod3.workers.dev/

Repository: https://github.com/cjprogod3-sudo/unstable-universe

## Current working behavior

- The catalog uses only this supplied official playlist: `PLzdPgQvHT2bpN6XE_i_SnTErvBtKycHwg`.
- **Refresh playlist** follows all YouTube API pages and currently loads 166 videos in official playlist order.
- Videos play in an embedded `youtube-nocookie` player.
- The browser saves a local profile name, favorites, 1–5 personal ratings, watched state, and player resume position with `localStorage`.
- Filters include creators, personal-library states, search, sorting, and clearly labeled automatic keyword tags.
- Creator identities use real Minecraft item images and themes:
  - Wemmbu: purple + mace
  - Parrot: green + spyglass
  - Spoke: rainbow/pink-cyan + totem
  - FlameFrags: red + netherite sword
  - F0_olish: amber + trial key (restored as its own filter; it was previously lumped into "Other")
  - All creators: cyan + nether star
- The UI is responsive, keyboard reachable, reduced-motion aware, and uses a dark liquid-glass visual system.

## Upgrade round 2 (Claude, Nov 2026)

Everything is still browser-local. No accounts, no community voting, no invented lore.

- **Creator transitions** (Web Animations API, transform/opacity only): mace drop + purple shockwave, spyglass lens zoom, totem pop + rainbow burst, netherite sword slash + red wipe, trial key turn, nether star burst. They are cancellable: rapid switching cancels the previous run, and Esc or a click skips. They never block clicks (`pointer-events: none`).
- **Sound effects** are synthesized with Web Audio (no audio files). No sound plays before the first user gesture. Mute is in the nav and on `M`; volume is in Settings.
- **Visual presets**: Minimal / Balanced / Cinematic (`body[data-fx]`). `prefers-reduced-motion` forces Minimal.
- **Library**: Watch later, Bookmarked, per-chip counts, sorts (oldest, most viewed, longest, shortest), length + upload-year filters, a "Continue watching / Watch later" shelf, random unwatched, per-collection empty states, and a "why this tag" tooltip showing the keyword match.
- **Shareable URLs**: `?creator=Parrot&list=Watch+later&tag=War&q=vault&sort=views&len=long&year=2025` and `?v=VIDEO_ID` deep links.
- **Player**: theater mode, a mini player (the same `<dialog>` re-shown non-modally so the iframe never reloads), a resume note with "Start over", local timestamp bookmarks, chapters (**only** when parsed from the uploader's description: first at 0:00, at least 3), up next in the playlist, next from the same creator, "other perspectives" (other creators' uploads within ±3 days), and top YouTube comments behind a click.
- **Bug fixed**: "Watch next" used to close/reopen the dialog, and the async `close` event then destroyed the new player. The player is now torn down synchronously.
- **Bug fixed**: the "Longform" filter regex matched almost every video. It now means 1 hour or longer.
- **Desktop**: Ctrl/Cmd+K command palette (commands + title search), Minecraft-style hotbar (keys 1–9), `/` search, `C` continue, `R` random, and player keys N/F/L/B/T/I.
- **Profile**: favorite creator (opens in that theme), hours watched, progress per creator, highest personal-rated creator, and JSON import (validated) alongside export.
- **API**: `/api/catalog` now also returns `durationSeconds`, `viewCount`, `chapters`, and `unavailable` (private/deleted entries are skipped client-side with a notice). It validates `pageToken`. `/api/comments` validates the video ID format.

## Upgrade round 3 (Claude, Nov 2026)

- **New-upload banner**: a large "New Unstable video!" banner at the top when a playlist video was uploaded within **2 days of the last successful Refresh playlist** (`catalogMeta.refreshedAt`). It hides once that video is watched or dismissed. Dismissals are stored in `unstable-universe-library-dismissed-new-v1`.
- **New uploads** filter chip (My library): videos uploaded within 7 days of the last refresh.
- **Themed background**: a `.theme-wash` layer of per-creator gradients (Spoke is multi-color rainbow), with ambient blobs using `--accent-two`.
- **Interactive items**: each creator has its own item set (e.g. Wemmbu: mace, wind charge, breeze rod, amethyst…; Spoke: totem + rainbow dyes). These are decoration, not lore. Items float and can be grabbed, thrown (they bounce off the screen edges) and clicked (spin, sparks, sound). A mace thrown hard into the bottom edge makes a shockwave. Grabbing only works on empty background (see `BLOCKERS` in `app.js`), so it never steals clicks from buttons, cards or text.
- **Spark trail** on a single `<canvas>` that follows the pointer, rainbow on Spoke. Off in Minimal / reduced motion. The rAF loop stops when nothing is moving and pauses when the tab is hidden.
- **Scrollbars**: filter chips wrap on desktop (no horizontal scroll); on phones they swipe with a hidden bar and a fade edge. Shelves hide their bar and scroll with the mouse wheel. The page scrollbar is thin, transparent and tinted with the theme color.
- **Hotbar** tucks away when idle. It reappears when the pointer nears the bottom center, a number key is pressed, it gets keyboard focus, the small bottom hint is clicked, or (on touch) the page scrolls up.

## Upgrade round 4 (Claude, Nov 2026)

- **Bug fixed**: the page background was painted on `<body>`, which covered every negative-z layer (theme wash, ambient light, floating items) since the original version. It now lives on `<html>`, and body is transparent. Keep it that way, or the background layers disappear again.
- **Liquid glass system**: shared tokens `--lg-tint`, `--lg-sheen`, `--lg-blur`, `--lg-shadow`. Surfaces (`.lg`, cards, dialogs, banner, sidebar, top bar) get a pointer-following specular highlight (`--mx/--my`, set in JS) and a refracted rim (masked gradient border). Video cards use `content-visibility: auto` to keep 166 blurred cards fast. Honors `prefers-reduced-transparency`.
- **Sidebar** (`#sidebar`) holds search, creators, my library, keyword tags, refine (sort/length/year), and settings (preset segmented control, toggles, volume), plus the profile. Three states in `body[data-sidebar]`: `open` (pinned), `rail` (icons only; expands over the page on hover or keyboard focus; toggle with `[` or the chevron; saved in settings), and `drawer` (≤980px, slides in over a scrim, closes after picking a creator or list).
- The old filter panel and settings dialog are gone. `#settingsDialog` now only lists keyboard shortcuts (`?`).
- **Per-video player map: not built.** Nothing in the playlist or YouTube data says where players are. It needs a source (world map + coordinates per video/timestamp) from the owner.

## Upgrade round 5: accounts (Claude, Nov 2026)

- **Server**: `functions/api/account.js`, routed from `worker.js` for `/api/account*`. D1 binding `DB` (database `unstable-universe-accounts`), declared in `wrangler.toml` **without** an ID so Wrangler ≥4.45 auto-creates it on deploy. Tables are created automatically on first request (`CREATE TABLE IF NOT EXISTS`). With no `DB` binding, every endpoint returns 503 and the UI says accounts aren't switched on.
- **Endpoints**: `POST /register`, `POST /login`, `POST /logout`, `GET /me`, `PUT /profile` (optimistic concurrency via `baseUpdatedAt`, 409 + server copy on conflict), `DELETE /api/account` (password required).
- **Security**: PBKDF2-SHA256 (100k iterations, per-user salt), constant-time compare, session token = 32 random bytes in an `HttpOnly; SameSite=Lax; Secure` cookie with only its SHA-256 stored. Same-origin `Origin` header required on every non-GET. Login is rate-limited per username+IP and sign-up per IP (10 per 15 min). Profiles are capped at 300 KB. There's no email, so **passwords cannot be reset**.
- **Sync model** (`app.js`, "Accounts + cross-device sync"): the local profile stays the working copy. `saveProfile()` marks it dirty and pushes after 2.5 s. Pulls happen on load, on tab focus (≥15 s apart), and on reconnect. If only the server changed, its copy is adopted, so deletions such as un-favoriting propagate. If both sides changed (or on first sign-in), the copies are merged: newest progress per video, union of favorites/watch later/bookmarks, local ratings win. Sync state lives in `unstable-universe-library-sync-v1`. Visual settings stay per-device on purpose.
- Tested end to end with two browser contexts against a SQLite stand-in for D1.

## Upgrade round 6 (Claude, Nov 2026)

- **Name**: Unstable Universe Experience (short name "Unstable UX"). Original icon set in `dist/icons/` (no Mojang art), generated from SVG; `icon.svg` is the source.
- **Installable app**: `manifest.webmanifest` + `sw.js` (both in root and `dist/`). App files are network-first so deploys appear immediately; the catalog falls back to cache offline; textures and thumbnails are cached (max 400). Shortcuts: `?action=continue|storyline|calendar`.
- **Storyline mode** (`settings.storyline`): "next" follows upload date across all creators (`storyOrder()` / `nextUp()`), plus a `storyline` sort option and a hero button that resumes the first unfinished video in story order.
- **Auto-play next** (`settings.autoplay`, default on): a 10-second countdown card over the player when a video ends.
- **Where was I?**: a recap card when the last activity before this visit is more than 8 hours old. It hides after the visitor opens a video or dismisses it (session only).
- **Upload calendar**: a month grid with creator-colored dots; clicking a day lists its uploads.
- **Advancements + inventory**: 26 advancements in `ACHIEVEMENTS`, each unlocking one cosmetic item with a rarity. The first-ever check seeds silently with a single summary toast. Unlocks, day log (`profile.days`), counters and the equipped item are part of the synced profile. Never paid, never loot boxes.
- **Notifications**: web push with an **empty payload** (no encryption needed). The VAPID key pair is generated once and stored in D1 `config`. A cron (`*/30 * * * *`) runs `checkForNewUploads`: the first run seeds `known_videos`, later runs alert about new playlist entries published within 7 days (hidden videos excluded). Dead subscriptions (404/410) are removed. iOS needs the app installed to the Home Screen.
- **Admin** (`ADMIN_USERNAMES` var in `wrangler.toml`, currently `cjprogod3`): announcement banner, featured video, hidden videos, stats, a test push to the current device, and "check playlist now". Public config is at `GET /api/site`.

## Upgrade round 7 (Claude, Nov 2026)

- **D1 query budget fix**: the free plan allows 50 D1 queries and 50 outbound requests per invocation. Known playlist IDs now live in one config row (`known_ids`), not one row per video, and pushes no longer write per subscriber. The cron runs the playlist check, then (only if no alerts went out) either the daily library refresh or a 25-video slice of the moments index. With roughly 40 or more alert subscribers, pushes alone hit the free-plan limit; that needs the paid plan or a queue.
- **Library** (`functions/api/library.js`, `#/library`): reads the wiki's `Unstable_Universe/History` page and up to 100 linked pages (plus `Category:Items`/`Category:Weapons` if they exist) via the **MediaWiki API** (wikitext, not scraping), then parses sections, bullets, links, infobox fields and summaries. Pages are classified as item/character/location/event/faction. Stored as one D1 row (`library`), refreshed daily by the cron, on the first empty GET, or by the admin's "Update from wiki". Text is CC BY-SA 3.0: keep the attribution footer and the per-entry source links. Entered through an End portal animation (skippable; skipped for reduced motion and direct links).
- **Scene Finder** (`functions/api/moments.js`, `#/scenes`): moments come from uploader chapters, timestamps in the top 50 YouTube comments per video (built 25 videos per cron run, refreshed every 3 days, one D1 row `moments`), and the visitor's own bookmarks. Clicking a result opens the player at that second (`openPlayer(id, {start})`).
- **Player redesign**: custom controls over the official embed (`controls=0`) with play/pause, next, ±10s, volume, time, current chapter, bookmark, captions, a speed menu, mini, theater and fullscreen. The scrubber has a hover tooltip and chapter/bookmark markers. Keyboard: K/space, J/L, arrows, M, F, T, I, V, N, B, C, `,`/`.`, S (favorite), W (watch later), 0–9. Tabs: Perspectives (with side-by-side Multi-View and play/pause/seek sync), Moments, Timeline, Context (full description via `/api/video`, clickable timestamps), Notes (`profile.notes`, synced), Comments. The rail holds the episode card, chapters with frame thumbnails (YouTube's auto frames 1/2/3, approximate), up next, and "In the Library" matches. If the IFrame API fails, the native embed is used and the custom controls are hidden.
- **Not built**: a per-video player map (no location data exists) and an Items tab per video (the wiki doesn't map items to episodes).

## Round 8 fix: Library parsing (Claude, Nov 2026)

- The live wiki's History page isn't built with plain `== headings ==` (the first sync produced 1 section, and its 23 pages came only from categories). The History page is now read with `action=parse` (rendered HTML: templates, tabs and transcluded sub-pages already expanded) and parsed by `parseHtmlSections`. That handles h2–h5, TabberNeue/legacy tab panels (as top-level eras), `dl/dt` pseudo-headings, wikitables (one row = one entry) and lists, and strips infoboxes, navboxes, refs, the TOC and edit links. Linked pages come from the parse `links` list plus Characters/Items/Weapons/Locations/Events/Factions categories (up to 150 pages).
- `classify` now trusts exact category roots and character-style infobox fields first, so a page in both "Characters" and "Items" counts as a character.
- Infobox fields drop technical keys (title1, image1, 3d, caption…) and image values; bullet lists become `a · b · c`, shown as tags. URLs become links, values matching a wiki page open that page, and full video titles (Debut, Latest appearance) become play buttons.

## Round 9: fullscreen + pop out (Claude, Nov 2026)

- **Fullscreen** uses the Fullscreen API on `#vstage` (with `navigationUI: 'hide'` and a landscape lock where allowed). Where element fullscreen isn't allowed (iPhone, some Home Screen apps) or the request fails, a CSS fullscreen (`.player-dialog.fake-full`) turns the dialog itself into a 100vw × 100dvh black screen with safe-area padding; Esc/close exits it. Theater mode's height cap no longer applies in fullscreen.
- **Pop out (P)**: Chrome/Edge desktop use Document Picture-in-Picture (a floating window with a plain embed starting at the current second; progress isn't tracked while popped out). Safari and Android switch to YouTube's own player for that video only (`openPlayer(id, {native: true})`; never saved, so later videos use our controls), whose fullscreen view offers the system PiP; a note offers "Switch back to our controls". iOS Home Screen apps can't do PiP (WebKit limitation), so a dialog offers "Open in Safari at m:ss" (`/?v=ID&t=SECONDS`) or the YouTube app.
- **Touch**: when the controls have faded, the first tap on the video only reveals them; the next tap toggles play.
- Deep links accept `&t=SECONDS`.

### Storage keys (do not rename)

| Key | Contents |
| --- | --- |
| `unstable-universe-library-profile-v1` | profile: name, progress, ratings, favorites, **watchLater**, **bookmarks**, **favoriteCreator**, lastVideoId. Old profiles load unchanged. |
| `unstable-universe-library-catalog-v1` | cached catalog |
| `unstable-universe-library-catalog-meta-v1` | last refresh time, unavailable count |
| `unstable-universe-library-settings-v1` | preset, transitions, sound, volume, theater, sidebar (`open`/`rail`) |
| `unstable-universe-library-dismissed-new-v1` | video IDs whose new-upload banner was dismissed |
| `unstable-universe-library-sync-v1` | signed-in username, server `updatedAt` at last sync, dirty flag |
| `unstable-universe-site-config-v1` | cached copy of `/api/site` (announcement, featured, hidden) |

### Deliberately not built yet (owner decision, Nov 2026)

- Accounts, cloud sync, community voting, leaderboards, Episode of the Week: these need a real backend (e.g. Cloudflare D1 + OAuth) plus moderation. The owner chose browser-only for now.
- Interactive map, 3D exploration, character profiles, Unstable Archive, collectible inventory: these need sourced lore, coordinates, and models. Don't invent them. Build only when verified content exists, and label fan reconstructions.
- A rearrangeable widget dashboard: skipped in favour of a few polished interactions, per the design direction below.

## Round 10: F0_olish removed, tier ratings, phone mini player (Claude, Nov 2026)

- **F0_olish removed** at the owner's request: `functions/api/catalog.js` drops his videos (`REMOVED_CHANNEL`), and `app.js` filters any cached copy with `keepVideo`. His theme, transition, sound, item set, advancement and hotbar slot are gone; "The Full Server" now needs 4 creator advancements. Hotbar is 1–5 creators, 6–8 actions.
- **Ratings are tiers**: Coal, Copper, Iron, Diamond, Netherite (`TIERS`), still stored as 1–5 in `profile.ratings`, so old ratings carry over. `tierReaction()` plays a tier-specific sound and effect (soot, copper sparks, iron clang + shake, diamond stars + rays, full-screen Netherite banner with embers). The effect layer is a manual popover so it shows above the player dialog; Minimal preset / reduced motion get sound + toast only.
- **Phone mini player** (≤680px): a compact bottom bar — video on the left, title, play/pause (`#miniPlay`), expand and close. Tap the video or swipe up to expand, swipe down to close. Hotbar hides while it's open.

## Architecture

| Path | Purpose |
| --- | --- |
| `dist/` | The exact static site served by Cloudflare. Update this when changing the UI. |
| `index.html`, `styles.css`, `app.js` | Editable mirrors of `dist/`; keep them synchronized with `dist/`. |
| `functions/api/catalog.js` | Server-side YouTube playlist metadata endpoint. It allows only the supplied playlist ID. |
| `functions/api/comments.js` | Optional top-comments endpoint. |
| `worker.js` | Routes `/api/catalog` and `/api/comments`; serves the static assets otherwise. |
| `wrangler.toml` | Cloudflare Worker configuration. |

## Non-negotiable guardrails

1. Do not put `YOUTUBE_API_KEY` in frontend files, commits, screenshots, logs, or documentation.
2. Keep the key as a Cloudflare Worker secret named `YOUTUBE_API_KEY`.
3. Preserve playlist-only behavior unless the owner explicitly chooses another source. Do not silently broaden the catalog to guessed creator playlists.
4. Do not present auto-tags as official arc names. Keep labels such as “Auto tags” or “Keyword tags.”
5. Do not claim there is a real sign-in system. The current “This device” profile is browser-local and intentionally does not sync between devices.
6. Keep `dist/` current; Cloudflare serves it, not the root HTML/CSS/JS files.
7. Preserve the API pagination loop. A playlist can contain more than 50 videos.

## Strong next ideas

### Library and discovery

- Add a compact “season / era” timeline based on verified upload dates, not invented canon.
- Add drag-to-reorder for the Watch later list.

### Player experience


### Personal library

- Support multiple named browser-local profiles with a profile switcher.
- Add a “rewatch” list (watch later and favorites now exist).
- Add private notes per video, clearly local-only.
- Add rating summaries such as “your highest-rated creator” without treating ratings as community scores.

### Visual polish

- Give every auto-tag a verified Minecraft item identity and a subtle themed glass highlight.
- Add low-motion parallax to the active item artifacts, respecting `prefers-reduced-motion`.
- Add better skeleton states while each 50-video API page is loading.
- Add thumbnail color extraction only if it remains fast and does not block rendering.
- Add a mobile bottom sheet for filters and profile controls.

### Data quality and resilience

- Cache a successful catalog response in Cloudflare KV or Cache API with a short TTL if YouTube quota becomes a concern.
- Add small automated checks for catalog pagination, creator matching, and malformed `localStorage` recovery.
- Add a Content Security Policy once all third-party asset and YouTube domains are finalized.

### Optional future platform work

- Accounts exist now. Possible next steps: passkeys, an optional recovery email, admin tools.
- Add moderation-safe community ratings or comments only with a backend, clear rules, and abuse controls.
- Add analytics only with a visible privacy notice and the owner’s approval.

## Design direction

Keep the site premium rather than cluttered:

- Near-black blue background, translucent liquid-glass cards, soft colored light, and clear typography.
- Minecraft item art should reinforce filters, not become decorative noise.
- The videos and their verified metadata should remain the main content.
- Prefer a few polished interactions over adding many dashboard widgets.

## Verification checklist after any change

1. `node --check app.js` and `node --check dist/app.js`.
2. Check `functions/api/catalog.js`, `functions/api/comments.js`, and `worker.js` as ES modules.
3. Confirm `dist/index.html` references `dist/styles.css` and `dist/app.js` correctly.
4. Deploy and call `/api/catalog?playlistId=PLzdPgQvHT2bpN6XE_i_SnTErvBtKycHwg`.
5. Confirm page two starts at playlist position 51 or later.
6. Open the live site, wait for all pages, and confirm the playlist total, a creator filter, embedded playback, and a locally saved rating.
7. Switch through every creator and confirm each transition ends with no leftover nodes in `#transitionLayer`. Then try Minimal preset and OS reduced motion (instant theme change).
8. In the player: Watch next, Mini player → browse → Expand (video must not restart), a bookmark, theater mode.

## Round 11: the Library, rebuilt (Claude, Nov 2026)

- **Why:** the Worker-side builder only followed links from the History page (23 pages, all typed "item", History parsed into 1 section). Fandom's tabbers (`.wds-tabber`) and the Worker CPU/subrequest limits made it unfixable there.
- **Import now runs in the admin's browser** (`dist/library.js`, `importWiki`): lists every article (`list=allpages`, no redirects, main page skipped), maps redirects to aliases, parses each page with `action=parse` and a real `DOMParser` (portable infoboxes, classic infobox tables, `.wds-tabber` / TabberNeue / legacy tabbers, galleries, thumbnails, `;` sub-headings; strips refs, navboxes, edit links, TOC and "needs an update" notices), classifies it (`classifyPage`: categories + infobox labels; character signals outweigh "Items"), computes backlinks, then uploads 15 pages per request and commits the index. It runs automatically when the admin opens the Library and the copy is older than 24 h, or via "Update from wiki". The browser calls the wiki directly (`origin=*`); if that's blocked it falls back to the admin-only relay `/api/admin/wiki`.
- **Storage** (`functions/api/library.js`): table `wiki_pages(title, data, run, updated)`, index in config `library_v2`. A commit is refused unless ≥90% of the pages for that run were stored, so a failed import never replaces a good library. The cron no longer touches the library.
- **Views:** Browse (type tiles, search over titles/aliases/summaries, category filter, "Main cast"), Timeline (eras = the History page's top-level tabs/headings), and a page reader at `#/library/p/<Title>` (hero, infobox with image switcher, tabs, TOC, "Mentioned on", related videos). Stored HTML is re-cleaned with a tag whitelist when shown (`safeHTML`).
- **Portal:** a CSS-3D stronghold portal room with real block textures (stone bricks, End portal frames, lava pit), 12 eyes of ender placed one by one, the activation boom, and a dive into a canvas End-portal starfield. Repeat visits play a short version. Click/Esc skips; Minimal effects or reduced motion skips it.

## Round 12: Library fit + smarter page types (Claude, Nov 2026)

- Card and header art is pinned to its frame (`position:absolute; inset:0; object-fit:contain`), so tall character renders are never cropped. "Main cast" wraps into a grid instead of scrolling off the screen.
- Page types also read the wiki's first sentence (`summaryType`: the phrase right after "is/was/are/were", e.g. "is a major metropolis" → place, "is a group" → group). It outweighs categories, because the real wiki files groups and places under Characters too.
- `LIB_PARSER` (now 3) is stored in the index; when it's older than the code, the admin's next Library visit re-imports automatically.

## Round 13: Who's watching?, Saved, rotating featured, calendar "since", liquid glass (Claude, Nov 2026)

- **Profiles** (`dist/profiles.js`): Netflix-style picker shown once per visit (inline `<head>` script adds `html.who-pending` before first paint; skipped for `?v=` links; "Ask every time" → `uux-who-off`). Each profile keeps its own data: the active one lives in PROFILE_KEY/SYNC_KEY as before, inactive ones are parked under `uux-profile-data-v1:<id>`; the list is `uux-profiles-v1`, the active id `uux-active-profile-v1` (plain JSON strings, so read with `readValue`, not `safeRead`). Kinds: `local` (this device only) and `account`.
- **One-tap account switching** (`functions/api/account.js`): login/register also store the new session token in a second HttpOnly cookie `uu_keys` (Path=/api/account, up to 6 tokens). `GET /api/account/remembered` lists accounts openable without a password, `POST /api/account/switch {username}` swaps the main session to one of them (`''` steps out to a device profile), `POST /api/account/forget` revokes one. Logout and account deletion drop their token from `uu_keys`. Switching always pushes unsynced changes to the current account before the cookie changes, so profiles never mix.
- **Saved** view (`#/saved`): favorites, watch later, bookmarked moments, with tabs.
- **Featured**: the admin's pick if set, otherwise a random video per 5-hour slot (same for everyone; hash of the slot over the sorted video ids), with a countdown.
- **Calendar**: "since last upload" card per creator, live; clicking jumps to that day.
- **Iron rating glitch**: tier effects shook `<body>` (fixed bars jumped) and iron particles reused the `.shard` class (the rating buttons' styles). Both fixed (`layer.animate`, `.tp-shard`).
- **Liquid glass**: flowing color blobs behind the glass (`.liquid-blobs`), wetter rim and caustic shading, spring "jelly" press, and real SVG backdrop refraction (`#lgRefract`) on the big surfaces in desktop Chromium (`html.lg-refract`).

## Round 14: mobile polish and speed (Claude, Dec 2026)

From a phone/iPad audit (iPhone 390×844, Android 360×740, iPhone sideways 844×390, iPad 820×1180):
- **Video grid draws in batches** (`paintGrid` / `growGrid`, 24 at a time via an IntersectionObserver sentinel). Re-rendering with the same filters keeps the cards already shown and swaps only the changed cards (`gridHTML` diff), so favoriting or rating far down never moves the page. Home went from ~7,500 elements / 1,039 backdrop-blur layers to ~1,800 / 85.
- Small parts inside video cards no longer use `backdrop-filter` (tinted instead). Library/timeline/saved items use `content-visibility: auto` (not video cards: their re-render would shift the scroll). Phones/tablets get 2 moving color blobs without shape morphing.
- iOS: text inputs and selects are 16px on touch screens (no zoom-in); dialogs use `100dvh` heights; the open drawer locks page scroll; safe-area padding in landscape.
- Player: fits a sideways phone (video width from `100dvh`, compact header, extra buttons hidden); speed/captions menu keeps inside the video or, when the video is under 300px tall, becomes a bottom panel moved onto the dialog itself (the video box clips fixed children). Tapping elsewhere closes it.
- Hotbar only on the Videos view. Touch-sized targets (rating tiers 36px, hotbar hint, close buttons, Who's watching checkbox, Library chips). No sticky `:hover` lifts on touch screens; keyboard hints hidden there. Calendar "since" cards 2 per row on phones.
