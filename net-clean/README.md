# ⚓ Net Day Planner

A small web app that estimates how many fish farm nets (rings) a net-cleaning boat can clean in one day, and how many square meters that is.

![NetDayPlanner](assets/NetDayPlanner.jpeg)

**Live app:** [Net Day Planner](https://johnnyaadland-cpu.github.io/Nordvant-Apps/net-clean/index.html)

It runs fully in the browser. There is no server, no install and no build step. Just open the HTML file.

## Versions

| File | Layout |
|---|---|
| `net-planner-mobile.html` | Single column for phones, with a bar at the bottom that always shows the result |
| `net-planner-desktop.html` | Wide layout, with a "The day" timeline of sailing, setup, cleaning and disinfection |

Both versions use the same calculations. The language can be switched between English (default) and Norwegian (Norsk), and the choice is remembered on the device.

## What it calculates

- Most likely number of nets per day, with a realistic range
- Net area cleaned per day (m²)
- Time per net, finish time (home) and overtime used
- How many nets fit without any overtime
- Boat and equipment disinfection time after finishing a farm

## What it takes into account

**Trip and time**
- Sailing time, departure time, sunrise and dark
- Normal working hours (default 07:00–19:00) and allowed overtime
- Setup and packing, changeover between nets, breaks (30 min for a crew of 2, none for 3+)
- Weather: calm, moderate, rough, too rough to work, or "weather turns bad at" a set time

**Rings and nets**
- Round 90, 120, 160 and 200 m, square 25 × 25 m, rectangle 25 × 50 m and octagon
- Side depth and total depth, with the option to include or leave out the cone-shaped bottom
- Net type (nylon, HDPE, polyester, Dyneema, copper-coated, lice skirt)
- Growth category 0–5 and X (complete overgrowth), net condition, cleaner fish and an extra difficulty factor
- Empty nets (can be cleaned in the dark) and dried nets (about half the area)
- Number of nets at the site

**Crew and equipment**
- Crew size, and one or two cleaning systems (one system is about 1.75× slower)

## Rules built in

- Cleaning only starts after sunrise, but sailing can start earlier.
- Normal and dried nets are cleaned in daylight only. Empty nets can also be cleaned in the dark.
- If it gets dark before normal hours end, overtime gives only 1 extra (empty) net.
- Boat and equipment are disinfected only when the whole farm is finished. The time is at least 1 hour, grows with the growth category, can include 2 hours for hygiene control, and partly happens while sailing home.

## Calibration

The default times come from real crew experience, for example about 90 minutes per net on a 200 m ring (about 6,500 m²) up to growth category 2. The other multipliers are estimates. Everything can be edited under **Calibration (advanced)**: minutes per ring type, growth multipliers, category X minimums, the single system slowdown and the real area of a 200 m ring.

## Disclaimer

This is a planning aid, not a guarantee. Real times depend on weather, net condition and the crew, so adjust the calibration values to your own numbers.
