# Home Assistant examples

Five automations from a personal smart-home installation, rewritten with generic entity IDs so the real devices, notification targets and credentials are not in the repository.

These files are examples for a portfolio. They are not a backup, and they will not run if pasted into another Home Assistant without new entity IDs.

Portfolio: https://mbrp95.github.io/

## Problem

A house with an alarm, shutters, lights and a power limit needs a few routines that match how people actually leave, come back and sleep. Publishing the live configuration would also publish the real device names and the alarm details.

## Solution

Keep the behaviour, replace the identifiers. Each file is one automation with a short description of the trigger and the action.

## Examples

| File | What the example does |
| --- | --- |
| `house_away_mode.yaml` | When the alarm becomes armed away, turn off climate and lights, close shutters, lock the door, notify. |
| `house_disarm.yaml` | On an arrival input, disarm, turn on a light, open a shutter, unlock the door, notify. The alarm code is not in the file. |
| `house_night_mode.yaml` | After the living-room light has been off for five minutes at night, and `input_boolean.key_holder_active` is on, close shutters, turn off climate and arm home. |
| `awning_wind_protection.yaml` | Move the awning from `sensor.wind_speed` and daylight. The numeric threshold in the file is 10. The file does not declare a unit. |
| `energy_overload_management.yaml` | Above 4500 on `sensor.house_power`, notify and switch off two non-essential loads; notify again below 3500. The file does not declare a unit for that sensor. |

The night file is the software-side counterpart of the separate project [Smart Key Holder](https://github.com/MBRP95/SmartKeyHolder). The boolean name is the link. The live entity that sets it is not in this repository.

## How it works

Home Assistant watches the trigger entity. If the conditions pass, it calls the services in order. Nothing in this repository sends those calls itself. There is no add-on, no dashboard and no secret store.

```text
Physical key holder  →  smart relay  →  Home Assistant input
                                              │
                                              ├─ away / night / disarm routines
                                              ├─ awning routine (wind, sun)
                                              └─ load routine (power sensor)
```

Only the right-hand side is represented here, and only with placeholder IDs.

## Technologies

Home Assistant automation YAML. No custom component. No pinned Home Assistant version is declared in the repository, so no version is claimed.

## Diagram

There is no live dashboard in this repository. The diagram lists the five public examples only.

![Five sanitized Home Assistant examples](docs/examples.svg)

## Installation

Do not import these files into a live system as they are. For each automation:

1. Create the entities named in the file, or replace the names with the real ones.
2. Replace `notify.mobile_app` with a real notification service.
3. Set any alarm code only in the local system. `house_disarm.yaml` leaves the code commented as `REPLACE_LOCALLY`.
4. Reload automations and trigger the condition once, on purpose, before relying on it.

There is no package install and no demo URL.

## Limitations

- Numeric thresholds 4500 and 3500 (`sensor.house_power`) and 10 (`sensor.wind_speed`) are the values written in the examples. Units for those sensors are not declared in the files, so they are not stated here. The night example uses a five-minute delay and a time window from 20:00:00 to 06:00:00, which are written as times in the YAML. These figures are not presented as measured results from the house.
- This repository is a selection of five sanitized examples, not a complete live Home Assistant export.
- Away mode and disarm show the intended sequence. Whether every device in the real house follows that sequence is not re-tested from these files.
- The repository has no README history of hardware brands, so this file does not add any.

## Role

These routines are personal practical work: deciding what should happen when the house is empty, asleep or over the power limit, and documenting that behaviour without publishing the installation.
