![Navitek Logo](assets/Banner4.png)
# Work Apps

A collection of small web apps built for daily work on a net-cleaning boat at fish farms.

# Net Cleaning Planner Suite

Tools for planning net/ring cleaning at fish farms from a cleaning boat. The parts feed into each other:

```
Farm database ──► Farm route distances ──► Net Day Planner ──► Weekly/monthly predictor
 (rings, growth,     (sailing time)         (rings per day)      (rings per week/month)
  current, ...)
```

---

## 1. Farm Ring Calculator (Net Day Planner)

Estimates the most likely number of nets/rings cleaned in **one day**.

**Inputs**
- Sailing time (from farm route distances)
- Ring type: round 90 / 120 / 160 / 200 m circumference; square 25x25, 25x50 m; octagon (treated as a 120 m round)
- Growth category 0-5 (X = complete overgrowth, very rare)
- Net condition: Tight/good, Not very tight, Loose, Very loose (badly damaged nets are not cleaned until fixed)
- Empty nets, dried nets (about half the area), dark time, crew size, number of cleaning systems

**Output**
- Number of nets/rings per day
- Cleaned area in m²

**Rules**
- Normal hours 07:00-19:00; anything beyond is overtime
- Cleaning starts after sunrise, sailing may start from 07:00; empty nets can be cleaned in the dark
- Changeover between nets: 20-25 min; plus setup/packing time at start and end of day
- Break: 30 min with a crew of 2; none extra with 3 aboard
- Boat and equipment disinfection after each farm: minimum 1 h (up to 3x longer at highest growth), hygiene control +2 h; can be done while sailing
- No cleaning if waves/swell are too big; cleaning stops if weather turns bad
- Two cleaning systems is about 1.7-1.8x faster than one (not 2x)

**Calibration (200 m ring, about 6500 m²)**

| Growth | Time per net |
|---|---|
| 0-2 | about 1.5 h (cat. 2 can be 5-10 min faster) |
| 3 | about +30 min |
| 4 | almost double |
| 5 | about 2-2.5x (worst case seen: 10 h) |
| X | at least 5 h (200 m), at least 4 h (120 m) |

160 m ring is about 10 min faster than 200 m; 120 m is quite a lot faster.

**App notes:** mobile and desktop versions; Norwegian and English (English default).

---

## 2. Farm Route Distances

Sailing distance and time between farms (only the path a ship can actually sail).

- Distances between farms are entered manually, not calculated from a map
- Add a farm, then enter its distances to the other farms
- Route types: **fastest** and **bad weather**
- Optional **safe harbour** per farm: location and distance to it
- Output: distance + sailing time, fed into the Net Day Planner

---

## 3. Farm Ring Cleaning (Farm Database)

Maintained list of all farms, editable at any time.

**Fields (examples)**
- Identity: name, owner, species, position, production area (PO)
- Rings: types and sizes, number of rings
- Growth: expected growth, condition
- Current: whether the farm is current-prone, weather exposure
- Routes and hygiene info
- Status: active / inactive

**Starting scope:** farms in PO2 (Eidesvik Laks, Mowi Sør / Finnøy Fisk AS, Grieg Seafood Rogaland). Inactive farms stay in the list (for example Dale II, Bastli, Kjeahola, Langavika, Djupevik, Kobbavika, Fosså).

---

## 4. Net Cleaning Weekly Predictor

Predicts how many rings can be cleaned per **week/month**.

**Inputs**
- Farm name and number of rings to clean
- Data from the farm database and route distances
- Lunar period and weather (current is roughly 50% moon, 50% wind/weather; full moon plus wind can get extreme)

**Planning**
- Week-long route planning
- Overnight stays near the farm being worked, sometimes at the closest harbour (usually within 30 min)
- Uses the Net Day Planner for each day's result

---

## Status

Planned as a single connected app, built directly as a web app (not an Excel template).

## Getting started

1. Clone the repository:
   ```
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Open the folder of the app you want to use and open its `index.html` in a browser.

## Status

Work in progress. Farm data and distances are maintained manually.
