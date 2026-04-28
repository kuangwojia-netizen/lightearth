# 🌍 Lumina — Global Lights

**A single-page interactive experience where millions of people around the world collectively light up the night map of Earth.**

[![Open Demo](https://img.shields.io/badge/▶️_Open_Demo-HTML-blue?style=for-the-badge)](global-lights-prototype.html)
[![Status](https://img.shields.io/badge/status-Prototype-green)](https://img.shields.io/badge/status-Prototype-green)
[![Made with](https://img.shields.io/badge/Made_with-HTML%2C_Tailwind%2C_Leaflet-orange)](https://img.shields.io/badge/Made_with-HTML%2C_Tailwind%2C_Leaflet-orange)

---

## 🎯 Objective

Lumina creates a **shared, living digital planet** that visualizes global human connection in real time.

- **Global Interaction**: Anyone on Earth can instantly contribute a “light” to their country’s night sky.
- **Collective Impact**: It takes *millions* of individual actions for the map to visibly glow — exactly like real city lights seen from space.
- **Positive Competition**: Leaderboards and live activity create friendly rivalry while celebrating every country’s participation.
- **Emotional Connection**: Scrolling messages from real people + beautiful particle effects turn abstract “users” into a living, breathing global community.
- **Future Monetization Path**: Built-in support for paid “featured messages”, country sponsorships, and premium user features.

The ultimate goal: **make the entire world feel smaller, brighter, and more connected — one click at a time.**

---

## ✨ Features

### Core Experience
| Feature | Description |
|---------|-------------|
| **Dark Night Map** | Beautiful CartoDB dark basemap centered on the world (zoomable & pannable) |
| **Auto Country Detection** | Simulates IP-based geolocation (real version uses ipapi.co / MaxMind) |
| **Light Up Button** | One click adds 4–6 lights to your country (1-hour cooldown in production) |
| **Star Particle System** | Every light spawns twinkling yellow particles inside country borders |
| **Dynamic Heat Visualization** | Markers grow larger, shift from blue → gold, and increase opacity as lights accumulate |
| **Real-time Global Activity** | Background simulation adds lights to random countries every ~6–7 seconds |

### Social & Live Elements
- **Live Scrolling Marquee** — Messages from people around the world scroll continuously (pause on hover)
- **Post Message Modal** — Anyone can publish a short message tagged with their country flag
- **Clickable Leaderboard** — Top 8 (and full modal) sorted by current light count; click any row to fly the map there
- **Country Popups** — Hover/click any marker to see exact light count, rank, and flag
- **Global Pulse Stats** — Total lights today, lights this hour, active countries, online users (live updating)

### Personal & Gamification
- **Your Country Panel** — Shows your detected country, personal light count, and cooldown timer
- **Streak System** (designed) — Light up on consecutive days for multipliers and badges
- **Toast Notifications** — Elegant feedback for every action
- **Keyboard Shortcut** — Press `L` to light up instantly

### Production-Ready Touches
- Fully responsive (Tailwind CSS)
- Smooth fly-to animations and confetti bursts on personal actions
- Accessible color contrast and semantic markup
- Self-contained single-file demo (no build step required)

---

## 🏗️ Architecture

### Prototype (Current)
```
global-lights-prototype.html
├── Tailwind CSS (CDN)          → Modern dark UI
├── Leaflet.js (CDN)            → Interactive map + markers
├── canvas-confetti (CDN)       → Celebration effects
└── Vanilla JavaScript (~800 LOC)
    ├── countriesData[]         → 15 countries with lat/lng/lights
    ├── Map initialization      → Dark tiles + circleMarkers
    ├── Particle layer          → Dynamic circleMarkers with twinkle
    ├── State management        → Counters, timers, messages array
    ├── Simulation loop         → setInterval for live global activity
    └── UI components           → Modals, marquee, leaderboard, toasts
```

**Key Technical Highlights**
- All data lives in a single `countriesData` array (easily replaced by API)
- Light count drives marker `radius`, `fillOpacity`, and `fillColor` (HSL hue shift)
- Particles are recycled when >220 exist (performance guard)
- Marquee uses pure CSS animation + duplicate content for seamless loop
- Cooldown uses `localStorage` + `Date.now()` (demo shortened to 8s)

### Production Architecture (Planned)

```
┌─────────────────────┐         ┌──────────────────────┐
│   Next.js 15 (FE)   │◄───────►│   Supabase / Socket.io│
│  - Mapbox GL JS     │         │   (Real-time)        │
│  - tsParticles      │         └──────────────────────┘
│  - Framer Motion    │
└─────────────────────┘
          │
          ▼
┌─────────────────────┐
│   FastAPI / Node    │
│   - IP Geolocation  │
│   - Rate limiting   │
└─────────────────────┘
          │
          ▼
┌─────────────────────┐
│   Redis (counters)  │
│   PostgreSQL        │
│   (messages, users, │
│    streaks, badges) │
└─────────────────────┘
```

**Data Flow for a Light-Up**
1. Client → POST `/api/light-up` (country_code + IP hash)
2. Server validates 60-min cooldown via Redis TTL
3. Atomic `INCR` on `country:lights:total` + `country:lights:hourly`
4. Broadcast via WebSocket → all connected clients update map
5. Optional: push new message to marquee queue

---

## 🚀 How to Run the Demo

1. Open `global-lights-prototype.html` in any modern browser (Chrome, Firefox, Safari, Edge)
2. (Optional) Press `L` on your keyboard to light up instantly
3. Click **“LIGHT UP MY COUNTRY”** — watch particles appear and your country climb the leaderboard
4. Try posting a message — it appears in the scrolling marquee
5. Click any leaderboard row or map marker to fly to that country

> **Note**: The prototype uses a simulated country (random top-5 on load) and shortened cooldown for demo purposes. All visual effects are real.

---

## 📅 Roadmap

| Phase | Features |
|-------|----------|
| **v1.0** (MVP) | Real IP detection, persistent counters, WebSocket live updates, user accounts |
| **v1.1** | 3D Globe toggle (Three.js), streak system, badges, shareable map screenshots |
| **v1.2** | Paid “Shoutout” messages, country sponsorships, mobile PWA + push notifications |
| **v2.0** | Public API, research data export, “Constellation Challenges”, team/region alliances |

---

## 💡 Design Philosophy

- **Simplicity first** — Understand the entire concept in 3 seconds
- **Delightful feedback** — Every click must feel magical
- **Inclusive competition** — Leaderboards celebrate participation, never shame low-activity countries
- **Privacy by default** — IP used only for country detection; anonymous mode always available
- **Scalable beauty** — The map must remain gorgeous whether 10 or 10 million lights have been added

---

## 📄 License & Credits

Prototype created as a design artifact.  
Leaflet + CartoDB dark tiles • Tailwind CSS • canvas-confetti

---

**Ready to light up the world?**  
Open the demo and start glowing. 🌟

*Made with ❤️ for a more connected planet.*