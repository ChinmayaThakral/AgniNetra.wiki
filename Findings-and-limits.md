# Findings and limits

The numbers below are produced by scripts in this repository; `scripts/verify_published_numbers.py` checks them against the exported artifacts.

## Findings

- **Farm fire against industry is separable.** Gradient boosted trees reach a macro F1 of 0.635 across three held out state groups, with a spread of 0.050.
- **Flare against industry is not separable from polar data.** 80.2 to 88.4 percent of flares are predicted industrial, because both burn mostly at night.
- **The polar satellites look at six fixed times of day.** 98.91 percent of all detections fall within an hour of one of them, leaving a 7.40 hour gap every afternoon and evening.
- **INSAT-3DS sees that gap.** On 1 to 3 November 2024 the polar record shows no farm fires between 15:00 and 17:59 IST; the geostationary record puts 48.8 percent of the day's burning there, peaking at 16:00.
- **Honest evaluation matters.** A random train and test split overstates macro F1 by 0.115 on the same rows, and makes calibrated uncertainty look correct when, under spatial blocking, it is not.

## Limits

- Weak labels come from maps and are not ground truth.
- The INSAT-3DS detector has no independent validation yet; its corroboration rate against the polar record is shown beside every geostationary figure.
- Conformal coverage is below its nominal level on held out groups, because a spatially blocked split breaks the exchangeability conformal prediction assumes. The console shows both numbers.
- The INSAT-3DS detector as configured is a daytime instrument: 1.34 percent of its detections fall between 19:00 and 06:00, so it cannot follow flares.
- Each geostationary window is three days in one season: a snapshot, not a trend.
- No detection has been verified on the ground.
- Wildfire is not a class: no weak label rule produces it.

## Not measured yet

These are open research tasks, each tracked as an issue and listed on the [[Roadmap|Roadmap]]:

- INSAT-3DS contextual thresholds scored as baseline B3 against the held out groups, #1.
- Baseline B4, a foundation model probe on Sentinel-2 pictures, which needs about 45 GB of imagery, #32.
- The diurnal shift from 2020 to 2024, which needs the 2020 record ingested, #2.
- A model of where the reference maps are complete, #3.
- KAALCHAKRA, the planned model of how fires recur at one place, and the flare kernel family. Neither can be estimated from the polar record, which samples each place at a few fixed moments of the day; both wait on a geostationary detector that works at night, #31.
