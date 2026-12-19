# When will Kyoto bloom in 2027?

![When will Kyoto bloom in 2027?](images/cover.png)

People book trips to see Kyoto's cherry blossoms months ahead, but the peak lasts only days. This project forecasts the peak bloom date and says how sure the forecast is.

**2027 forecast: around April 3, with an 80% chance of falling between March 28 and April 8.**

## The model

Bloom date = slow trend + random weather

It is a probability model learned from 77 springs, 1950 to 2026.

## Results

### Blooms are coming about 1 day earlier every decade

![Peak bloom day by year, with a falling trend line](images/trend.png)

### The 80% range caught 12 of 15 hidden years

I hid the last 15 years (2012 to 2026) and forecast each one.

![Forecasts and 80% ranges against actual blooms, 2012 to 2026](images/backtest.png)

### 2027 forecast

![All blooms since 1950 with the 2027 forecast](images/forecast-2027.png)

## Limitation

All 3 misses (2018, 2021 and 2023) bloomed earlier than predicted, so the trees may be changing faster than a straight line can capture.

## Files

- `kyoto_bloom.ipynb`: the notebook with the analysis
- `kyoto_slides.pptx`: the presentation
- `images/`: charts used in this README

## Run it

Open `kyoto_bloom.ipynb` on GitHub, download it, and upload it to [Google Colab](https://colab.research.google.com). Then choose **Runtime > Run all**.

## Data

Peak bloom dates from [Our World in Data](https://ourworldindata.org/grapher/date-of-the-peak-cherry-tree-blossom-in-kyoto).
