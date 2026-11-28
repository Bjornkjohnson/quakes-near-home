# Quakes Near Home

A one-page site that shows live USGS earthquakes we would likely feel at home in Fairfax, Los Angeles.

- Data comes straight from the [USGS earthquake API](https://earthquake.usgs.gov/fdsnws/event/1/) in the browser. There is no server.
- The page asks USGS at most once a minute (cached in the browser), refreshes every minute while open, and has a Refresh button.
- "Likely felt" is a rough rule: magnitude 2 within 15 km, 3 within 40 km, 4 within 80 km, 5 within 150 km, 6+ within 400 km.

To change the home location or the rule, edit `HOME` and `reach` at the top of the script in `index.html`.
