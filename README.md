# Seismik: where are big earthquakes most likely?

Seismik is an interactive 3D globe showing which parts of the world are most likely to have a **major earthquake (magnitude 6 or bigger) in the next 10 years**, and how many people live nearby.

It uses more than 100 years of real earthquake records from the U.S. Geological Survey (USGS). It updates itself every week.

> **This is not an earthquake prediction.** No one can say *when* or *exactly where* the next quake will hit. Seismik only ranks areas by how active they have been. See [LIMITATIONS.md](LIMITATIONS.md) for the fine print.

---

## What you see on the globe

The world is split into squares about 220 km (140 miles) across. Each dot is one square that the model thinks is risky.

- **Redder dot:** higher chance of a magnitude 6+ quake in the next 10 years.
- **Bigger dot:** either a more "restless" area (lots of recent quakes, unpredictable sizes) or more people at risk, depending on the view you pick.
- **Click a dot** to see that area's history: recent quakes, the biggest ones on record, and how activity has changed over the decades.
- **Live mode** shows every earthquake reported worldwide in the last 24 hours.

---

## How it works, in plain English

1. **Collect the data.** Download every recorded earthquake since 1900 from USGS. Also load maps of where tectonic plates meet and where cities are.
2. **Describe each area.** For each square, count past quakes, note how big and how deep they were, and measure how far the square is from a plate boundary.
3. **Teach a computer model.** Show the model what each area looked like 10 years ago and whether a big quake happened afterwards. It learns which patterns tend to come before big quakes.
4. **Check that the model is honest.** Test it on whole regions of the world it has never seen, so it can't just memorize "Japan is risky". Compare it against simple rules like "places that had big quakes before will have them again". The model only counts as useful if it beats those rules (it does, slightly).
5. **Score today.** Apply the model to today's data, multiply each area's risk by how many people live within 100 km, and put the results on the globe.
6. **Repeat weekly.** Every Monday, an automatic job fetches new earthquakes, re-runs everything, and updates the website.

---

## What's in this folder

| File | What it's for |
|---|---|
| `vercel-site/public/index.html` | The website (the globe you see) |
| `vercel-site/public/*.json` | The data the website reads: risk zones, area details, model scores |
| `ingest.py` | Downloads earthquakes from USGS |
| `load_plates.py` | Loads the tectonic plate boundary map (`PB2002_boundaries.json`) |
| `load_cities.py` | Downloads the list of cities and their populations |
| `features.py` | Builds the description of each area |
| `train.py` | Trains and tests the model, then writes the website data |
| `details.py` | Builds the history shown when you click a dot |
| `refresh.py` | The weekly update job |
| `schema.sql` | Sets up the database tables |
| `common.py`, `run_sql.py`, `check_db.py` | Small helpers: connect to the database, run SQL, check everything loaded |
| `globe.html` | An older, simpler version of the globe (no longer used) |
| `LIMITATIONS.md` | What the numbers do and don't mean. Please read it before quoting results. |

---

## Running it yourself

You don't need to do this to *use* the site. It's only for running or changing the project.

### What you need

- **Python 3.10 or newer**
- **A free Postgres database with PostGIS.** [Neon](https://neon.tech) works well. Create a project and copy its connection string; it looks like `postgresql://user:password@host/dbname?sslmode=require`.

### Step 1: Install and connect

Make a file called `.env` in this folder with one line:

```
DATABASE_URL=postgresql://user:password@host/dbname?sslmode=require
```

Then install the Python packages:

```
pip install -r requirements.txt
```

`.env` holds your password and is already excluded from git. Never commit it.

### Step 2: Fill the database (one time, roughly 15–30 minutes)

```
python run_sql.py schema.sql   # create the tables
python load_plates.py          # plate boundaries
python load_cities.py          # cities and populations
python ingest.py               # every earthquake since 1900 (the slow part)
python check_db.py             # confirm everything loaded
```

`check_db.py` should report about 241 plate boundary lines and about 25,000 cities.

### Step 3: Train the model and build the website data

```
python train.py
```

This prints a table comparing the model with the simple rules and lists the factors that mattered most. It writes fresh data files into `vercel-site/public/`.

### Step 4: View the globe

```
cd vercel-site/public
python -m http.server 8000
```

Open <http://localhost:8000> in your browser.

---

## Putting it online (optional)

1. **Website:** in [Vercel](https://vercel.com), import this GitHub repo. Set **Root Directory** to `vercel-site`, leave the build command empty, and set the output directory to `public`.
2. **Weekly updates:** in your GitHub repo, go to **Settings → Secrets and variables → Actions** and add a secret named `DATABASE_URL` holding your database connection string.

After that, the GitHub Action in `.github/workflows/refresh.yml` runs every Monday. It fetches new quakes, retrains the model, and commits the new data, and Vercel republishes the site. You can also run it by hand from the **Actions** tab.

---

## Data sources

- **Earthquakes:** [USGS Earthquake Catalog](https://earthquake.usgs.gov/earthquakes/search/)
- **Plate boundaries:** Bird (2003), *An updated digital model of plate boundaries* (PB2002)
- **Cities and population:** [GeoNames](https://www.geonames.org/) (cities with 15,000+ people)
