# Farm Ring Predictor

A small single-file web app that estimates how many net rings a cleaning boat can clean per week or month, based on a maintained farm list, sailing distances, daylight and tidal current.

**Live app:** [Farm Ring Predictor](https://johnnyaadland-cpu.github.io/Nordvant-Apps/farm-ring-cleaning-predictor/index.html)

## Features

### Farms
- Farm list with owner filter and an active/inactive switch
- Per farm: position, rings (type, net depth, empty or not), growth category (0-5), net condition, current-prone score (0-3), moon share of current, critical wind directions, safe harbour, contact and notes
- Add, edit and delete farms at any time

### Distances
- Enter fastest and bad-weather sailing distances (nautical miles) between active farms
- Each value is saved both ways
- Straight-line distance is shown as a check, and sailing distances shorter than it are flagged

### Predict
- Build a queue of farms and the number of rings to clean at each
- Choose a start date and a period (1 week, 2 weeks or 1 month)
- Results for a best, likely and worst case: rings completed, rings per week, rings left over
- Day-by-day plan for the likely case

## What the prediction takes into account

- Time per ring by ring type, growth category and net depth
- Changeover between rings, setup and packing, and a break for a crew of two
- Sailing time between farms (boat speed is a setting)
- Disinfection after each farm, longer at high growth, with optional hygiene control
- Sunrise and sunset for the date and position: no new ring starts after sunset, but a started ring is finished. Empty rings can be cleaned in the dark
- Normal working day ending at 19:00
- Tidal current from the moon phase (strongest around new and full moon) combined with wind and weather, weighted per farm. Cleaning stops when the current is too strong
- Days lost to weather as a percentage
- Optional weekend work

All times, multipliers and thresholds are editable under Settings.

## Backup

Under **Backup**, export all data as text and import it again on another device.

## Limitations

- Weather is an average assumption, not a live forecast
- The boat is assumed to stay at the last farm overnight
- Moon-based current is an estimate and should be calibrated against real experience at each farm
