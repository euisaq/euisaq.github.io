# Who emits the CO₂?

An interactive look at CO₂ emissions per person in every country from 1990 to 2024.

**[Open the live page →](https://euisaq.github.io/world-in-numbers/)**  ·  [Back to portfolio](https://euisaq.github.io)

## What it shows

- **A world map** coloured by tonnes of CO₂ per person, with a year slider and a play button to watch 35 years change.
- **A comparison chart** of how countries moved since 1990. China, the United States, India, Brazil, Germany and Portugal are shown by default, and you can add others.
- **The top 10 emitters per person** in whichever year the map shows.

## What the data says

- World emissions grew by about **69%** between 1990 and 2024.
- **China** went from 2.2 to 8.7 tonnes per person and now produces about a third of the world's CO₂. It passed the EU average per person in 2013.
- **The United States** fell from 20.3 to 14.2 tonnes per person, but is still in the top 10.
- The highest emitters per person are small Gulf oil and gas states, led by **Qatar** at 33 tonnes.
- **Brazil** is at 2.3 tonnes per person, about half the world average.

## Data

[Our World in Data, CO₂ and Greenhouse Gas Emissions](https://github.com/owid/co2-data), based on the Global Carbon Project (CC BY 4.0). I kept countries only (no regional aggregates), years 1990 to 2024, and three measures: CO₂ per person, total CO₂ and population. Emissions from land-use change are not included.

| File | What it is |
| --- | --- |
| [`index.html`](index.html) | The page: HTML, CSS and D3.js in one file |
| [`co2.csv`](co2.csv) | The cleaned dataset, one row per country and year |
| [`world.geojson`](world.geojson) | Country shapes for the map (Natural Earth, via the D3 Graph Gallery) |

## Built with

