# Architecture — INSTRUMENT.Power

← [Manual and Artifacts](INDEX.md)

36 models, 4 command tables, ports 15500 to 15535.

```
INSTRUMENT.Power/
  thing.json          roles on the bench (authored)
  gui/                Power.cad.json Power.dxf Power.json Power.probe.json Power_N.json
  <Model>/            <Model>.gui and <Model>.api.json ; with a table also .komand, .scpi.json, commands_tree.md, SOURCES.md
  Documentation/      wiki; SDK.md and SDK/ are generated
```

Models: 6032A, 66000A, 66101A, 66102A, 66103A, 66104A, 6632B, DP711, DP832, DP832A, E3610A, E3615A, E3620A, E36300 Series, E3630A, E3631A, E3632A, E3633A, E3634A, E3640A, E3641A, E3642A, E3643A, E3644A, E3645A, E3646A, E3647A, E3648A, E3649A, HMP2020, HMP4040, N6700C, N6701C, N6702C, NGL200, NGM200.

## Flow

1. DATABASE.server.BIM holds one part for each model. Its panel generator writes the files here.
2. `_komand/generate_device_apis.py` writes each `api.json` from the model table, or from the donor `66101A`.
3. The images of NODE.BareMetal, DISCOVERY.Engine and WEB.OsApi copy the library.
4. The orchestrator stamps one panel for each discovered box and publishes it retained.
5. A press reaches KOMAND on the bus. KOMAND writes SCPI to the write topic of the box. The VISA plugin does the exchange.
6. KOMAND publishes the reply retained under `Reading/<command>`.

## SDK pages

`_komand/family_sdk_docs.py` writes `README.md`, `SDK.md` and one page for each model. The box connectors on each page come from the BIM part.
