# Implementation details

The goal is to build a tool with basic js and CSS for modern browsers. No
bloated JS frameworks.

- view layer is [Alpine.js](https://alpinejs.dev) (vendored under
  `src/assets/`). A single `x-data="app()"` factory on `<body>` owns the
  reactive state; `<template x-for>` renders the feed list and entry
  list directly in `index.html`. The drag resizer lives in its own small
  `resizer()` factory.
- Miniflux entry bodies contain HTML, which we render inside a sandboxed
  `<iframe sandbox="allow-same-origin">` for isolation. The iframe is
  mounted imperatively (Alpine doesn't help with iframe content windows)
  and resized to its content height via a `ResizeObserver`.
- uses the Miniflux native API: https://miniflux.app/docs/api.html

## UI

Two-panel layout:

- **left panel**: feed list. The `Feeds` header and the `Sign out` button (a ⏻ power icon)
  stay pinned at the top while the list scrolls below. Each row is
  `favicon · title · unread count`; rows with zero unread are grayed out;
  the active feed gets a left accent stripe. The vertical divider between
  the two panels is draggable and the width persists.
- **right panel**: entry list. A toolbar at the top stays pinned and
  carries: feed name on the left, then `Mark all read` (whole feed, via
  Miniflux's `PUT /v1/feeds/{id}/mark-all-as-read`), `Mark all unread`
  (loaded entries only — no equivalent server endpoint exists). There
  is deliberately no unsubscribe button (too easy to hit by accident);
  manage subscriptions in Miniflux itself. Below the toolbar, one row per
  entry showing `title · date · ● unread / ○ read` (date is `now` within a minute, `today`, `yesterday`, `N days` up to 30, then `YYYY-MM-DD`).
  Read rows are muted; click the dot to toggle status without expanding.
  Entries load 25 at a time; scrolling near the bottom of the panel
  fetches the next page (`?offset=` + `?limit=`) and appends until
  the feed's `total` is reached. In unread-only mode the request adds
  `?status=unread`, so Miniflux filters server-side and read entries are
  never fetched.
- **expanded entry**: only one entry can be open at a time (clicking a
  new one closes the previous). The open entry's summary pins to the top
  of the reader pane via `position: sticky` so it's always one click away
  from collapse. The article body renders in a lazy-mounted iframe that
  auto-sizes — no inner scrollbar, the right panel scrolls. Inside the
  open body, a `Fetch full content` button calls Miniflux's
  `/v1/entries/{id}/fetch-content?update_content=true` to scrape the
  original page; the iframe's `srcdoc` is updated in place.
- expanding an unread row also marks it read (optimistic + counter sync).
- **narrow screens** (`@media (max-width: 720px)`): the grid collapses to
  one column and the resizer is hidden. The feed panel turns into a
  fixed slide-out drawer (`.open` driven by `drawerOpen`) over a
  backdrop. The entry toolbar is always shown so its `☰` button stays
  reachable, and it reads `☰ · feed name · ⋯`. The feed actions sit in
  `<div id="feed-actions" popover>`. On wide screens it is
  `display: contents`, so the buttons render inline as before. On
  narrow screens it is a native popover menu opened by `⋯`. Each
  action button also carries `popovertargetaction="hide"` so the menu
  closes after a tap. Light dismiss comes from the browser, with no
  JS. The article iframe CSS has its own `max-width: 720px` query for
  tighter padding.

## Keyboard shortcuts

A single `keydown` listener at window level dispatches by `event.key`.
Modifiers and focused form elements are filtered out at the listener.

`?` toggles a help overlay listing all shortcuts (`helpVisible` in state);
while it's open every other shortcut is suppressed and `Esc` closes it.
`Shift+K` / `Shift+J` mark all loaded entries above / below the open
entry as read — same bulk `PUT /v1/entries` + optimistic-revert pattern
as `Mark all unread`, and same loaded-entries-only scope.

`Shift+M` toggles `unreadOnly` (unread-only mode) and reloads the active
feed under the new filter (`?status=unread` on, no status filter off).
Hiding keys off the
`wasRead` snapshot, not live status, so reading an entry in this mode
never removes it from the list — only a reload / feed re-select / mode
re-toggle re-evaluates. Because the server's unread set shrinks as you
read, `entriesOffset()` pages from the count of loaded entries that are
still unread rather than `entries.length` (otherwise the next page would
skip one entry per entry read); appended pages are deduped by id in case
another client changed statuses meanwhile. `j` / `k` navigate the
filtered `visibleEntries` list so they skip hidden rows;
`Shift+K` / `Shift+J` still operate on all loaded entries (marking a
read entry read is a no-op, so the scopes agree in practice). A short
first page can leave the entry panel too short to ever fire the
infinite-scroll handler, so `fillEntryScroll()` keeps calling
`loadMoreEntries` after each page (and on feed select) until the panel
overflows or the feed is exhausted. A `−` / `+` button left of
the `Sign out` (⏻) button in the feeds-panel header toggles the mode too (the only way
on touch devices): `−` hides read items, and while the mode is on it
turns into an accent `+` pill that shows them again.

A future iteration can inject a forwarder into the iframe `srcdoc` to
bubble keys back to the parent so shortcuts work while focus is inside
an article.

## Reactive state shape

A single Alpine store on `<body>`:

| field | purpose |
|---|---|
| `authed` | drives `x-show` between `#login` and `#app`; initialised from `localStorage` to avoid a flash of the login form on reload |
| `feeds` | array of feed objects; rendered via `x-for` |
| `counts` | `{feedId: unread}`; single source of truth for the unread number and `.zero` gray-out class |
| `iconsById` | `{iconId: data-url-payload}`; persisted via localStorage; drives the favicon `<img src>` |
| `activeFeedId` | which feed's entries are loaded |
| `entries` | array of entry objects (paginated, appended on scroll); rendered via `x-for` |
| `entriesExhausted` | set when the last page reached the server's reported `total` (or came back empty); drives the `hasMoreEntries` getter for infinite scroll. True while a feed's first page is loading |
| `entriesGen` | bumped on every `selectFeed` (feed switch or `Shift+M` reload); in-flight entry responses from an older generation are dropped |
| `entriesLoading` | in-flight lock for `loadMoreEntries`, prevents double-fetch from rapid scroll events |
| `expandedEntryId` | the single open entry, drives `:open` on each `<details>` |
| `helpVisible` | whether the `?` shortcut-help overlay is shown |
| `drawerOpen` | mobile feed drawer open; starts `true` when the URL has no `#feed=`, closed by picking a feed, the backdrop, or `Esc`. Has no effect on wide screens (CSS only reads it under the narrow breakpoint) |
| `unreadOnly` | unread-only mode (`Shift+M`, see above); persisted to localStorage. The lists render from the `visibleFeeds` / `visibleEntries` getters. `visibleEntries` hides entries whose `wasRead` snapshot (taken when the page loaded) is true; unread entries and the expanded entry are always visible. `visibleFeeds` keeps the active feed and passes everything through while `counts` is still empty so the list doesn't blank out before the counters endpoint returns |
| `feedsWidth` | resizer width; written by `resizer().onEnd`, persisted to localStorage |

Mutations are optimistic: status toggles, mark-all, and counter
adjustments all update reactive state first, then issue the API call,
and revert on failure.

## Feed list composition

The left panel is built from three Miniflux endpoints loaded lazily so
the list renders as soon as the first one returns:

- `GET /v1/feeds` — titles and icon references; populates `feeds`
  immediately so the skeleton appears.
- `GET /v1/feeds/counters` — per-feed unread counts; fills `counts`
  reactively, which updates every row's number and `.zero` class in
  place.
- `GET /v1/icons/{id}` — one request per unique icon (fanned out in
  parallel); cached results from previous sessions appear instantly,
  newly-fetched ones merge into `iconsById` and trigger an in-place
  `<img>` src update.

## Styling

- [modern-normalize](https://github.com/sindresorhus/modern-normalize)
  vendored locally at `src/assets/modern-normalize.css` as the CSS reset.
- a small custom stylesheet on top — no framework.
- UI uses the system sans-serif font stack; article bodies use the
  system serif stack (`ui-serif, Georgia, ...`) for a reader-mode feel.
  Both stacks include native CJK families ordered Chinese > Japanese >
  Korean (`PingFang SC` / `Hiragino Sans GB` for sans, `Songti SC` /
  `STSong` for serif, then JP / KR fallbacks), so Han glyphs render
  with the Chinese variant on macOS.
- single parchment/sepia palette (cream background, warm dark brown
  text), used everywhere — no dark mode in v1.
- article column fills the right panel (no max-width cap in v1).
- compact-ish density in the feed/item lists, roomier line-height in
  the article body.
- the entry-list toolbar and the feeds-panel header both sit outside
  their scrolling containers (the panels are flex columns with the
  scrollable region tucked inside) so they stay put. The open entry's
  summary uses `position: sticky; top: 0` inside the inner scroll
  container so it pins right below the toolbar.
- scrollbars are hidden everywhere — `scrollbar-width: none` plus a
  `::-webkit-scrollbar { display: none }` rule on `.feeds-scroll` /
  `.entry-scroll`, and the same pair injected into the article iframe's
  inline `<style>`. Wheel, trackpad, and keyboard scrolling all still
  work.

## Future plans

### Per-entry CJK language detection

Miniflux's feed and entry models don't expose a `language` field, so we
currently rely on browser per-glyph fallback through the font stack.
That works for the dominant language but draws Han characters with
whichever CJK font appears first in the stack — wrong when a Japanese
feed sits in a Chinese-first stack (e.g. 直 / 骨 / 様 have different
glyph conventions per region).

The plan is to detect the script client-side on the first ~200 chars of
each title/body and tag the DOM with `lang`:

- Hangul (U+AC00–D7AF) present → `lang="ko"`
- Hiragana / Katakana (U+3040–30FF) present → `lang="ja"`
- Han (U+4E00–9FFF) present, no Hangul/Kana → `lang="zh"`
- otherwise no `lang` attribute, default stack applies

`lang` goes on each entry `<li>` (so the title in the list uses the
right font) and on the iframe `<html>` element (so the article body
does too). CSS uses `:lang(zh|ja|ko)` selectors to swap to per-language
font stacks.

Skipped for now because the per-glyph fallback already looks "okay
enough" on a Chinese-dominant set of feeds.
