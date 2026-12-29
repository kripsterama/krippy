# krippy.ai — Spec

Personal landing page for Krippy (Anil Kripalani): "Enterprise AI executive and crypto native."
A single full-screen, interactive particle field that morphs between six "forms" (tabs).

Planned and proposed work lives in [features.md](features.md).

## Hosting & repo

- **Repo:** https://github.com/kripsterama/krippy (branch `main`)
- **Hosting:** GitHub Pages with a custom domain via `CNAME` → `krippy.ai`
- **No build step.** Everything ships as static files; edits to `index.html` go live on push.
- Files are often added via GitHub's web "Add files via upload", so pull before editing locally.
- `.gitignore` excludes `.DS_Store`.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole site: markup, CSS and JS in one file (~1,500 lines) |
| `ape-model.js` | The 3D ape bust as a base64 GLB (`window.APE_GLB`, ~4.5 MB), loaded async after the page is up |
| `art/u1–u5.webp` | Unbounded Collective portraits for the Art gallery wall |
| `nft/n1–n6.webp` | NFTs that orbit the ape on the On-chain tab |
| `CNAME` | Custom domain for GitHub Pages |
| `sitemap.xml` | Sitemap for search engines. Lists only `https://krippy.ai/`, since the site is one page and tabs have no URLs of their own. Add an entry here if a page gets its own URL |
| `robots.txt` | Allows all crawlers and points them to `sitemap.xml` |

## External dependencies

- Google Fonts: **Unbounded** (display) and **IBM Plex Mono** (UI text)
- three.js r128 (cdnjs) + GLTFLoader (jsdelivr), used only for the ape model
- YouTube, only on the Film tab: the poster image (`i.ytimg.com`) loads when the tab first opens, and the `youtube-nocookie.com` player only when the visitor presses play

## Layout

- One full-bleed canvas (`#field`) of particles that react to the pointer.
- Name top-left, profile links top-right (LinkedIn, GitHub).
- Caption (eyebrow, title, line, CTA link) and the form switches pinned bottom-left.
- A hint line under the switches that disappears after the first interaction.
- Dark only, by design (`color-scheme: dark`). Palette tokens on `:root`: ink `#08070f`, fg `#f3eefb`, muted, amber `#ffb957`, rose `#ff5d8f`.

## The six forms (tabs)

Defined in the `forms` array in `index.html` (~line 320). Buttons are `#form-0`…`#form-5` with `data-i`.

| # | Button | Eyebrow / Title | Visual | CTA |
|---|---|---|---|---|
| 0 | krippy | "Hello, I'm" / Krippy | Particles sampled from the word "krippy" set in Unbounded; tapping it starts **Starfall** | Play Starfall button |
| 1 | on-chain | "Since 2013" / On-chain | 3D ape model with a light halo; NFTs from `nft/` orbit it | NightWatch on ETHGlobal (ETHOnline 2026 build) |
| 2 | art | "Unbounded Collective" / Art | Five portraits on a curved CSS-3D gallery wall with gallery light and motes; holds longer (16 s) | Collection on OpenSea |
| 3 | music box | "Now playing" / Music Box | Particle music box (pinned drum, comb, notes) | https://kripsterama.github.io/musicbox/ |
| 4 | games | "My first AI games" / Games | Carousel of arcade cabinets over a neon floor grid; holds `GAMES.length × 5 + 1` s (min 11 s) | "Play <game> ↗" for the game in focus |
| 5 | film | "Visualizing music" / Firebird | A video player framed by particle firebird feathers, with embers drifting up; holds 16 s | "The story" toggle |

## Games tab

- Games are listed in the `GAMES` array (name and URL) right after `forms`. Adding an entry adds a cabinet; nothing else to change. Today: Donkey Kong (https://kong.krippy.ai/) and Blobby Run (https://blobby.krippy.ai/).
- The cabinets are DOM (`#arcade`, CSS-drawn, no images). The particles form only the floor grid, horizon glow and stars (`buildArcade`).
- One cabinet is in focus at a time: centred, lit, "Press start" blinking. The carousel moves to the next game every 5 s (`ARC_STEP`), unless auto-advance is paused, the pointer is down, or reduced motion is on.
- The caption CTA always links to the game in focus (`focusGame`). Clicking a side cabinet brings it into focus; clicking the one in focus opens its game in a new tab. Keyboard focus on a cabinet also brings it into focus.
- Swiping left or right (at least 40 px, mostly sideways), on a cabinet (any speed) or anywhere on the field (a quick flick, under 0.9 s), moves the carousel: left brings in the next game, right the previous one. The end of a swipe never opens a game.
- The tab remembers which game was last in focus.

## Film tab

- Shows Anil's film of the Infernal Dance from Stravinsky's *The Firebird*, hosted on YouTube (unlisted, video id in `FILM_ID`).
- The player (`#film-player`) is DOM over the particle field. It starts as a poster: the YouTube thumbnail with a play button. Nothing plays by itself; pressing play swaps in a `youtube-nocookie.com` iframe with `autoplay=1`, so one click starts the film.
- The particles (`buildFilm`) form a glowing frame round the player, firebird feathers (quill, vanes and an "eye") flaring out from it like flames, a soft haze, and embers (every 7th particle) that drift upward (`tickFilm`). Upward feathers are kept clear of the header.
- While the film plays the field calms: dimmer, less flow, no idle wander, and the embers slow almost to a stop.
- "The story" in the caption opens a panel (`#film-story`) with the story of Stravinsky, the ballet and the film: beside the player on wide screens (the player shifts left and the feathers follow it), under it on phones and portrait screens. It closes with the same button, its × button or Esc.
- Auto-advance never leaves the tab while the film is playing or the story is open.
- Leaving the tab by any route removes the iframe, which stops the film, and closes the story.

## How switching works

Everything funnels through `setForm(i, scatter)` (~line 664), which sets `cur`, drops cohesion so particles re-flow, optionally scatters them, and calls `showCaption(i)`.

`setForm` is called from:
- **Tab button click.** Ends Starfall first if it is running.
- **Auto-advance.** Every `forms[cur].hold || 11` seconds unless paused, in a game, or the pointer is down. Toggled by `#auto-toggle`.
- **Tap on the canvas.** On form 0 it starts Starfall, on other forms it advances to the next one.
- **Arrow keys.** Left and right step through the forms.
- **Starting Starfall.** Forces form 0.

Leaving the Film tab stops the film and closes the story (handled in `setForm`). Taps on the player or the story panel don't count as canvas taps, and arrow keys inside the story panel scroll it instead of changing tabs.

The page always starts on form 0 (`start()` seeds from `forms[0]`). The URL never changes.

## Starfall (game on the krippy tab)

- Stars fall toward the wordmark; the pointer is a shield that knocks them away.
- A star that gets through blasts a crater in the letters; deflections rebuild them. Gold stars, streaks and multipliers.
- Uses a reserved slice of the field's own particles (`RES`) for comets, shield and sparks.
- Ends on word collapse, Stop, Esc, or switching tabs; the score counts however it ends.
- Best score is kept in `localStorage` under `krippy-starfall-best` (wrapped in try/catch).

## Rendering & performance

- WebGL point renderer with a 2D-canvas fallback if WebGL is unavailable; handles context loss/restore.
- Particle count adapts: 38k desktop, 16k on small or touch screens, 5k on the 2D fallback.
- Device pixel ratio capped at 2; resize is debounced (180 ms) and rebuilds all forms.
- Animation pauses when the tab is hidden (`visibilitychange`).
- Start waits for the Unbounded font (max 1.8 s) so the wordmark samples the real glyphs.
- `prefers-reduced-motion`: no scatter, particles start in place, and full cohesion.

## Accessibility notes

- Form switches are a `role="group"` of buttons with `aria-pressed`.
- Caption is `aria-live="polite"`; it is set to `off` during Starfall, and while the Games carousel changes the CTA, to avoid spamming screen readers. Every tab change sets it back to `polite`.
- Each arcade cabinet is a link labelled "Play <game>".
- Film tab: the poster is a button labelled "Play the film: Firebird"; the iframe has a title; "The story" toggle uses `aria-expanded`/`aria-controls`, and the panel is a labelled, focusable `aside`. With reduced motion the embers stay still.
- All gallery and NFT images have descriptive `alt` text.
