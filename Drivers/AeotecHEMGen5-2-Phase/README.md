# Aeotec HEM Gen5 (2 Phase) Driver

This driver is for the Aeotec Gen 5 Home Energy Monitor (HEM), 2 Phase Version.

**IMPORTANT RESTRICTIONS:**

- *THIS DRIVER IS CURRENTLY FOR THE H.E. C-7 HUB ONLY*
- *THIS DRIVER WAS DEVELOPED AND TESTED ONLY AGAINST FIRMWARE 1.37 ON THE HEM*
- *THIS DRIVER IS FOR THE ZW095-A ONLY*

## Status

This driver is in `BETA` status and is considered a *MVP* (Minimum Viable Product). While all basic functionality should work, nothing extra has been added. Please file issues with feature requests if there is a functionality you would like to see added.

## Configuration

Hubitat does not support multi-select options in *driver* preferences, so each measurement has its own dropdown that assigns it to a report group (`Group 1`, `Group 2`, `Group 3`) or `Not reported`. The driver adds up the matching bits for parameters 101-103 itself. The interval for each group is set in seconds with the `Group N Report Interval` preferences.

The defaults are: Group 1 (15 s) Power for the total and both clamps; Group 2 (30 s) Current for both clamps; Group 3 (300 s) Energy for the total and both clamps; Voltage not reported (see Known Issues).

An example that keeps Z-Wave traffic low while logging per-clamp values:

- Group 1 (15 s): Power (W) for Clamp 1 and Clamp 2
- Group 2 (30 s): Current (A) for Clamp 1 and Clamp 2
- Group 3 (300 s): Energy (kWh) for Clamp 1 and Clamp 2
- Everything else: `Not reported`

With reports pushed by the meter there is no need to poll. If you do need an on-demand reading:

- `refresh` sends 3 Meter Gets (Power for the total and each clamp).
- `refreshAll` sends the full set of 27 Gets (every scale on every endpoint) and takes several seconds. Do not poll with it.

## Known Issues

- Hubitat's driver interface does not support multi-select options (see Configuration above).
- On the unit this was tested with (see below), reports pushed by the meter's report groups carry a reduced scale value: Voltage arrives as scale 0 (kWh) and Current arrives as scale 1 (kVAh). The driver therefore treats a pushed scale 1 as Current (A). **Do not assign Voltage to a report group**, because it will be recorded as energy. If you need Voltage, request it with `refreshAll`. This was observed on one unit and one firmware; please report whether it behaves differently on yours.
- On the unit this was tested with, Selective Reporting (parameter 3) with the default 50 W / 10 % thresholds produced no power reports at all while a ~2 kW load was running. Leaving it disabled is recommended unless you have confirmed it works on your unit.

## Tested environments

**Hubs:**
- `C-7`
- `C-8 Pro` (Z-Wave JS; 0.2.0 changes)

**HE Software:**
- `2.2.4.158` (C-7)
- `2.5.3.148` (C-8 Pro; 0.2.0 changes)

**HEM:**
- 0.2.0 was tested on a unit running Aeotec custom firmware that disables S0, included on the hub without security.

## Release Notes

- 0.1.0: Initial Release
- 0.1.1: Fix typo introduced in cleanup of code
- 0.1.2: Add back in ability to enable debug messaging
- 0.1.3: Cleanup of cruft and a bit of debug logging added
- 0.1.4: Tiny bit of cleanup
- 0.2.0: Lightweight `refresh` (power only) with an overlap guard; new `refreshAll` command for the full 27-Get refresh. Report groups are configured with one dropdown per measurement. Pushed Current (arriving as scale 1) is mapped to current (A). Reduced config traffic in `updated`/`initialize`. Fixed multi-channel association removal. Miscellaneous cleanup.
