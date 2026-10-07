# The dataset: BharatThermal-1

601,941 NASA FIRMS detections over India across the October to November burning seasons of 2023 and 2024 and the 2026 monsoon. 469,430 fall inside an Indian state and carry a weak label: 296,091 agricultural, 91,276 industrial, 4,553 flare and 77,510 unlabelled.

Each row has the thermal properties FIRMS publishes, recurrence features, distances to the reference maps and a `split_group` column for spatially blocked evaluation. Distances to catalogued gas flares are published only as bands, so the flare catalogue cannot be reconstructed.

```
uv run python scripts/export_kaggle.py
```

writes Parquet, gzipped CSV, a column dictionary, a README and Kaggle metadata. Licence: ODbL 1.0. Please credit Chinmaya Thakral and link this repository.
