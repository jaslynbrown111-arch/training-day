# Training Day

A phone web app for training and nutrition, synced with Fitbit through the Google Health API. Live at https://jaslynbrown111-arch.github.io/training-day/

- **Today:** the day's plan and cardio target, checklist (Workout, Cardio, Steps, Protein, Fiber), calories burned vs eaten with a real deficit, weekly heart-zone load with ease-off / push nudges, the week and the last 4 weeks.
- **Food:** search brands (Open Food Facts) or basic foods (USDA: best matches first, near-duplicates hidden, Raw/Cooked switch, household portions), add from a label, recipes, plus your Fitbit food log.
- **Plan:** ideas from your staples, a Recipes to make list (each idea becomes a recipe through your own Claude app, then its ingredients go on the grocery list), diet per day or stretch.
- **Strength log** (Today → Log strength): sets, weights and reps per exercise, with last time's numbers.
- **Barcode scan** (Food): camera, photo or typed number, with your corrections remembered per barcode.
- **Weight:** weigh-ins from Fitbit or typed in, smoothed trend, pace, and predicted vs actual loss.
- **More:** Fitbit sync and stay signed in, appearance (Auto / Light / Dark), weekly plan (Train / Active rest / Rest plus body focus, Maintain or Improve cardio), goals, fixing Fitbit entries, backup, USDA key, sample data.

Everything is saved in the browser on your phone. Use More → Backup & restore now and then.

## Google setup

In Google Cloud (project with the Google Health API enabled), the OAuth web Client ID needs:

- **Authorized JavaScript origin:** `https://jaslynbrown111-arch.github.io`
- **Authorized redirect URI** (only for "Stay signed in"): `https://jaslynbrown111-arch.github.io/training-day/`
- **Scopes:** `googlehealth.activity_and_fitness.readonly`, `googlehealth.nutrition.readonly`, `googlehealth.health_metrics_and_measurements.readonly`, and for editing Fitbit entries `googlehealth.activity_and_fitness.writeonly`, `googlehealth.nutrition.writeonly`.

Fonts: Gotti comes from an Adobe Fonts web project (link in the page head); DM Sans from Google Fonts.

## Files

- `index.html`: the whole app
- `icon-180.png`, `icon-512.png`, `manifest.webmanifest`: Home Screen icon and full-screen launch
- `scan/`: the barcode reader ([zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 3.1.9, MIT), loaded the first time you scan
