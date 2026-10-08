# Community labelling

Some places burn again and again, yet no registry of plants, mines or flares explains them. Swipe asks people to help name them.

## Why qualify first

A label is only useful if the person giving it can read satellite pictures. So Swipe opens in two steps:

1. **Sign in with Google.** Only the confirmed email address is kept, so each label is one person's and nobody can vote twice.
2. **Qualify.** In the Heatle tab, under the daily puzzle, the **Unlock Swipe** card deals the qualifying rounds: solve 10 within 4 clues each. The Swipe tab shows the progress and links back. The rounds are sites whose type a public registry confirms, dealt one clue at a time by the server, each at most once per person. Their answers are stored only as HMACs, so the public code does not give them away, and clue values are rounded so they cannot be looked up.

## Labelling

A qualified player sees one unidentified spot at a time: a Sentinel-2 picture, zoomable out to 10 km, with its coordinates, subdistrict and state, the dates it was seen, its detections and night share, its season by month, which satellites saw it and the nearest mapped industry, power plant or flare. Drag right for industry, left for not industry, up for cannot tell. Industry can be narrowed to a kind.

Verified sites are mixed in unannounced to measure each player's eye.

## From answers to labels

`apps/live/pipeline/community_labels.py` combines the answers offline. A spot gets a suggested label only when at least three qualified players gave a firm answer and their agreement, weighted by how well each did on the verified sites, reaches 75 percent. Suggestions are checked against imagery before they join the data, and published labels never carry an email address.
