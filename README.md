# Seismik: where are big earthquakes most likely?

Seismik is an interactive 3D globe showing which parts of the world are most likely to have a **major earthquake (magnitude 6 or bigger) in the next 10 years**, and how many people live nearby.

It uses more than 100 years of real earthquake records from the U.S. Geological Survey (USGS). It updates itself every week.

> **This is not an earthquake prediction.** No one can say *when* or *exactly where* the next quake will hit. Seismik only ranks areas by how active they have been. See [LIMITATIONS.md](LIMITATIONS.md) for the fine print.

---

## Features

- **Risk globe.** The world is split into squares about 220 km (140 miles) across. Each dot is one square the model thinks is risky. Redder means a higher chance of a magnitude 6+ quake in the next 10 years.
- **Two views.** Size the dots by how "restless" an area is (lots of recent quakes, unpredictable sizes) or by how many people are at risk.
- **Area details.** Click any dot to see its history: recent quakes, the biggest ones on record, and how activity has changed decade by decade.
- **Live mode.** See every earthquake reported worldwide in the last 24 hours.
- **Search and filters.** Jump to a place, or narrow the globe down to the zones you care about.
- **Guided tour.** A short walkthrough for first-time visitors.
- **Weekly updates.** New earthquakes are added and the whole model is re-run every Monday.

---

## How it works

1. **Collect the data.** Every recorded earthquake since 1900, plus maps of where tectonic plates meet and where cities are.
2. **Describe each area.** For each square, count past quakes, note how big and how deep they were, and measure how far the square is from a plate boundary.
3. **Teach a computer model.** Show the model what each area looked like 10 years ago and whether a big quake happened afterwards. It learns which patterns tend to come before big quakes.
4. **Check that the model is honest.** Test it on whole regions of the world it has never seen, so it can't just memorize "Japan is risky". Compare it against simple rules like "places that had big quakes before will have them again". The model only counts as useful if it beats those rules (it does, slightly).
5. **Score today.** Apply the model to today's data and multiply each area's risk by how many people live within 100 km.

The site's **About** panel shows the latest accuracy numbers.

---

## Built with

Python and scikit-learn for the model, PostgreSQL with PostGIS for the map data, three.js for the globe, Vercel for hosting, and GitHub Actions for the weekly refresh.

---

## Data sources

- **Earthquakes:** [USGS Earthquake Catalog](https://earthquake.usgs.gov/earthquakes/search/)
- **Plate boundaries:** Bird (2003), *An updated digital model of plate boundaries* (PB2002)
- **Cities and population:** [GeoNames](https://www.geonames.org/) (cities with 15,000+ people)
