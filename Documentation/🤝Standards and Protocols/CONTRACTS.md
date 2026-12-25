# Contracts: INSTRUMENT.Power

Every entry, one by one: [Command tables](COMMAND-TABLES.md).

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
- `Power_N.json`: the block that repeats for a bank (`ORCHESTRATOR.hunter.VISA/src/instruments/repeat.rs:34`).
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

## Model folders

A model is a folder that holds `<Model>.gui`. This family has 36. Every folder has `<Model>.gui` and `<Model>.api.json`; the table lists the other files.

| Model | Other files |
|---|---|
| `66101A` | `66101A.komand`, `66101A.scpi.json`, `SOURCES.md`, `commands_tree.md` |
| `66102A` | `66102A.komand`, `66102A.scpi.json`, `SOURCES.md`, `commands_tree.md` |
| `66103A` | `66103A.komand`, `66103A.scpi.json`, `SOURCES.md`, `commands_tree.md` |
| `66104A` | `66104A.komand`, `66104A.scpi.json`, `SOURCES.md`, `commands_tree.md` |

`<Model>.scpi.json` is the SCPI tree of the model (`_komand/schemas/scpi.schema.json`, checked by `_komand/scpi_paths.py`). Keys used here: `manual`, `model`, `optional`, `roots`, `unresolved`.

## Argument and reply vocabulary of the command tables

- `arg` / `args` keys: `default`, `domain`, `kind`, `limits`, `min`, `unit`, `values`.
- argument `kind` values: `bool`, `enum`, `integer`, `numeric`, `unknown`.
- `returns` keys: `count`, `fields`, `separator`, `type`, `unit`; `returns.type` values: `AARD`, `BOOL`, `CRD`, `ERROR`, `NR1`, `NR3`, `STR`.
- `utopia` marks (the `UTOPIA` stacked read, `_komand/generate_device_apis.py:450`): none.

## Panel field contract

Keys and values that the files in `gui/` carry, with the line of the first use in that file. The reader column names one place in the code that uses the key.

### `gui/Power.cad.json` (212 lines)

- Widget `type`: `OcaBin` :3, `OcaTable` :12.
- Bus topics: `APK.audio/Gui/CaptureDrawing/Power/groups` :86 (and 4 more under `APK.audio/Gui/CaptureDrawing/Power/`); `APK.audio/System/CapturePoints/Power/<serial>/<terminal>` :72 (and 2 more under `APK.audio/System/CapturePoints/Power/`).

### `gui/Power.json` (942 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :15, `OcaSeparator` :865, `_GuiActuator` :476, `_GuiButtonToggle` :582, `_GuiFaderHorizontal` :357, `_GuiKnob` :371, `_Horizontal_with_dial_Value` :317, `_NeedleVUMeter` :83, `_Status_Light` :724, `_TextInput` :920, `_TrapezoidButton` :30, `_Value` :317.
- `komand_type`: `do` :106, `nab` :72, `rig` :520, `set` :73.
- `sub_path`: `Power` :74.
- `command`: `Read_IDN` :877, `Reset_Device` :822, `Set_Levels` :475, `Set_Output` :75, `module_settings` :78.
- `readback`: `module_settings` :78.
- `input_name`: `state` :76.
- Listen names: `module_settings/meas_current` :214, `module_settings/meas_voltage` :147, `module_settings/oper_condition` :752, `module_settings/output` :80, `module_settings/set_current` :470, `module_settings/set_voltage` :392.
- Placeholders: `${family}` :583, `${slug}` :583.
- Bus topics: `APK.audio/Gui/Link/${family}/${slug}/exclude` :583.

### `gui/Power.probe.json` (127 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :12, `OcaTable` :36, `_GuiSweepStatus` :22.
- HTTP endpoints: `/api/discovery/sweep` :27, `/api/poke` :62.
- Bus topics: `APK.audio/Gui/CapturePoints/Power` :40; `APK.audio/System/CapturePoints/Poke` :63; `APK.audio/System/CapturePoints/Power/<serial>/<terminal>` :84 (and 2 more under `APK.audio/System/CapturePoints/Power/`); `APK.audio/System/CapturePoints/Sweep` :26.

### `gui/Power_N.json` (462 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :15, `_GuiActuator` :40, `_GuiBankBars` :392, `_GuiLinkGang` :355, `_GuiTrendChart` :368, `_GuiValue` :29, `_NeedleVUMeter` :90.
- `komand_type`: `nab` :79.
- `sub_path`: `Power` :2.
- `command`: `module_settings` :82.
- Listen names: `module_settings/meas_current` :221, `module_settings/meas_voltage` :154.
- Placeholders: `${model}` :17, `${resource}` :17, `${slot}` :17.
- Bus topics: `APK.audio/System/Protocols/visa/Device/Power/+/+/Reading/module_settings/meas_current` :420 (and 1 more under `APK.audio/System/Protocols/visa/`).

| Key | First use | A reader |
|---|---|---|
| `command` | `gui/Power.json:75` | `AUDIO.komand/src/models.rs:31` |
| `converter` | `gui/Power.json:77` | `AUDIO.komand/src/models.rs:35` |
| `enable` | `gui/Power.json:72` | `AUDIO.komand/src/models.rs:25` |
| `endpoint` | `gui/Power.probe.json:27` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/special/SweepStatus/SweepStatus.jsx:44` |
| `input_name` | `gui/Power.json:76` | `AUDIO.komand/src/models.rs:33` |
| `komand_domain` | `gui/Power.json:391` | `ORCHESTRATOR.hunter.VISA/src/instruments/panel_template/domains.rs:20` |
| `komand_handler` | `gui/Power.json:71` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/MqttProvider.jsx:82` |
| `komand_listen` | `gui/Power.json:80` | `ORCHESTRATOR.hunter.VISA/src/instruments/panel_template/bind_readout.rs:57` |
| `komand_listen_transform` | `gui/Power.json:753` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:283` |
| `komand_nab_on_load` | `gui/Power.json:579` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:112` |
| `komand_readout` | `gui/Power.json:928` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:144` |
| `komand_type` | `gui/Power.json:73` | `AUDIO.komand/src/models.rs:27` |
| `poke` | `gui/Power.probe.json:61` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:168` |
| `readback` | `gui/Power.json:78` | `AUDIO.komand/src/models.rs:50` |
| `refresh` | `gui/Power.cad.json:76` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:196` |
| `source` | `gui/Power.cad.json:77` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaSchematicRail.jsx:36` |
| `stream` | `gui/Power.probe.json:63` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:409` |
| `sub_path` | `gui/Power.json:74` | `AUDIO.komand/src/models.rs:29` |

## Audit coverage

Read (2026-12-24): `thing.json`, this page, and the parent library's Python tools, Rust crate and schemas. The 4 command table(s), the files in `gui/` and the `.scpi.json` files were analysed by script (keys, counts, values, line numbers), not read line by line; samples were read by eye. `<Model>.gui` and `api.json` files: counts and keys by script, a sample read. Not read: `README.md` (generated), `commands_tree.md`, most `SOURCES.md`, `.dxf` drawings and any spreadsheet.
