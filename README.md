# AdsKe — Kenya's Classifieds, Reimagined

A mobile-first classifieds marketplace concept for the Kenyan market, built as a single-page vertical snap-scroll feed inspired by TikTok/Reels-style browsing — instead of scrolling a flat list of listings, users swipe through ads one at a time.

## What it does

- **Vertical snap-scroll feed** of classified ads (cars, phones, property, electronics, furniture, services)
- **Category filter bar** for quickly narrowing the feed
- **Post an ad** via a modal form with media upload (simulated) and category selection
- **Contact seller** directly — call or WhatsApp, with a native `navigator.share` fallback
- **Like / mark interested** on ads, persisted across sessions via `localStorage`
- **Search** with live suggestions
- **Gesture support** — long-press on a card opens a contact choice sheet
- **Lightweight event tracking** (`trackEvent`) hooks in place for future analytics

## Tech stack

- Vanilla HTML, CSS, and JavaScript — no framework, no build step
- Google Fonts (Inter, Space Grotesk)
- `localStorage` for client-side persistence (liked/interested ads)
- Native Web APIs: `navigator.share`, `navigator.clipboard`

This is a front-end prototype — there's no backend yet. Ad data currently lives in a hardcoded `ADS` array in the script. A planned next step is migrating this to a Next.js + Supabase stack for real listings, auth, and persistence.

## Running it locally

No install or build step required.

```bash
git clone https://github.com/<your-username>/adske.git
cd adske
```

Then either:
- Double-click `index.html` to open it directly in a browser, or
- Serve it locally (recommended, avoids some browser file:// restrictions):

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Screenshots

_Add 1–2 screenshots here — e.g. the main feed view and the post-ad modal:_

```markdown
![Feed view](./screenshots/feed.png)
![Post ad modal](./screenshots/post-modal.png)
```

## Roadmap

- Migrate from hardcoded `ADS` array to a Supabase-backed database
- Real authentication for sellers
- Recommendation/personalization layer (implicit signal capture, affinity scoring)
- Image upload to storage instead of the current simulated upload
