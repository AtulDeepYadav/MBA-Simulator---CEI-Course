# Full Throttle: An Open-Innovation Simulation

A single-player, browser-based classroom simulation for the CEI 2026 course (Option A). The player is TVS Motor's new Head of Future Mobility in 2017. Over 12 months and 6 decision rounds, they decide how TVS should build electric-vehicle capability by working with the startup Ultraviolette Automotive.

**Play time:** 20–30 minutes · **Players:** 1 · **Login:** none · **Install:** none

## How to play

1. Open `index.html` in any modern browser, or use the hosted link (see below).
2. Note the scenario code and click **Start the simulation**. Entering the same code and making the same choices replays the same game.
3. In each round, read the **Briefing memo** and **Exhibits**, then submit your **Decisions**.
4. A **Results report** shows how your scores changed and which random market event happened.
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

## Readings the game is built on

- Katila, Rosenberger & Eisenhardt (2008), *Swimming with sharks*, ASQ
- Dushnitsky & Lenox (2006), *When does corporate venture capital investment create firm value?*, JBV
- Teece (1986), *Profiting from technological innovation*, Research Policy
- Dyer & Singh (1998), *The relational view*, AMR
- Course sessions on VUCA/BANI, design thinking, modes of innovation, Plug and Play, Intel Capital and Goldiee

## What is real and what is fictional

**Real (sourced in the debrief):** TVS's stake in Ultraviolette (14.78% in Dec 2017; Series A Aug 2018; Series B Sep 2020; led Series C Dec 2021) and the F77 launch in Nov 2022.

**Fictional, for teaching:** the ₹60 Cr budget, all scores, the startups VoltDock, Torqline Drives and RideGrid, the founder quotes, the exhibits marked illustrative, and all market events.

## Hosting on GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save. The game will be live at
`https://atuldeepyadav.github.io/MBA-Simulator---CEI-Course/` after a minute or two.

## Tech

One self-contained HTML file (HTML, CSS, vanilla JavaScript). No build step, no backend. Fonts load from Google Fonts. The game falls back to system fonts offline.
