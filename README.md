# RomeSensors

![alt text](image.png)

## Purpose and scope

RomeSensors is a teaching prototype for showing how environmental observations can
move through a streaming data platform. It can support exploratory analysis of weather
conditions by district and demonstrate the technical basis for a municipal monitoring
system. The current dataset contains temperature, relative humidity, precipitation and wind
speed.

## Stakeholders and requirements

Imagine it is 2030 and Rome is reviewing its heat response plan. A city planner
compares hot periods in the 2025 archive, while a civil-protection officer looks up
the individual hours when measurements crossed the prototype thresholds.

| Stakeholder | What they need | What they get and how to interpret it |
|---|---|---|
| Urban planning | Compare heat across districts and time periods, with enough hourly coverage to make the comparison meaningful | Grafana shows daily or monthly mean temperature, hours above 35 °C and hours present. Use the coverage count to check whether the replay has reached the full period. |
| Civil protection | Review when and where configured thresholds were crossed | Grafana lists each historical exceedance with district, observation time, variable and value. The flags reflect the thresholds used at ingestion and support retrospective review. Operational response would require live measurements and acknowledgement tracking. |
| Data-platform operators | Check whether data is flowing and investigate failed records | Grafana shows arrivals and progress toward 43,800 rows. PostgreSQL enforces uniqueness per sensor and observation time. Failed records can be inspected in the Kafka dead-letter topic. |
| Researchers and students | Reproduce the replay and trace results to the input | The five input files provide hourly coverage for 2025. Each stored record includes its source URL and coordinates. The spatial resolution limits neighbourhood-level comparisons. |

## Architecture

```mermaid
flowchart LR
    J[Historical JSON] --> P[Sensor Producer]
    P --> K[Kafka]
    K --> C[Sensor Consumer]
    C --> D[Kafka dead-letter topic]
    C --> DB[(PostgreSQL)]
    DB --> G[Grafana]
```

| Service | Purpose |
|---|---|
| `sensor-producer` | Reads and publishes the historical JSON data |
| `kafka` | Transports weather events |
| `sensor-consumer` | Validates events and stores them in PostgreSQL |
| `postgres` | Stores sensors, measurements and alert flags |
| `grafana` | Displays ingestion progress, historical summaries and threshold exceedances |

Every five seconds, the producer publishes one event for each of the five districts.
Stable UUIDs and `UNIQUE(sensor_id, observed_at)` prevent duplicate database rows.

## Data and expected volume

The replay uses hourly ERA5 historical estimates from Open-Meteo for five Rome
districts during 2025. Each reference file has 8,760 usable hours for the Rome
calendar year. Four districts share the same returned source coordinates, so use
the data to demonstrate replay and aggregation. Comparing local conditions within
Rome would require observations at a finer spatial resolution.
[Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)

| Item | Amount |
|---|---:|
| Districts / simulated sensors | 5 |
| Observations per sensor | 8,760 |
| Expected measurements | 43,800 |
| Events published every cycle | 5 |
| Default cycle interval | 5 seconds |
| Kafka retention | 7 days by default |

Each measurement stores three timestamps: when the weather was observed, when the
event was published and when it reached PostgreSQL. It also stores the source and
coordinates so that a result can be traced back to its origin.

## Queries and indexes

The **RomeSensors Live Weather** dashboard shows ingestion progress, recent
arrivals and the number of stored measurements with threshold flags. Below them,
two panels query the same replay by observation date, in Rome local time. They
cover the 2025 archive independently of the dashboard time picker.

- **2025 weather summary by district** defaults to monthly groups. Set
  **Historical summary** to `day` for daily groups. The reporting reference stays
  at 35 °C so the counts are comparable across periods.
- **2025 threshold exceedances** lists each stored flag as a separate row.
  A single observation can appear more than once if it crosses multiple thresholds.

The exceedance table can be empty early in the replay, which starts in January.
For the demo, wait until **Latest measurements** shows July 2025 in its
**Observed** column. Then set **Historical summary** to `day` and use the
column filters to find `2025-06-28` and `Prati`. The daily summary shows eight
hours above 35 °C. With the default temperature threshold, the same eight
observations appear in the exceedance table. The SQL for both panels is in the
[dashboard definition](grafana/dashboards/rome-weather.json).

The schema in [`database/init.sql`](database/init.sql) uses:

- a primary-key index on `event_id` for event identity;
- the index created by `UNIQUE(sensor_id, observed_at)` for duplicate prevention and
  per-sensor time-series queries;
- `measurements_observed_at_idx` for filtering and aggregating by observation time.

## Running the project

Docker Desktop or Docker Engine with Compose is required. The input files are
stored locally in `data/historical`. From a fresh clone, run this in PowerShell
to download the five files. The request includes the previous UTC day so it
covers the first hour of 2025 in Rome.

```powershell
New-Item -ItemType Directory -Force -Path data/historical | Out-Null
$archive = 'https://archive-api.open-meteo.com/v1/archive'
$period = 'start_date=2024-12-31&end_date=2025-12-31&models=era5&timezone=GMT&timeformat=unixtime'
$hourly = 'hourly=temperature_2m,relative_humidity_2m,precipitation,wind_speed_10m'
$units = 'temperature_unit=celsius&wind_speed_unit=kmh&precipitation_unit=mm'
$locations = [ordered]@{
    TR = 'latitude=41.8898&longitude=12.4707'
    PR = 'latitude=41.9097&longitude=12.4597'
    EU = 'latitude=41.8336&longitude=12.4685'
    SG = 'latitude=41.8859&longitude=12.5096'
    TE = 'latitude=41.9009&longitude=12.5018'
}
foreach ($district in $locations.GetEnumerator()) {
    $path = "data/historical/$($district.Key)-2025-01-01-2025-12-31.json"
    if (Test-Path -LiteralPath $path) { continue }
    $url = "${archive}?$($district.Value)&$period&$hourly&$units"
    Invoke-WebRequest -Uri $url -OutFile $path -UseBasicParsing -ErrorAction Stop
}
```

For a shorter demo, copy `.env.example` to `.env` and set
`PUBLISH_INTERVAL_MS=25` before starting Compose.

```sh
docker compose up --build -d
docker compose ps
```

Default access:

- Grafana uses `admin` as the default username and password. [RomeSensors Live Weather](http://localhost:3000/d/romesensors-live/romesensors-live-weather)
- PostgreSQL: `localhost:55432`, database/user `romesensors`, password `romesensors_local`;
- Kafka: `localhost:9092`.

The `RomeSensors Live Weather` dashboard is provisioned automatically and refreshes
every five seconds.

To change ports, credentials, dates or the publishing interval, copy `.env.example` to
`.env` and edit the values.

## Useful commands

```sh
docker compose logs -f sensor-producer sensor-consumer grafana
docker compose down
```

To also delete the persistent Kafka, PostgreSQL and Grafana data:

```sh
docker compose down -v
```

