# Contracts: INSTRUMENT.Power

← [Repo README](../../README.md)

Paths that start with `_komand/` or name another stack are in the parent repository or in the APK.audio tree. Line numbers are as of this page.

## `thing.json` (authored)

| Field | Value here |
|---|---|
| `family` | `Power` |
| `folder` | `INSTRUMENT.Power` |
| `roles` | source, metering |
| `about` | DC power supplies: they source, and meter what they source. |

Read by `_komand/family_sdk_docs.py` (`_komand/family_sdk_docs.py:391`) and by WEB.OsApi at `/api/instrument/families`.

## Family entry in the parent `manifest.json`

- `tab` = `5_Power`. The leading digit fixes the port lane (`_komand/generate_device_apis.py:159`).
- `bim.models`: 39 keys that map a model name to a BIM part.
- `groups[]`: `0_LINK` (station `PSU_Link`, id `50.100.5.9`, over `devices` by `type`).

## `<Model>.gui` (model record)

Schema: `_komand/schemas/gui.schema.json`. Required: `model`, `manufacturer`, `type`, `notes`. Keys used in this family: `model`, `manufacturer`, `type`, `notes`, `vocabulary`, `channels`, `watts`, `domains`.
`manufacturer`, `type` and `notes` must agree with `_komand/knownDevices.json` (`_komand/generate_device_apis.py:75`).

## `<Model>.komand` (command table)

Schema: `_komand/schemas/komand.schema.json` and `command.schema.json`. Top level: `model`, `family`, `set`, `do`, `rig`, `nab`.
Each command: `scpi`, `description`; optional `scpiFast`, `arg`, `args`, `returns`, `group`, `subsystem`, `notes`, `unverified`, `alias_of`, `retired`, `retired_because`, `model_only`, `utopia`.
The AUDIO.komand agent loads the file (`AUDIO.komand/src/repository.rs:121`).

| Table | set | do | rig | nab | unverified | retired |
|---|---:|---:|---:|---:|---:|---:|
| 66101A | 152 | 65 | 2 | 72 | 278 | 13 |
| 66102A | 151 | 65 | 4 | 73 | 280 | 13 |
| 66103A | 151 | 65 | 4 | 73 | 280 | 13 |
| 66104A | 152 | 66 | 4 | 74 | 283 | 14 |

## `<Model>.api.json` (generated)

Top level: `api_version`, `model`, `family`, `manufacturer`, `notes`, `inherited_from`, `service`, `transport`, `verb_mapping`, `summary`, `endpoints`. Do not edit it.

| Model | Port | Commands from | get | set | nab | rig | do |
|---|---:|---|---:|---:|---:|---:|---:|
| 6032A | 15500 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| 66000A | 15501 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| 66101A | 15502 | own table | 64 | 149 | 66 | 2 | 61 |
| 66102A | 15503 | own table | 64 | 148 | 67 | 4 | 61 |
| 66103A | 15504 | own table | 64 | 148 | 67 | 4 | 61 |
| 66104A | 15505 | own table | 64 | 149 | 67 | 4 | 62 |
| 6632B | 15506 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| DP711 | 15507 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| DP832 | 15508 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| DP832A | 15509 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3610A | 15510 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3615A | 15511 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3620A | 15512 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E36300 Series | 15513 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3630A | 15514 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3631A | 15515 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3632A | 15516 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3633A | 15517 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3634A | 15518 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3640A | 15519 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3641A | 15520 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3642A | 15521 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3643A | 15522 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3644A | 15523 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3645A | 15524 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3646A | 15525 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3647A | 15526 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3648A | 15527 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| E3649A | 15528 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| HMP2020 | 15529 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| HMP4040 | 15530 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| N6700C | 15531 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| N6701C | 15532 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| N6702C | 15533 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| NGL200 | 15534 | `66101A` | 64 | 149 | 66 | 2 | 61 |
| NGM200 | 15535 | `66101A` | 64 | 149 | 66 | 2 | 61 |

The port is `15000 + 5 * 100 + model index` (`_komand/generate_device_apis.py:115`). It is an address in the specification. No per-model process listens on it.

### HTTP (served by WEB.OsApi)

- `GET /api/instrument/api?model=<Model>&family=Power`: the whole command surface.
- `GET /api/instrument/Power/<Model>`, `…/<verb>/<command>`, `…/health`: descriptions only.
- `GET /api/instrument/status?protocol=visa&resource=…`: one discovered box and its write topic.
- `POST /api/instrument/send`: one SCPI command; the reply returns in the response.
- Each `api.json` also names `/ws/instrument/Power/<Model>` and `/run/apk/instruments/Power.<Model>.sock` (`_komand/generate_device_apis.py:195`).

### Instrument transport (outbound)

VISA resource templates for LAN, raw socket, HiSLIP, GPIB, USB and serial. Socket ports: raw SCPI 5025, HiSLIP 4880, VXI-11 111, telnet 5024 (`_komand/generate_device_apis.py:138`).

## Bus (MQTT)

| Topic | Direction | Retained | Payload |
|---|---|---|---|
| `APK.audio/Gui/Komands/Power/<Command>` | in | no | `{"command": …}` or a control value |
| `<control>/config` | in | as the panel sends it | `komand_handler`: `enable`, `komand_type`, `command`, `model`, `input_name`, `target` |
| `APK.audio/System/Protocols/visa/Device/Power/<Model>/<Dev>/Write` | out to the box | no | SCPI text |
| `…/<Dev>/Reading/<command>` | out | yes | the split reply |
| `APK.audio/System/Gui/Panels/<device>` | out | yes | the stamped panel |

KOMAND never acts on a retained publish (`AUDIO.komand/src/mqtt.rs:10`). The device root is defined at `PLUGIN.VISA/SRC/src/bus_topics.rs:28`. Panels are published at `ORCHESTRATOR.hunter.VISA/src/instruments/present.rs:183`.

## Panel files (`gui/`)

Files: `Power.cad.json`, `Power.dxf`, `Power.json`, `Power.probe.json`, `Power_N.json`.

- `Power.json`: an OCA-style tree (`OcaBin`, `OcaBlock`, fields). The orchestrator stamps it once per device.
- `Power_N.json`: the block that repeats for a bank (`instruments/repeat.rs:20`).
- `.cad.json`, `.probe.json`, `.dxf`: the drawing, its probe points and the DXF export.
- Commands that the panel files name: `Read_IDN`, `Reset_Device`, `Set_Levels`, `Set_Output`, `module_settings`.

The panels and tables come from the BIM part (ROAD-3565). `generate_panels.py --check` in DATABASE.server.BIM compares them.

## Checks

- `python3 _komand/generate_device_apis.py --check`
- `python3 _komand/family_sdk_docs.py --check Power`
- `_komand/check.sh` runs all checks of the library.

## External standards

- SCPI-99: header paths, short forms and the `;` path rule (`_komand/scpi_paths.py`).
- IEEE 488.2: common commands such as `*IDN?`; `*IDN?` goes last in a stacked message.
- VISA resource strings for LAN, GPIB, USB and serial.
