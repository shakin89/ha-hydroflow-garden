# HydroFlow Garden: Smart and Unlimited

[![HydroFlow Garden](https://raw.githubusercontent.com/shakin89/ha-hydroflow-garden/main/docs/images/HA-HydroFlow-Garden_small.jpg)](https://raw.githubusercontent.com/shakin89/ha-hydroflow-garden/main/docs/images/HA-HydroFlow-Garden.jpeg)

<img src="https://raw.githubusercontent.com/shakin89/ha-hydroflow-garden/main/docs/images/flag-it.svg" width="18" alt="IT"> [Leggi in italiano](README.it.md)

**HydroFlow Garden joins [Irrigation Unlimited](https://github.com/rgc99/irrigation_unlimited) and
[Smart Irrigation](https://github.com/jeroenterheerdt/HAsmartirrigation) into one irrigation system you
configure and run from the Home Assistant UI.**

- **Irrigation Unlimited** is a solid scheduler and valve sequencer. It does not know how much water your
  plants need, and you configure it in YAML.
- **Smart Irrigation** calculates how long each zone should water from weather and evapotranspiration. It
  does not drive your valves on your own multi-zone schedule.

Making the two work together usually takes a pile of hand-written automations: copy durations into IU
before each run, reset buckets afterwards, and handle rain, offline devices and notifications.
HydroFlow Garden is that missing layer, built as a native integration.

## Highlights

- **Unlimited controllers**, each with **up to 99 zones** and **up to 9 programs**, so up to 9 separate
  start times a day per controller.
- **Everything programmable from the UI.** For every program you set the start time (fixed, sunrise or
  sunset with an offset), the active months and eco cycles, and for every zone its own weekdays and
  duration. HydroFlow Garden sends this to Irrigation Unlimited through its actions, without
  writing any file. It guarantees that zones of the same program never open together.
- **Smart Irrigation in the loop.** Before each program, the Smart Irrigation durations are sent to
  IU. After the run, a zone's bucket is reset only if it delivered at least 90% of the plan with its
  valve device online.
- **Rain aware.** Every day it reads the forecast and suspends the active controllers when the
  probability and the expected mm are both over your thresholds. A scheduled run that starts while it
  rains is cancelled.
- **Device-offline protection (preflight).** If the valve controller (for example ESPHome) is offline
  before a run, HydroFlow Garden waits for it, then suspends the run or cancels it. No bucket is reset
  for water that was never delivered.
- **Cistern fill.** Turns a fill pump or valve on N minutes before each program, for M minutes. A fill
  turned on by hand (*Fill pump* in the Settings view) also stops after M minutes, even with the engine off.
- **Notifications and an event log.** Start, finish, cancel, rain and fault messages go to notify
  entities, mobile apps or persistent notifications. Every valve and run is also written to a plain text
  log with rotation.
- **Generated dashboard.** A ready-made storage dashboard, rewritten automatically whenever the
  configuration changes: four views per controller (*Today*, *Programs*, *Zones*, *Settings*), with
  three colour themes (*Salvia*, *Laguna*, *Terracotta*) or the Home Assistant theme, each light, dark
  or following Home Assistant.

## Requirements

| Required | What for |
|---|---|
| [Irrigation Unlimited](https://github.com/rgc99/irrigation_unlimited) | Runs the valves. Its configuration must be included from a file: `irrigation_unlimited: !include irrigation_unlimited.yaml`. HydroFlow Garden gives you the content to paste in that file and never writes it. |
| [button-card](https://github.com/custom-cards/button-card) | Generated dashboard (every card is a button-card) |

| Optional | What for |
|---|---|
| [Smart Irrigation](https://github.com/jeroenterheerdt/HAsmartirrigation) | Weather-based durations per zone |
| One chart card: [apexcharts-card](https://github.com/RomRider/apexcharts-card), [echarts-card](https://github.com/tvcsantos/echarts-card) (5.0 or newer) or [ha-echarts-card](https://github.com/maciejparol/ha-echarts-card) | History chart in the *Zones* view. Without one the chart is left out. After installing one, regenerate the dashboard. |
| A `weather` entity with daily forecasts | Daily rain skip and the forecast sensors |

## Installation

1. Marketplace / HACS → ⋮ → **Custom repositories** → `https://github.com/shakin89/ha-hydroflow-garden`,
   category **Integration** → install → restart Home Assistant.
2. Make sure `configuration.yaml` contains `irrigation_unlimited: !include irrigation_unlimited.yaml`.
   You paste the content of that file in step 4.
3. Settings → Devices & services → **Add integration** → *HydroFlow Garden*.

## How to use

1. **Global settings.** The first form sets notifications, weather and rain thresholds, the log file,
   and the dashboard. Leave **Engine active** off for now. Every field is explained below.
2. **Add a controller.** On the integration page choose **Add controller**: one controller is one
   system with its own pump and valves. Fill in its zones (a valve each) and its programs (a daily start
   each). Every field has a help text under it.
3. **Open the dashboard** from the sidebar (*Irrigation* by default, in the language of Home Assistant). For each program, set:
   - the start time;
   - the active months;
   - eco cycles;
   - for each zone, the weekdays and the duration.
4. **Paste the Irrigation Unlimited file.** A repair issue (Settings → **Repairs**) shows the Irrigation
   Unlimited configuration whenever the file IU runs does not match your controllers, with the engine on
   or off. Paste it as the content of `irrigation_unlimited.yaml`, then run the *Irrigation Unlimited:
   Reload* action. The issue goes away when IU runs it. The action `hydroflow_garden.get_iu_config`
   returns the same text.
5. **Turn the engine on.** Integration page → **Configure** → *Engine active*. From then on every change
   in the dashboard reaches IU within about 5 seconds.
6. **Test.** The **Start test** button of a controller (`button.iu_<c>_test`, on its device page) runs
   every zone for the test duration. It is not in the dashboard for now.

To change zones or programs later, use **Reconfigure** on the controller. The dashboard is regenerated
automatically.

### The Irrigation Unlimited file

HydroFlow Garden never writes files. The text you paste only describes the structure: controllers,
zones, and for each program up to 7 sequences (one per set of zones), all disabled. Times, weekdays, months, durations and
which zones run are sent at runtime through IU's actions, and sent again after every restart and IU
reload. Paste a new text only when the repair issue asks for it: after adding, removing or renaming
zones or programs, adding or removing a controller, or changing eco cycles or soak. Until then those
controllers get no updates.

Durations are set on the zones of each sequence. HydroFlow Garden clears zone-level adjustments made in
IU at every restart and IU reload, because IU ignores them inside a sequence that has its own.

Up to 0.4.3, controllers with 2 to 6 zones could skip some weekdays. After the update the repair issue
appears for them: paste the new text and reload IU. They do not run on schedule until you do.

Up to 0.3.0 (and 0.4.0-beta.2) the integration wrote this file itself. After the update the repair issue appears
once: paste the new text and reload IU.

### Global settings (Configure)

| Field | Meaning |
|---|---|
| Engine active | Off: entities only, nothing is sent to IU or triggered. On: sends times, days and durations to IU and runs every automation. |
| Notify entities | Entities called with `notify.send_message`, e.g. a Telegram bot. |
| Legacy notify services | Full service names, e.g. `notify.mobile_app_my_phone`. |
| Persistent notifications | Also show each message as a persistent notification. |
| Weather entity | Daily forecast with `precipitation` (mm) and `precipitation_probability` (%). Enables the rain skip. |
| Raining-now entity | Any entity telling that it rains right now. A scheduled run starting while it rains is cancelled. |
| Raining state | The state of that entity meaning rain (`on` for a binary sensor, `rain` for a weather condition…). |
| Skip at probability / …and at rain | The day is skipped when **both** today's probability and today's mm reach these values. |
| Forecast check time | When the daily check runs. Put it before your earliest program. |
| Suspension length | Hours the active controllers stay suspended after a rain skip. |
| Event log file, Rotate log above, Rotated copies | Plain text event log and its size-based rotation. |
| Dashboard URL, Dashboard title | Where the generated dashboard lives and its sidebar name. The URL must contain a dash. A dashboard already on that URL and not created by the integration is never overwritten: a repair issue asks for another URL. |

### Controller (Add controller / Reconfigure)

| Field | Meaning |
|---|---|
| Name | Shown in the dashboard and in notifications. |
| Id | Short slug in every entity id (`switch.iu_<id>_…`). Cannot change later; empty = from the name. |
| IU controller_id | `controller_id` in the IU configuration; empty = from the name. |
| Pump / master valve | Switch IU turns on while any zone of this controller waters. |
| Max zone run | Safety cap for one zone run (`HH:MM`). |
| Zones | One row per valve (see below). |
| Programs | One row per daily start, up to 9 (see below). |
| Cistern fill switches | Optional switches turned on before each program to fill a tank. |
| Fill lead / Fill duration | Optional, only with fill switches. Defaults for when the fill starts and how long it lasts (adjustable later from the dashboard). |
| Valve device connectivity | Optional `binary_sensor` that is `on` while the valve controller is online. Enables preflight. |
| Preflight wait | Default minutes before the start at which the device is checked and waited for. |

**Zone row**

| Field | Meaning |
|---|---|
| Zone id | 1–99, fixed. Changing it creates a new zone. |
| Name | E.g. *Lawn*. |
| Valve | Switch or valve opening this zone. |
| Smart Irrigation sensor | Optional. Its value becomes the zone duration before each run. |

**Program row**

| Field | Meaning |
|---|---|
| Program id | 1–9, fixed. |
| Name | E.g. *Morning*. |
| Default time | Initial start time. You change it later from the dashboard. |

## Entities

Each value is an entity with a stable id: `iu_<controller>_…`.

| Entity | Purpose |
|---|---|
| `switch.iu_<c>_system_enabled` | Controller on/off |
| `switch.iu_<c>_adjust_rain`, `_logging`, `_notifications`, `_preflight` | Per-controller features |
| `switch.iu_<c>_p<N>_enabled`, `_eco`, `_<month>` | Program on/off, eco, active months |
| `switch.iu_<c>_p<N>_z<Z>_enabled`, `_z<Z>_<weekday>` | Zone in the program, its weekdays |
| `number.iu_<c>_p<N>_z<Z>_duration` | Zone duration (min) |
| `time.iu_<c>_p<N>_time`, `select.iu_<c>_p<N>_time_type`, `number.iu_<c>_p<N>_offset` | Start: `fixed`, `sunrise` or `sunset` ± offset |
| `number.iu_<c>_p<N>_eco_cycles`, `_eco_soak` | Eco cycles and the soak between them (s, may be negative) |
| `number.iu_<c>_fill_lead_minutes`, `_fill_duration_minutes`, `_preflight_timeout_minutes`, `iu_si_adjust_lead_minutes` | Leads and durations |
| `sensor.iu_<c>_suspend_reason` | Why the controller is suspended: `none`, `rain`, `device_offline` |
| `sensor.iu_<controller name>_z<Z>_<zone>_programmato` / `_oggi` / `_ieri` / `_2gg_fa` | Next planned duration with Smart Irrigation details; watering time today, yesterday and 2 days ago |
| `sensor.precipitazioni_oggi`, `sensor.probabilita_pioggia_oggi`, `binary_sensor.iu_sta_piovendo` | Forecast and rain now |
| `button.iu_<c>_test`, `button.iu_regenerate_dashboard` | Test run, maintenance |
| `select.iu_dashboard_theme`, `select.iu_dashboard_mode` | Dashboard colours: `system`, `salvia`, `laguna`, `terracotta`; `auto`, `light`, `dark` |

## Languages

The interface follows the language of Home Assistant: English and Italian, English for any other
language. That covers entity names, the options of the selects, the setup forms, the notifications and
the generated dashboard. When the language of Home Assistant changes, the integration reloads and
regenerates the dashboard.

States are language-neutral codes (`fixed`, `sunrise`, `sunset`; `none`, `rain`, `device_offline`;
`next`, `history`, `smart`, `timeline`) and Home Assistant shows them translated. Automations must use
the codes. Before 0.3 these states were Italian labels (*Fisso*, *Pioggia*…): stored values are
converted on the first start, automations that compare them must be updated by hand.

To add a language, see `scripts/build_translations.py`.

## Actions

- `hydroflow_garden.regenerate_dashboard`
- `hydroflow_garden.get_iu_config`: returns the text of the IU file to paste (`yaml`) and the controllers
  that already run it (`in_sync`).
- `hydroflow_garden.rain_skip`: runs the rain check now. With `force: true` it suspends anyway, to test.

## Supported devices

HydroFlow Garden does not talk to hardware. It drives any `switch` or `valve` entity (ESPHome, Zigbee,
Wi-Fi relays, …) through Irrigation Unlimited, so every valve controller Home Assistant can switch works.
Optional inputs are a `weather` entity, a `binary_sensor` for the connectivity of the valve device, and
Smart Irrigation sensors.

## Use cases

- A garden with a pump, a rain tank and several valve zones, watered at sunrise with durations that
  follow the weather.
- A second controller for a greenhouse or a vegetable patch with its own pump, programs and start times.
- Skipping irrigation on rainy days and not wasting water when a valve controller is offline.
- Filling a cistern before the morning program without writing automations.

## Data updates

The integration does not poll any device (`iot_class: calculated`). Values live in the integration and
change when you edit an entity or the dashboard.

- With the engine on, a change to times, days, months, eco cycles or durations is sent to Irrigation
  Unlimited within about 5 seconds, and again after every restart and every IU reload.
- The forecast is read from the weather entity every 30 minutes. The rain skip runs once a day at the
  forecast check time.
- The device-offline check runs before each program, at the preflight wait you set.
- Smart Irrigation durations are copied before each program. After the run, the bucket is reset only if
  the zone delivered at least 90% of the plan.

## Examples

Get a message when a controller is suspended for rain:

```yaml
automation:
  - alias: "Garden suspended"
    triggers:
      - trigger: state
        entity_id: sensor.iu_garden_suspend_reason
        to: rain
    actions:
      - action: notify.mobile_app_my_phone
        data:
          message: "Irrigation suspended: rain forecast."
```

Test the rain skip without waiting for tomorrow:

```yaml
action: hydroflow_garden.rain_skip
data:
  force: true
```

## Known limitations

- Irrigation Unlimited must be configured from a file included in `configuration.yaml`. HydroFlow Garden
  never writes it: after adding, removing or renaming zones, programs or controllers you paste the new
  text yourself (a repair issue shows it).
- Up to 9 programs per controller and 99 zones per controller. The ids are fixed: changing a zone or
  program id creates a new one, with its own values and history.
- Only one HydroFlow Garden entry can exist.
- The generated dashboard needs `button-card`; a chart card is optional.
- Rain skip needs a `weather` entity with daily forecasts that include `precipitation` and
  `precipitation_probability`.
- Notifications, entity names and the dashboard exist in English and Italian only (English otherwise).

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Nothing reaches Irrigation Unlimited | **Engine active** is off. Turn it on in **Configure**. |
| A repair issue *Irrigation Unlimited file outdated* | The file IU runs does not match your controllers. Paste the text shown in the issue (or from `hydroflow_garden.get_iu_config`) into the included file and run *Irrigation Unlimited: Reload*. Until then no times, days or durations are sent to the listed controllers. |
| A repair issue *Cards missing for the irrigation dashboard* | Install the listed cards from HACS. Without `button-card` the dashboard does not render. |
| A repair issue *Dashboard URL already in use* | A dashboard you made already has that URL and is never overwritten. Choose another URL in **Configure**, or rename or delete that dashboard. |
| The action fails with *The engine is off* or *HydroFlow Garden is not loaded* | Turn the engine on, or check that the integration is loaded. |
| A run was cancelled | Read the event log file (see **Global settings**). The `sensor.iu_<c>_suspend_reason` entity shows `rain` or `device_offline`. |
| Zones do not water on the expected days | Check the zone switches `switch.iu_<c>_p<N>_z<Z>_<weekday>` and the program months. |

To report a problem, enable debug logging for `custom_components.hydroflow_garden` and open an issue at
<https://github.com/shakin89/ha-hydroflow-garden/issues>. The diagnostics download on the integration
page helps; notification targets are redacted.

## Removal

1. Settings → Devices & services → HydroFlow Garden → ⋮ → **Delete**.
2. The stored values of the integration are deleted and the generated dashboard is removed from the
   sidebar.
3. Remove the HydroFlow Garden block from the file included by `irrigation_unlimited:` and reload
   Irrigation Unlimited. The integration never wrote that file, so it does not touch it.
4. Optional: remove the repository from HACS.

## Migrating from YAML helpers

At first start each value takes the state of the `input_*` helper with the same object_id, if one
exists. A whole topology can also be imported once from `configuration.yaml`; remove the block after
the first start:

```yaml
hydroflow_garden:
  options:
    engine_enabled: false
  controllers:
    - id: garden
      name: Garden
      entity_id: switch.pump
      zones:
        - {id: 1, name: Lawn, entity_id: switch.valve_1, si_sensor: sensor.smart_irrigation_lawn}
        - {id: 2, name: Beds, entity_id: switch.valve_2}
      programs:
        - {id: 1, name: Morning, default_time: "06:00"}
      fill_switches: [switch.fill]
      availability_entity: binary_sensor.valves_status
  values:            # optional initial values by entity object_id
    iu_garden_p1_z1_mon: true
```

Design notes: [docs/CONTEXT.md](docs/CONTEXT.md).
