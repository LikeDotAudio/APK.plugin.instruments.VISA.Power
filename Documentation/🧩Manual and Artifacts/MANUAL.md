# Manual: Power instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 36 DC power supplies for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The power supply must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: 66101A, 66102A, 66103A, 66104A.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.Power/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

## Operate

1. Find the supply in the OS Instruments tab.
2. Open its touch panel.

> **CAUTION:** Disconnect the load before you set a new voltage, if the new voltage can damage the load.

3. Set the voltage and the current limit with the two controls.
4. Push SET V AND I to send both values in one message.

> **WARNING:** The output supplies real power to the load.

5. Switch OUTPUT on.
6. Read volts, amps and watts on the meters.
7. Push READ to read the module settings and the regulation mode.

## Screen description

The first tab has an output switch and three needle meters. The second page holds the set controls and the readback values.

![The 66101A panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-66101A.png)

*The 66101A panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The supply drops to CC mode | The current reached the limit | Raise the limit only after you check the load |
| `INST:NSEL` returns -113 | A module at its own GPIB secondary address has no INSTrument subsystem | Use `Set_Levels`, which sends `VOLT` and `CURR` directly |
| A link command returns -148 | The value must be a quoted string | Use the current table |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- Only the 66101A to 66104A have `.komand` tables. The other 32 models borrow the 66101A table.
- Borrowed limits do not fit other supplies. Check the range of your model before you set a value.
- Only the four 661xxA `.gui` files declare voltage and current ranges.
