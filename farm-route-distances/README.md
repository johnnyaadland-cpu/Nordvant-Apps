# Farm Route Distances

A small web app for storing sailing distances between fish farms and turning them into sailing times. It is built for boat crews who plan their working day and need a quick, reliable travel time between locations.

**Live app:** [Farm Route Distances](https://johnnyaadland-cpu.github.io/Nordvant-Apps/farm-route-distances/Farm%20Route%20Distances.html)

Distances are entered by hand, not calculated, so they follow the routes you actually sail.

## Features

- **Farm database:** add, edit and delete farms.
- **Two route types:** store a *Fastest* and a *Bad weather* distance for every pair of farms. Distances work both ways, so each pair is entered once.
- **Safe harbours:** mark a farm as having a safe harbour, with its name or place and its distance from the farm.
- **Route lookup:** pick two farms and a route type to get the distance, one-way and round-trip sailing time, and the safe harbours at either end.
- **Indirect routes:** if no direct distance is stored, the app finds the shortest route through other farms and shows which farms it goes via.
- **Sailing time settings:** set boat speed (knots) and an optional safety margin (%).
- **Copy minutes:** copy the one-way sailing time in minutes to use in the Net Day Planner.
- **Overview table:** see all stored distances at a glance and spot missing ones.
- **Units and language:** switch between nautical miles and kilometres, and between English and Norwegian.
- **Save and move data:** data is stored in the browser, and can be exported and imported as JSON to move between phone and desktop.

## Usage

1. Open `index.html` in a browser. There is no build step and no dependencies.
2. In **Add or edit farm**, choose *+ New farm*, enter a name, and fill in the *Fastest* and *Bad weather* distances to the farms already saved.
3. Tick *This farm has a safe harbour* where it applies, and enter the harbour name and distance.
4. In **Find route**, choose two farms and *Fastest* or *Bad weather* to see the distance and sailing time.

## Notes

- Everything runs in the browser. No data is sent anywhere.
- Data is stored in the browser's local storage. Use **Export** regularly to keep a backup.
- Internally, distances are stored in nautical miles.
Web-app:https://johnnyaadland-cpu.github.io/Navitek-apps/farm-route-distances/Farm%20Route%20Distances.html
