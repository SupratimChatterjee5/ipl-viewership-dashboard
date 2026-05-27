# 🏏 IPL Viewership Migration Dashboard (2024–2026)

An interactive, single-file HTML dashboard tracking the structural shift in IPL viewership from **Linear TV (Star Sports)** to **Digital (JioHotstar)** and **Connected TV (CTV)** across the 2024, 2025, and 2026 seasons.

---

## 📊 What's Inside

| Feature | Detail |
|---|---|
| **Platforms tracked** | Linear TV · Digital Streaming · Connected TV (CTV) |
| **Seasons** | IPL 2024, 2025, 2026 (partial) |
| **Metrics** | Reach · Peak Concurrency · Avg. Session Duration · Total Watch-Time |
| **Filters** | Season · Match Type (League / Playoff / Final) · Platform toggle |
| **Charts** | 6 interactive Chart.js visualisations |
| **Timeline** | Annotated migration inflection points |
| **Dependencies** | Zero — single self-contained HTML file |

---

## 🚀 Usage

Just open `index.html` in any modern browser — no server, no build step, no install.

```bash
git clone https://github.com/YOUR_USERNAME/ipl-viewership-dashboard.git
cd ipl-viewership-dashboard
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

---

## 📈 Key Findings

- **2024 — The Crossover:** JioCinema's free-streaming model pushed digital reach (620M) past linear TV (510M) for the first time in IPL history.
- **2025 — The Billion Mark:** IPL crossed 1 billion combined viewers. CTV consumption surged **49% YoY**, signalling the living-room premium shift.
- **2026 — Structural Completion:** Digital + CTV now account for **~64% of total audience share**. CTV alone matched an entire prior season's CTV reach by Game 45. Linear TV plateaus near 500M while digital watch-time closes the gap.

> **The migration is no longer about mobile vs TV. CTV is digital in the living room — and it's outpacing linear on every engagement metric.**

---

## 📐 Data Sources

All figures are drawn from official broadcaster reports and verified industry publications:

| Source | Data Points |
|---|---|
| [JioStar Official Reports](https://www.jiostar.com/news/from-stadiums-to-screens-jiostars-tata-ipl-2025-a-year-of-firsts-report-highlights-how-a-billion-viewers-came-together-to-celebrate-cricket/) | Digital reach, watch-time, CTV growth (2025–2026) |
| [Business Standard — IPL 2024 TV](https://www.business-standard.com/cricket/ipl/sports-ipl-2024-star-sports-registers-record-510-million-viewers-124051000304_1.html) | Star Sports 510M reach, BARC TVR data |
| [Business Standard — IPL 2025](https://www.business-standard.com/industry/news/ipl-2025-breaks-viewership-records-rcb-final-draws-840-billion-minutes-125061900901_1.html) | 840 billion minutes, 1 billion viewers |
| [SportsPro — IPL 2024 Digital](https://www.sportspro.com/news/ipl-2024-season-jiocinema-viacom-18-viewership-streaming/) | JioCinema 620M reach, 75-min avg session |
| [SportsPro — IPL 2025 Final](https://www.sportspro.com/news/ipl-final-tv-viewership-rcb-punjab-kings-star-sports-june-2025/) | 169M final TV viewers (record T20) |
| [cricexec — IPL 2025](https://www.cricexec.com/jiostar-delivers-record-breaking-ipl-2025-1-billion-viewers-840-billion-minutes-watched/689557340/) | Full-season aggregates, CTV +49% |
| [cricexec — IPL 2026](https://www.cricexec.com/jiostar-says-ipl-2026-reaches-record-1-1-billion-viewers-as-digital-and-ctv-engagement-climbs/689573266/) | 1.1B viewers, CTV +26%, digital +15% |
| [Social Samosa — IPL 2026](https://www.socialsamosa.com/report/ipl-billion-cumulative-reach-tv-digital-11813055) | Combined 1.06B+ reach, advertiser data |
| [BestMediaInfo — CTV 2025](https://bestmediainfo.com/mediainfo/television/ipl-2025-records-highest-ever-tvr-on-tv-ctv-viewership-grew-by-49-jiostar-9377250) | CTV viewership grew 49% (2025) |

> **Note:** 2026 figures are mid-season projections based on official data reported up to May 2026. League vs. Playoff per-match concurrency figures are modelled estimates derived from cumulative totals and match-level reporting where available.

---

## 🗂 Project Structure

```
ipl-viewership-dashboard/
├── index.html      # Self-contained dashboard (all JS/CSS inline)
└── README.md       # This file
```

---

## 🛠 Tech Stack

- **Chart.js 4.4.1** — bar, line, and multi-axis charts (CDN)
- **Vanilla JS** — filter logic, platform toggles, chart updates
- **CSS custom properties** — dark theme, responsive layout
- No frameworks, no bundler, no backend

---

## 📄 Licence

MIT — free to use, adapt, and share. Attribution appreciated.
