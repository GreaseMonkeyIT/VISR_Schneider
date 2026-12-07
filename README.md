# VISR: energy and maintenance analysis for small and medium factories

Team SiliconKnights. Schneider Electric Yuva Yodha 2026, Challenge 04: Smart Manufacturing.

VISR reads the energy meters and the PLC signals of a factory. It keeps the energy and carbon
accounts of each machine, finds the machine that causes a fault, plans the maintenance, and ranks
the energy measures by payback. It runs on one on-site computer and needs no internet.

This repository holds the Stage 2 prototype. The prototype runs on a physics simulation of an
automotive supplier plant with 37 metered machines. All values come from this simulated plant. They
are provisional until real meters confirm them.

## Solution flow

<p align="center">
  <a href="docs/images/visr-solution-flow.svg">
    <img src="docs/images/visr-solution-flow.svg" alt="VISR solution flow: factory floor, collect, analyse and users, with one fault followed through the flow" width="100%">
  </a>
</p>

## What the prototype does

1. **Live plant map and three-dimensional plant view.** Each machine shows its present value against
   its learned normal range. Overlays show the electrical, compressed-air and cooling-water networks.
2. **Root-cause analysis.** The engine learns the normal behaviour of each machine from normal
   operation only. It needs no record of past failures. When a fault starts, the engine names the
   machine that caused it, the path to the affected machines and the first action.
3. **Energy and carbon accounts.** The accounts use the meter registers: the energy of each machine,
   the maximum demand, the power factor, the bill by the tariff order of the state, and the Scope 1
   and Scope 2 emissions.
4. **Energy baselines.** One regression model for each machine follows ISO 50006. The acceptance
   rule comes from ASHRAE Guideline 14. Energy above the 3-sigma limit of a model counts as waste.
5. **Predictive maintenance.** Each wear part has a health value, a due date, a cost and a downtime.
6. **Improvement plan.** The plan ranks repairs and upgrades by payback, with the investment, the
   yearly saving, the carbon saved and the net present value.
7. **Owner screen.** Three views: today and the plan, a flow diagram of the electricity in kWh or
   in rupees, and comparisons with earlier months and years. Every trend chart is a Grafana panel.

## Layout

The folders of the Stage 2 prototype:

| Path | Content |
|---|---|
| `plant/` | The physics simulation of the plant: 37 metered machines, the utilities and 16 faults (`plant/model/README.md`) |
| `live/` | The plant service on the wall clock and the streaming analysis engine with its incidents (`live/README.md`) |
| `energy/` | The energy accounts: meter registers in 30-minute records, the bill, the carbon, the baselines, the maintenance and the plan (`energy/README.md`) |
| `twin/`, `eval/` | The analysis engine: one small model for each machine, the root-cause method and the score harness (`twin/README.md`, `eval/README.md`) |
| `dashboard/` | The operator screens and the owner screen (`dashboard/README.md`) |
| `deploy/console-preview.sh` | Starts the plant, the engine, the energy accounts, Grafana and the screens as containers on one computer |
| `video/` | The scripts that recorded the Stage 2 video from the keyboard (`video/README.md`) |

The collection and control layer, and the tools:

| Path | Content |
|---|---|
| `scada/` | The SCADA tag server, its Modbus TCP and S7comm drivers and one register map for each device model |
| `vplc/`, `plc/` | The virtual PLC runtime with Structured Text tasks, and the OpenPLC program (IEC 61131-3) |
| `aggregator/`, `correlation/` | The signal collector and the first causal engine |
| `api/` | The login, the operator gate for setpoint changes and the tamper-evident audit log |
| `native/` | A native engine and console in Rust, in progress |
| `soak/` | The long-run recorder |
| `scripts/` | `check_commit.py`, the guard that keeps data and credentials out of git |

Some code comments cite design notes and log entries by name, for example "LOG-118" or "FLEET.md 4.2".
These notes are not published. The code and the README of each folder hold what a reader needs.

## Run it

`CONTRIBUTING.md` gives the setup of Python 3.11 and Node.js.

Run the tests:

    python -m pytest plant/tests twin/tests eval/tests live/tests energy/tests -q

Start the simulated plant in real time, with an air leak 600 s after the warm-up:

    python -m live.plant_service --seed 60000 --speed 1 --port 9110 --fault F6:0.5:600

Compute the energy accounts of 6 simulated hours:

    python -m energy run --seed 60000 --hours 6

Start the analysis engine on the live plant (`eval/README.md` tells you how to train the models):

    python -m live.engine_service --pack eval/results/<campaign>/live-pack.pkl --plant http://127.0.0.1:9110 --port 9111 --cap 2

Start the whole preview with the screens on a Linux computer with Docker:

    LIVE=1 bash deploy/console-preview.sh

### Deploy from a new clone

The repository holds the source only. The preview also needs four items that the code makes. Git
does not hold them, because they are results and not source.

| Item | Command that makes it |
|---|---|
| The trained models of the engine | `python -m eval.nodes ... --save-models`, then `python -m live.engine pack eval/results/<campaign>` (`eval/README.md`, `live/README.md`). This step simulates many plant days and needs some hours. |
| The energy baseline | `python -m energy campaign ...` (`energy/README.md`) |
| The plant recording for the three-dimensional view | `python plant/floor/replay.py --seed 3 --hours 4 --warmup-h 3` |
| The site weather file (optional) | Without it, the plant uses its design-condition weather |

The deploy script takes two settings on a new computer. `GRAFANA_IMAGE` names a Grafana image, for
example an official `grafana/grafana` image. `ADDR` gives the address on which the screens listen,
for example `127.0.0.1`. Without `ADDR`, the script asks Tailscale for the address.

## Data

The plant data is simulated. The physics simulation produces every meter reading and every machine
signal. This repository holds no data from a real factory.

The parameters of the simulation and of the accounts come from published sources: the tariff order
of the Jharkhand State Electricity Regulatory Commission, the CO2 Baseline Database of the Central
Electricity Authority, the IPCC 2006 fuel factors, NASA POWER weather data, manufacturer documents,
and IEC and ISO standards. The README of each folder cites its sources.

## Standards and Schneider Electric products

| Part of the prototype | Standard and product path |
|---|---|
| Virtual PLCs | IEC 61131-3 logic, for EcoStruxure Machine Expert. IEC 61499, for EcoStruxure Automation Expert |
| SCADA server | OPC UA (IEC 62541) and MQTT Sparkplug B, so that AVEVA System Platform or EcoStruxure Machine SCADA Expert can host VISR |
| Simulated meters | Class 0.5S or class 1 meters on Modbus. PowerLogic ION9000 at the incoming supply |
| Energy accounts and baselines | ISO 50001, ISO 50006, ASHRAE Guideline 14, IPMVP Option B |
| Carbon report | GHG Protocol, Scope 1 and Scope 2 |
| Login, device keys, audit log | IEC 62443-3-3 |

The product paths in this table are planned. The prototype does not connect to these products yet.

## Status

Working in the prototype: the simulated plant with its meters and virtual PLCs, the accounts, the
baselines, the root-cause analysis, the maintenance schedule, the plan and the screens.

Under construction: the gateway for serial meters, the registers of real drives, the import of the
production count, the corrective setpoint change through the PLC, and the optional cloud report.

Safety interlocks stay on certified hardware. VISR never overrides them.

## Contributing and security

`CONTRIBUTING.md` gives the setup, the tests, the commit style and what stays out of git.
`SECURITY.md` says how to report a security problem.
