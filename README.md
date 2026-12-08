# nordic-hydro-signal

Forecasting Norway's spring flood from satellite radar, and testing whether the forecast carries information about Nordic power prices.

> 🚧 **Work in progress.** Nothing has been built yet. This page describes what the project will do and in what order.
> Once the work is done, the first line of this page will state the main result.

## Contents

- [Overview](#overview)
- [From snow to power prices](#from-snow-to-power-prices)
- [Why radar might add information](#why-radar-might-add-information)
- [How radar detects melting snow](#how-radar-detects-melting-snow)
- [The plan](#the-plan)
- [Ground rules](#ground-rules)
- [Data used](#data-used)
- [Planned project layout](#planned-project-layout)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## Overview

Norway produces about 90% of its electricity from hydropower. A large part of the water behind it spends the winter as snow in the mountains, and is released during the spring flood. How much snow there is, and when it melts, is therefore a key input for both hydrologists and power traders.

Yet the snowpack is poorly observed. It is measured at a handful of stations; everywhere else it comes from models driven by weather data. The Sentinel-1 radar satellites, freely available, observe the whole country every few days, through clouds and during the polar night, and can distinguish wet (melting) snow from dry snow.

The project addresses two questions, in this order:

1. **Hydrology.** Does radar improve spring-flood forecasts beyond what public models and optical satellite images already provide?
2. **Trading.** If so, does the improvement say something about Nordic power prices that the market has not already priced in?

The first question has value on its own. The second is a long shot and is only examined if the first one gives a positive answer.

---

## From snow to power prices

```mermaid
flowchart LR
    A["Radar satellite<br/>observes snow and melt"] --> B["Snowpack<br/>stored over winter"]
    B --> C["Spring flood<br/>melt water fills the rivers"]
    C --> D["Reservoirs and<br/>hydro plants"]
    D --> E["Power price"]
```

| Snowpack compared with market expectations | Mechanism                                                                       | Effect on prices | Position                |
| ------------------------------------------ | ------------------------------------------------------------------------------- | ---------------- | ----------------------- |
| Larger                                     | Larger flood, reservoirs fill up, producers must generate to avoid spilling water | Downward         | Sell summer futures     |
| Smaller                                    | Smaller flood, water becomes scarce, producers hold it back for later            | Upward           | Buy summer futures      |

The mechanism has been visible in recent years. In 2020, an exceptional snowpack brought the Nordic system price down to an average of 5.6 €/MWh in the second quarter, 84% below the previous year. In 2026, one of the driest winters in decades pushed Nordic prices up towards German levels.

---

## Why radar might add information

Of the three quantities that matter for Norwegian hydropower, only one is poorly observed:

| Quantity               | Observation                                                     |
| ---------------------- | --------------------------------------------------------------- |
| Reservoir levels       | Measured and published weekly by NVE                            |
| River flows            | Measured daily at gauging stations                              |
| Mountain snowpack      | Measured at few points; modelled elsewhere (seNorge)            |

Commercial forecasters already model the snowpack and already use optical satellite images of snow cover. The relevant comparison is therefore radar against optical imagery, not radar against nothing. Radar has two potential advantages: it is not blocked by clouds, which are frequent in spring, and it detects liquid water in the snow, which shows when and where melt is under way.

---

## How radar detects melting snow

Sentinel-1 emits a microwave pulse and records the echo returned by the ground. Comparing each image with a snow-free reference from the previous summer gives a simple reading of the snow state:

| Snow state | Radar response                                                                                   |
| ---------- | ------------------------------------------------------------------------------------------------ |
| Dry        | The pulse passes through the snow; the echo stays close to its summer level.                      |
| Wet        | Liquid water absorbs the pulse; the echo drops by 3 dB or more. The pixel is melting.             |
| Gone       | The echo returns to its summer level; the melt water has reached the rivers.                      |

Tracked week after week and by altitude band, this shows the melt line moving up the mountains, which is the information the project intends to exploit (method: Nagler & Rott, 2000).

---

## The plan

The work is organised as six steps, each with a single input and output. Two checkpoints decide whether the project continues; if a checkpoint fails, the project stops and the result obtained so far is published.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 450}}}%%
flowchart TD
    P0["<b>Pilot</b><br/>Steps 1 to 4 on 3 to 5 river basins,<br/>using ready-made Copernicus wet-snow maps<br/>Question: did radar see what the snow model<br/>and optical images missed?<br/>Also: confirm that futures prices and NVE archives are available"]

    S1["<b>1. Collect</b><br/>Download each dataset once and never modify it<br/>In: NVE, MET Norway, ENTSO-E, Copernicus<br/>Out: raw files, read-only"]

    S2["<b>2. Radar processing</b><br/>In: Copernicus wet-snow maps first,<br/>own Sentinel-1 processing only if needed<br/>Out: weekly wet-snow statistics per altitude band"]

    S3["<b>3. Features</b><br/>Snow line, wet-snow line, modelled snow,<br/>recent river flow, optical snow cover<br/>In: snow maps, seNorge, terrain model, basin outlines<br/>Out: one table, one row per river basin and week"]

    S4["<b>4. Flood forecast</b><br/>Target: river flow until the end of July, relative to normal<br/>Model A: snow model and recent river flow<br/>Model B: A + optical snow cover<br/>Model C: B + radar melt information<br/>Each model is evaluated only on seasons it has not seen"]

    G1["<b>Checkpoint 1</b><br/>Does model C beat model B?"]

    S5["<b>5. Trading signal</b><br/>Scale up to reservoir inflow for southern Norway<br/>surprise = radar forecast − forecast from public NVE figures<br/>z = surprise ÷ its usual size, from past seasons only<br/>z ≤ −1: buy · z between −1 and +1: no trade · z ≥ +1: sell"]

    G2["<b>Checkpoint 2</b><br/>Does the signal predict prices?<br/>Plan A: does z predict next week's futures return?<br/>Plan B: does the surprise explain summer day-ahead prices<br/>beyond public data?"]

    S6["<b>6. Paper trading and report</b><br/>Simulated trades including fees and bid-ask spread<br/>Hit rate, profit and loss, drawdown<br/>Figures and written report"]

    L["<b>Live test</b><br/>Model frozen before a new snow season<br/>Weekly forecasts timestamped and published<br/>before the market moves"]

    R0(["Inconclusive: no claim,<br/>wait for additional seasons"])
    R1(["Stop and publish the hydrology result"])
    R2(["Stop: the flood forecast result stands alone"])

    P0 --> S1 --> S2 --> S3 --> S4 --> G1
    G1 -- "C better in at least 7 of 8 test seasons" --> S5
    G1 -- "5 or 6 of 8" --> R0
    G1 -- "4 of 8 or fewer" --> R1
    S5 --> G2
    G2 -- "Right sign, confidence interval excludes zero" --> S6
    G2 -- "No effect or inconclusive" --> R2
    S6 --> L

    classDef gate fill:#fff4d6,stroke:#d9a400,stroke-dasharray:5 3,color:#000
    classDef stop fill:#f2f2f2,stroke:#888,color:#000
    class P0,G1,G2 gate
    class R0,R1,R2 stop
```

---

## Ground rules

1. Raw data is read-only. Downloaded files are never edited.
2. Every value carries the date at which it was known, so that no model uses information from the future.
3. Live forecasts are timestamped and published before the market moves.
4. Success criteria are written down before results are examined.
5. An inconclusive result is reported as inconclusive.

---

## Data used

Everything is **free**, except power futures prices.

| Type         | Source                                         | What it gives                                   |
| ------------ | ---------------------------------------------- | ----------------------------------------------- |
| 🛰️ Satellite | Sentinel-1 radar                               | Wet snow, through clouds and at night           |
| 🛰️ Satellite | Copernicus snow products                       | Ready-made wet-snow and snow-cover maps         |
| 🛰️ Satellite | MODIS / VIIRS / Sentinel-2                     | Optical snow cover (the rival)                  |
| 📊 Benchmark | seNorge (MET Norway)                           | Modelled snow, temperature and rain             |
| 📊 Benchmark | NVE weekly power situation                     | Public snow and inflow figures: the market's view |
| 📍 Ground    | MET Norway Frost                               | Measured snow depth at stations                 |
| 🌊 Water     | NVE HydAPI                                     | Daily river flow at gauging stations            |
| 🌊 Water     | NVE reservoir statistics                       | Weekly reservoir filling                        |
| 💶 Market    | ENTSO-E Transparency                           | Day-ahead power prices, hydro production        |
| 💶 Market    | Nordic power futures                           | The contracts one would trade (not free)        |
| 🗺️ Maps      | NVE river basins, terrain model, land cover    | Basin outlines, altitude bands, forest mask     |

---

## Planned project layout

The folders follow the steps of the plan.

```
nordic-hydro-signal/
├── config/          settings: river basins, dates
├── data/            not in git
│   ├── raw/         step 1 · untouched downloads
│   ├── interim/     step 2 · radar statistics
│   └── processed/   steps 3 to 6
├── src/nhs/
│   ├── ingest/      step 1 · collect
│   ├── sar/         step 2 · radar
│   ├── features/    step 3 · features
│   ├── forecast/    step 4 · forecast
│   ├── signal/      step 5 · signal
│   └── backtest/    step 6 · paper trading
├── live/            timestamped live forecasts
├── notebooks/       exploration only
├── reports/         figures and checkpoint results
└── tests/           checks that nothing peeks at the future
```

Each step will run with **one command**:

```bash
make ingest     # 1 · collect
make sar        # 2 · radar
make features   # 3 · features
make forecast   # 4 · forecast
make signal     # 5 · signal
make backtest   # 6 · paper trading
make all        # rebuild everything from raw data
```

---

## Disclaimer

This is a research project. All trading is **simulated**. Nothing here is financial advice.

## License

[MIT](LICENSE)
