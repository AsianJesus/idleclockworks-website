# Idle Clockworks — TacticalPoop Website

Static homepage and iOS App Store privacy policy for **TacticalPoop** by **Idle Clockworks** (`idleclockworks.com`), built for free hosting on **GitHub Pages**.

## Files

- `index.html` — TacticalPoop & Idle Clockworks homepage + iOS player support & FAQ
- `privacy.html` — App Store–ready Privacy Policy (available at `https://idleclockworks.com/privacy` and `https://idleclockworks.com/privacy.html`)
- `styles.css` — Responsive styles matched to the TacticalPoop icon & launch artwork
- `assets/` — Game app icon, Apple touch icon, and launch screen banner
- `CNAME` — Custom domain configuration (`idleclockworks.com`) for GitHub Pages
- `.nojekyll` — Disables Jekyll builds for fast, direct static hosting

## Before You Submit to the App Store

1. **Support Email:** Search for `support@idleclockworks.com` in `index.html` and `privacy.html` and replace it if you use a different inbox (for example, a Gmail address or Cloudflare Email Routing forwarded address).
2. **App Store Link:** Once your app listing is live, update the primary button `href` in `index.html` (marked with `TODO`) to your Apple App Store URL.
3. **Third-Party SDK Check:** If TacticalPoop uses ads (AdMob, Unity Ads), analytics (Firebase), or Apple Game Center, update **Section 2D** in `privacy.html` so it matches your App Store Connect **App Privacy** questionnaire.

## Local Preview

Run a local server from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000` and `http://localhost:8000/privacy.html`.

## Deploying to GitHub Pages

```bash
git init -b main
git add .
git commit -m "Initial TacticalPoop website and privacy policy"
git remote add origin https://github.com/<YOUR-USERNAME>/<YOUR-REPO>.git
git push -u origin main
```

Then in your GitHub repository:
1. Open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
3. Under **Custom domain**, confirm `idleclockworks.com` is set, then check **Enforce HTTPS** once DNS finishes propagating.

## DNS Records at Your Domain Registrar

Point `idleclockworks.com` to GitHub Pages by adding these DNS records:

| Type | Host / Name | Value |
| --- | --- | --- |
| `A` | `@` | `185.199.108.153` |
| `A` | `@` | `185.199.109.153` |
| `A` | `@` | `185.199.110.153` |
| `A` | `@` | `185.199.111.153` |
| `CNAME` | `www` | `<YOUR-USERNAME>.github.io` |

## App Store Connect URLs

- **Privacy Policy URL:** `https://idleclockworks.com/privacy`
- **Support URL:** `https://idleclockworks.com/#support`
- **Marketing URL (optional):** `https://idleclockworks.com/`
