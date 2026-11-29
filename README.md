# Full Throttle: An Open-Innovation Simulation

A single-player, browser-based classroom simulation for the CEI 2026 course (Option A). The player is TVS Motor's new Head of Future Mobility in 2017. Over 12 months and 6 decision rounds, they decide how TVS should build electric-vehicle capability by working with the startup Ultraviolette Automotive.

**Play time:** 20–30 minutes · **Players:** 1 · **Login:** none · **Install:** none

## Before you play

Four short steps (about 6 minutes): **The case** (brief plus Exhibits A–C on TVS, the Indian two-wheeler market and Ultraviolette), **Key concepts** (10 illustrated concept cards from the readings and sessions), **How to play** (stages, scores, stars, badges), and a 3-question **Readiness check** (each right answer adds +2 starting board confidence).

## How to play

1. Open `index.html` in any modern browser, or use the hosted link (see below).
2. Complete the four briefing steps, note the scenario code and click **Start the simulation**. Entering the same code and making the same choices replays the same game.
3. In each stage, use the console tabs: **Dashboard** (score tiles, trend chart, cash and spending charts, score table), **Case memo**, **Exhibits**, **Decisions**, **Reports** (all past stage reports) and **Concepts**.
4. A **Results report** shows the net impact on each score, an impact breakdown table (your decisions vs the market event vs normal ups and downs), the coach's notes on each decision, and the stars earned.
5. After Round 6, the **Debrief** shows your grade, what worked and what hurt, the real TVS–Ultraviolette story, discussion questions, and a decision log you can copy.

## Rounds

| Round | Months | Theme | Main concepts |
|---|---|---|---|
| 1 | Jul–Aug 2017 | Sensing the shift | VUCA, weak signals, proactive vs reactive innovation |
| 2 | Sep–Oct 2017 | Design thinking: empathise & define | Customer research, evidence-based problem statements |
| 3 | Nov–Dec 2017 | Ideate & choose your route | Hackathons, AI ideation (volume, variety, average), build / partner / invest / acquire |
| 4 | Jan–Feb 2018 | Structure the deal | Term sheets, sharks dilemma, separate structures, accelerators |
| 5 | Mar–Apr 2018 | Prototype, test & learn | Learning mechanisms, early market tests, trust |
| 6 | May–Jun 2018 | Board review & the next round | Follow-on investment, survival before growth |

The route chosen in Round 3 changes the decisions in Rounds 4 and 6. Founders may reject a term sheet and make a counter-offer. If board confidence falls below 20, the player is replaced.

## Scoring

Five scores (0–100) plus cash from a ₹60 Cr budget:
Customer insight, Technology access & learning, Innovation pipeline, Startup trust, Board confidence.

Final score = 20% customer insight + 20% technology access + 15% pipeline + 20% startup trust + 25% board confidence, plus a bonus of up to 8 points for unspent cash. Overspending costs 12 points. A fired player is capped at 40.
Grades: A ≥ 70, B ≥ 60, C ≥ 50, D below 50.

**Gamification:** each stage earns 0–3 stars from the net score change caused by the player's own decisions (3 stars at +15, 2 at +6, 1 at 0 or more). Asking the coach for a hint caps that stage at 2 stars. Ten badges reward good practice (e.g. Field explorer, Evidence-based, Not a shark, Window builder, Lean tester, Survivor).

## Readings the game is built on

- Katila, Rosenberger & Eisenhardt (2008), *Swimming with sharks*, ASQ
- Dushnitsky & Lenox (2006), *When does corporate venture capital investment create firm value?*, JBV
- Teece (1986), *Profiting from technological innovation*, Research Policy
- Dyer & Singh (1998), *The relational view*, AMR
- Course sessions on VUCA/BANI, design thinking, modes of innovation, Plug and Play, Intel Capital and Goldiee

## What is real and what is fictional

**Real (sourced in the game):** TVS FY2016-17 figures (Exhibit A), the domestic two-wheeler market FY2016-17 (Exhibit B), BloombergNEF battery pack prices 2010–2016 (Round 1). **Real (sourced in the debrief):** TVS's stake in Ultraviolette (14.78% in Dec 2017; Series A Aug 2018; Series B Sep 2020; led Series C Dec 2021) and the F77 launch in Nov 2022.

**Fictional, for teaching:** the ₹60 Cr budget, all scores, the startups VoltDock, Torqline Drives and RideGrid, the founder quotes, the exhibits marked illustrative, and all market events.

## Hosting on GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save. The game will be live at
`https://atuldeepyadav.github.io/MBA-Simulator---CEI-Course/` after a minute or two.

## Tech

One self-contained HTML file (HTML, CSS, vanilla JavaScript). No build step, no backend. IBM Plex Sans loads from Google Fonts and three.js (r128) from cdnjs; offline, the game falls back to system fonts and simply runs without the 3D effects.

**Theme:** a toggle in the header switches between a white and a dark background (remembered in the browser).

**three.js effects:** a background 3D innovation network that tilts with the mouse and lights up near the cursor; a particle outline that traces whatever card or button you hover; ripples when you click or select an option; and a celebration burst when a stage earns 2+ stars or unlocks a badge. All motion is turned off for users who prefer reduced motion.
