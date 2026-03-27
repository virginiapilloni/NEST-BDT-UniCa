# Building Digital Twin – Data Acquisition and Population Architecture (BDT-UniCa)

**NEST Project – Spoke 8 / Task 8.6.3**  
*University of Cagliari (UniCa)*

## Overview

This repository contains the prototypical architecture developed by UniCa for building energy management based on the Digital Twin paradigm, within the NEST project (Task 8.6.3).

The system acquires energy consumption and photovoltaic production data from heterogeneous sources, aggregates and pre-processes them, and uses them to populate the instances of a Building Digital Twin (BDT) ontology hosted on Microsoft Azure Digital Twins. A visualisation dashboard displays the acquired time series. The system also includes a preliminary analysis pipeline for building data provided by ENEA (F40 building, Anguillara).

> **Note on the ontology:** The Building Digital Twin ontology used in this project was developed within the **e.INS project** and is available under the DT for SBEM repository (https://github.com/virginiapilloni/DT_for_SBEM). It is used here as the semantic model for the Digital Twin instances on Azure.

> **Note on data acquisition:** The ODA Data Consumer client (Task 8.6.2) is a prerequisite for this module. See the https://github.com/virginiapilloni/ODA-DC for installation and usage instructions.

---

## Repository Structure
```
├── preprocess.py          # Parsing and conversion to DT for SBEM ontology format
├── populate_adt.py        # Azure Digital Twins REST API population script
├── homes_analysis.py      # Exploratory analysis of HOMES dataset
├── enea_f40_analysis.py   # Preliminary analysis of ENEA F40 building data
└── README.md
```

---

## System Architecture

The architecture is structured in three main layers:
```
┌──────────────────────────────────────────────────────────┐
│                  DATA ACQUISITION LAYER                  │
│                                                          │
│   ODA Stream ──► ODA_DC / save_from_ODA.py                │
│   HOMES Dataset (xlsx/csv) ──► homes_analysis.py        │
│   ENEA F40 Data ──► enea_f40_analysis.py                │
│                         │                               │
│              normalise to a common format                  │
└─────────────────────────┬────────────────────────────────┘
                          │
┌─────────────────────────▼────────────────────────────────┐
│                  LOCAL STORAGE LAYER                     │
│                                                          │
│         consumer_data2.csv  /  xlsx / csv                │
└─────────────────────────┬────────────────────────────────┘
                          │
┌─────────────────────────▼────────────────────────────────┐
│              DIGITAL TWIN LAYER (Azure)                  │
│                                                          │
│   preprocess.py ──► populate_adt.py ──► Azure DT        │
│                                              │           │
│                                    Azure Dashboard       │
└──────────────────────────────────────────────────────────┘
```

### Layer descriptions

**1. Data acquisition layer** — Interfaces with all data sources. The ODA Data Consumer client handles the real-time Kafka stream; dedicated scripts handle reading and parsing of the HOMES and ENEA F40 offline datasets. All data are normalized into a common format before storage.

**2. Local storage layer** — Acquired data are temporarily stored in local CSV/xlsx files (`consumer_data2.csv` for ODA stream data; original xlsx/csv files for HOMES datasets) before Digital Twin population.

**3. Digital Twin layer (Azure)** — The pre-processing script converts stored data into the format required by the DT for SBEM ontology. The population script invokes the Azure Digital Twins REST APIs to update the properties of the relevant instances (building, floor, dwelling unit, device, measurement). A dashboard built on Azure tools enables time series visualization.

---

## Data Sources

### ODA Stream (real-time)
Topic `dhomus.aggregator.1` from the NEST ODA platform. Fields of interest:

| Field | Unit | Description |
|---|---|---|
| `InstantPower` | W | Instantaneous net exchanged power |
| `ElectricPower` | W | Active electric power |
| `PhaseVoltage` | V | Phase voltage |
| `LineCurrent` | A | Line current |
| `ProducedActiveEnergyReading` | Wh | Cumulative produced active energy |
| `InstantProdPower` | W | Instantaneous photovoltaic production power |

### HOMES Dataset (offline)
Prosumer household, Anguillara. Monitored period: 23–29 June 2024 (raw logs); January–June 2024 (quarter-hourly aggregates).

- **User device logs**: instantaneous and quarter-hourly average exchanged and produced active power, cumulative energy.
- **Smart Plug 1** (laptop): power, voltage, current.
- **Smart Plug 2** (microwave oven): power, voltage, current.
- **Quarter-hourly files**: `DU Anguillara 1 Gennaio - 2 Luglio 2024_quartorari.xlsx`, `DU_4 Anguillara 1 Gennaio - 30 Giugno 2024_quartorari.csv`.
- **Monitored appliances of interest**: refrigerator (×3), washing machine (×3), PC workstation (×2), coffee machine (×1), dishwasher (×1).

### ENEA F40 Building (offline)
F40 building, Anguillara. Constructive and thermal characteristics for structural modelling in the Digital Twin:
- Architectural floor plans (.dwg format)
- Wall and slab thermal calculations (heated floor area, volumes per storey)
- General building information (floor areas, inter-storey heights, heated volumes)

> The HOMES and ENEA datasets are not included in this repository. Contact the UniCa team for access.

---

## Output

- **Azure Digital Twins instances**: updated with current energy properties (consumption, production, voltage, current) of the monitored building and its components.
- **Azure dashboard**: time series visualization of energy consumption and photovoltaic production.
- **Preliminary ENEA F40 analysis report**: assessment of F40 data structure and suitability for Digital Twin integration.

---

## Requirements

- Python 3.8 or higher with pip
- Microsoft Azure account with access to an Azure Digital Twins instance configured with the DT for SBEM ontology
- Network access to `oda-nest.bologna.enea.it` (**VPN required**)
- HOMES dataset files and ENEA F40 data available locally (not included in this repository)

---

## Installation

1. Install Python dependencies:
```bash
   pip install confluent-kafka requests pandas openpyxl
```

2. Configure Azure credentials for access to the Azure Digital Twins instance:
```bash
   az login
   # or configure a service principal and set environment variables:
   # AZURE_CLIENT_ID, AZURE_CLIENT_SECRET, AZURE_TENANT_ID
```

3. Load the DT for SBEM ontology into your Azure Digital Twins instance via the Azure portal or Azure CLI.

4. Set connection parameters in the population scripts:
   - ODA API Gateway endpoint (default: `http://oda-nest.bologna.enea.it:50005`)
   - Azure Digital Twins endpoint (specific to your Azure instance)
   - Azure credentials

5. Place the HOMES and ENEA F40 dataset files in the `data/` directory.

---

## Quick Start

1. Activate the VPN to reach `oda-nest.bologna.enea.it`.

2. Collect data from the ODA stream:
```bash
   python save_from_ODA.py
```
   Data will be saved to `data/consumer_data2.csv`. Interrupt with `Ctrl+C` when enough data has been collected.

3. Pre-process the collected data:
```bash
   python preprocess.py
```

4. Populate the Azure Digital Twins instances:
```bash
   python populate_adt.py
```

5. Verify the updated properties via the Azure portal or the visualisation dashboard.

---

## Configuration

| Parameter | Where to set | Description |
|---|---|---|
| ODA API Gateway URL | `save_from_ODA.py` | Default: `http://oda-nest.bologna.enea.it:50005` |
| Azure DT endpoint | `populate_adt.py` | Your Azure Digital Twins instance URL |
| Azure credentials | Environment variables or Azure CLI | `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`, `AZURE_TENANT_ID` |
| HOMES data path | `preprocess.py` | Local path to HOMES xlsx/csv files |
| ENEA F40 data path | `enea_f40_analysis.py` | Local path to ENEA F40 files |
---

## References and Additional Material

- ODA platform repository (UniPi): [https://github.com/di-unipi-socc/ODA](https://github.com/di-unipi-socc/ODA)
- Building Digital Twin ontology: https://github.com/virginiapilloni/DT_for_SBEM
