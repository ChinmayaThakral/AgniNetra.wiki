# How it works

## 1. Detections

NASA FIRMS publishes every hot pixel the VIIRS and MODIS instruments see: a place, a time, brightness temperatures and fire radiative power (FRP), the heat the fire gives off in megawatts. The project's store holds 601,941 such detections over India from the October and November burning seasons of 2023 and 2024 and the 2026 monsoon.

## 2. Weak labels

No ground truth says what each detection was. Instead every detection gets a **weak label** from maps: near a catalogued gas flare, it is a flare; near a mapped industrial site or a plant in the Global Energy Monitor trackers, it is industrial; on farmland, it is agricultural. Weak labels are not checked on the ground, and every result is reported with that caveat.

## 3. Features without the answer

The model never sees the distances used to make the labels, and never sees coordinates. It learns from 18 features of the detection itself and its history: brightness, FRP, day or night, how often the same place burned before, how regular the burning is, land cover. Including the label distances would let it read the answer back, and the measured gap between the two is reported in the console's Model tab.

## 4. Honest testing

States are split into groups and the model is always tested on a group it never saw. A random split, where neighbouring fields fall on both sides, overstates the score; the spatially blocked score is the one reported.

## 5. Uncertainty

Each prediction comes with a conformal **prediction set**: the classes the model cannot rule out at its chosen confidence. A set of more than one is an honest "not sure". Each detection is also checked against the model's **applicability domain**, whether it looks like what the model learned from.

## 6. The evening gap and INSAT-3DS

The polar satellites pass at fixed times; almost every detection falls within an hour of one of six passes, leaving a long gap in the afternoon and evening, exactly when most stubble is burned. The project built its own contextual fire detector for India's geostationary INSAT-3DS, which looks every 30 minutes, to see that gap. AgniNetra Live runs it every evening.

## 7. Persistent sources

Detections are clustered within 500 m across the whole record. A place with many detections is a **persistent source**: a furnace, a mine, a kiln, a flare. Those that match no registry are the unidentified spots the community labels in Swipe.
