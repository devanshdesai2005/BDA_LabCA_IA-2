# Dataset Documentation

## Title
Synthetic Humanitarian Crisis Resource Allocation Dataset

## Description
This dataset was generated to simulate real-world humanitarian crisis scenarios 
for implementing and evaluating a scalable predictive-optimization framework.

The dataset contains 10,000 synthetic crisis events representing diverse global disaster conditions.

## Features

Each record includes:

- Year of occurrence
- Geographic region
- Disaster type (Earthquake, Flood, Cyclone, Wildfire)
- Affected population
- Estimated economic damage (Million USD)
- Food demand (tons)
- Medical kits required
- Water requirement (liters)
- Logistics cost (USD)

## Data Generation Logic

The dataset was synthetically generated using probabilistic distributions:

- Affected population ~ Uniform(1,000 – 1,000,000)
- Economic damage correlated with population
- Resource demand proportional to severity metrics
- Added controlled noise for realism

## Preprocessing Steps

- Missing value validation
- Feature normalization using StandardScaler
- Train-test split (80/20)
- Feature selection for clustering and regression

## Justification for Synthetic Dataset

Due to the sensitive nature of real humanitarian datasets,
a synthetic dataset was generated while preserving realistic statistical properties.

This ensures:

- Ethical compliance
- Reproducibility
- Controlled experimentation
- Fair academic evaluation