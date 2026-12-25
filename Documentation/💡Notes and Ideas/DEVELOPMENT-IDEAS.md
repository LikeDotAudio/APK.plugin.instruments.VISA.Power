# Development ideas — INSTRUMENT.Power

← [Notes and Ideas](INDEX.md)

These are directions that the code and its history show. They are not a plan. Roadmap items live only in the APK.audio `roadmap.htm`.

## Linked supplies

The `0_LINK` group and `gui/Power_N.json` drive many modules and plot volts out for every module.

## Power as a sum

The bank view computes power as voltage times current for every module.

## Retire, do not erase

Rows that the module disproved carry `retired` and a reason, so the same mistake is not added again.
