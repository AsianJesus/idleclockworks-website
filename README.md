# Idle Clockworks — Multi-Game Studio Website

Static studio homepage, per-game pages, and per-game Privacy Policies for **Idle Clockworks** (`idleclockworks.com`), hosted for free on **GitHub Pages**.

## Site Structure

```text
.
├── index.html                           # Idle Clockworks studio homepage + games catalog
├── privacy.html                         # Privacy Policies Hub (lists all games)
├── styles.css                           # Shared responsive stylesheet
├── CNAME                                # Custom domain (idleclockworks.com)
├── .nojekyll                            # Direct static hosting on GitHub Pages
├── assets/
│   └── tacticalpoop/                    # Per-game images (app-icon, hero-banner, touch icon)
└── games/
    └── tacticalpoop/
        ├── index.html                   # https://idleclockworks.com/games/tacticalpoop/
        └── privacy/
            └── index.html               # https://idleclockworks.com/games/tacticalpoop/privacy/
```

## App Store Connect URLs (TacticalPoop)

- **Privacy Policy URL:** `https://idleclockworks.com/games/tacticalpoop/privacy/`
- **Support URL:** `https://idleclockworks.com/games/tacticalpoop/#support` (or `https://idleclockworks.com/#support`)
- **Marketing URL (optional):** `https://idleclockworks.com/games/tacticalpoop/`

## How to Add a New Game

1. **Add artwork:** Create `assets/<game-slug>/` with `app-icon.jpg` and `hero-banner.jpg`.
2. **Create game & privacy pages:** Copy `games/tacticalpoop/` to `games/<game-slug>/` and update:
   - `games/<game-slug>/index.html` (game title, description, store links, artwork)
   - `games/<game-slug>/privacy/index.html` (effective date, SDKs/ads/cloud saves specific to that game)
3. **Link it from the studio pages:**
   - Add a new `<article class="game-card">` in `index.html` under `#games`.
   - Add a new `<article class="policy-card">` in `privacy.html`.
4. **Publish:**
   ```bash
   git add .
   git commit -m "Add <Game Name> page and privacy policy"
   git push
   ```

Your new game's Privacy Policy will automatically be live at:
`https://idleclockworks.com/games/<game-slug>/privacy/`

## Local Preview

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
