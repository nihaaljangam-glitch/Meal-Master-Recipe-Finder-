# 🎌 Anime Next Watch Generator

> Can't decide what to watch next? Let us pick for you.

A clean, fast web app that surfaces top-trending anime and lets you filter by genre or top rating — complete with expandable synopsis cards so you know what you're getting into before you commit.

---

## Features

- **Trending List** — Pulls currently trending anime from the Jikan API in real time
- **Genre Filter** — Browse by genre (Action, Romance, Isekai, Horror, etc.)
- **Top Rated Filter** — Switch to the highest-rated anime of all time
- **Synopsis Cards** — Expandable cards showing title, cover art, score, and plot summary
- **Responsive UI** — Works on desktop and mobile

---

## Demo

> Coming soon — add a screenshot or live link here once deployed.

---

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript (Vanilla)
- **API:** [Jikan REST API v4](https://docs.api.jikan.moe) — unofficial MyAnimeList API, no key required
- No backend required — runs fully in the browser

---

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- (Optional) [VS Code](https://code.visualstudio.com/) + Live Server extension

### Installation

1. **Clone the repo**
   ```bash
   git clone https://github.com/nihaaljangam-glitch/Anime-Next-Watch-Generator.git
   cd Anime-Next-Watch-Generator
   ```

2. **Open the app**

   Option A — open directly:
   ```bash
   open index.html
   ```

   Option B — use a local dev server (recommended to avoid CORS issues):
   ```bash
   npx serve .
   ```
   Then visit `http://localhost:3000`.

---

## API Reference

This project uses the free, public **Jikan REST API v4** — no API key required.

- `GET /v4/seasons/now` — Fetch currently airing / trending anime
- `GET /v4/top/anime` — Fetch top-rated anime
- `GET /v4/anime?genres={id}` — Fetch anime by genre

Full docs: [https://docs.api.jikan.moe](https://docs.api.jikan.moe)

---

## Project Structure

```
Anime-Next-Watch-Generator/
├── index.html          # App entry point
├── css/
│   └── styles.css      # Layout and card styles
├── js/
│   ├── app.js          # UI logic, event listeners
│   └── api.js          # Jikan API fetch calls
└── assets/
    └── images/         # Icons and placeholder art
```

---

## Usage

1. Open the app — the **Trending** list loads automatically
2. Use the **Genre** dropdown to filter by category
3. Click **Top Rated** to switch to all-time rankings
4. Click any card to expand the **Synopsis** section

---

## Roadmap

- [ ] Random anime shuffle button
- [ ] Watchlist saved to LocalStorage
- [ ] Pagination / load more
- [ ] Dark / light mode toggle
- [ ] Search by title

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add: your feature description"`
4. Push and open a Pull Request

---

## License

This project is licensed under the [MIT License](LICENSE).

---

Made with ❤️ by [nihaaljangam-glitch](https://github.com/nihaaljangam-glitch)
