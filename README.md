# CR7 — Cristiano Ronaldo Tribute

A cinematic, scroll-driven web tribute to **Cristiano Ronaldo**, built with plain HTML, CSS, and vanilla JavaScript. Scrolling scrubs pinned highlight footage frame by frame, paired with chapter callouts, animated Champions League stat counters, and an emerald-and-gold editorial layout.

## Pages

### `index.html` — Ronaldo Scroll Film
- **Scroll-scrubbed hero video** pinned in a sticky stage (`goal.mp4` with `goal.webp` poster) and eased via `requestAnimationFrame`.
- **Synced chapter panel** that updates as you scroll through the clip (*THE RISE*, *The EXPLOSION*, *The Strike*, *The SIUUUUUUUU*).
- **Legacy section** highlighting acceleration, finishing instinct, and tribute overview.
- **Still Frame spotlight** pairing the poster frame with a quote.
- **Final Whistle** closing section prompting users to scroll back up to replay.

### `mr.ucl.html` — MR. UCL
- Dedicated **UEFA Champions League** tribute page with its own scroll-scrubbed hero (`mr ucl.mp4` / `mr.ucl.webp`).
- **Animated stat counters** triggered via `IntersectionObserver` (**140** goals, **183** appearances, **5** titles, **7** finals).
- **Iconic Nights** cards covering the **2008 Moscow Final**, **2014 La Decima**, **2017 Cardiff Double**, and **2018 Bicycle Kick** vs. Juventus.

## Tech Stack

- **HTML5** — semantic sections and inline video playback (`playsinline`, `preload="auto"`)
- **CSS3** — CSS custom properties, responsive Grid layouts, frosted sticky navbar (`backdrop-filter`), and scroll-reveal/keyframe animations
- **Vanilla JavaScript** — smooth scroll-to-video-time easing (`requestAnimationFrame`) and `IntersectionObserver`-driven reveals and counters
- **Zero build step or external dependencies**

## Repository Structure

```text
ronaldo-tribute/
├── index.html      # Main scroll-driven tribute page
├── styles.css      # Core design tokens, navbar, scroll stage & layout styles
├── mr.ucl.html     # UEFA Champions League tribute page (with inline JS)
├── mr.ucl.css      # Page-specific styles for MR. UCL
└── goal.webp       # Hero poster & spotlight image
```

> **Note on local assets:** The HTML files also reference `script.js`, `goal.mp4`, `mr ucl.mp4`, and `mr.ucl.webp`. Those files are not currently committed in this repository, so add them alongside the HTML files locally to enable full scroll-scrubbed video playback.

## Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/tanaydeshmukh7/ronaldo-tribute.git
   cd ronaldo-tribute
   ```
2. (Optional) Place `script.js`, `goal.mp4`, `mr ucl.mp4`, and `mr.ucl.webp` in the project root for full video playback.
3. Open `index.html` in a browser, or serve the folder locally:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.
