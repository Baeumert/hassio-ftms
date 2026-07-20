# Fitness Machine Service

[Home Assistant](https://www.home-assistant.io/) [HACS](https://hacs.xyz/) custom component for working with fitness equipment with a Bluetooth interface.

The component is based on the [pyftms](https://github.com/dudanov/pyftms) library, which complies with the [Bluetooth Fitness Machine Service v1.0 standard](https://www.bluetooth.com/specifications/specs/fitness-machine-service-1-0/).

Component capabilities:

1. Automatically detect Bluetooth fitness devices nearby, notifying the user about it;
2. Setup Wizard, which allows you to easily configure the device by determining its type and set of sensors in automatic or manual modes. The set of sensors can be changed.
3. Collects training data from fitness equipment and allows you to set training parameters specific to the type of equipment.

Supported fitness machines:

1. **Treadmill**
2. **Cross Trainer** (Elliptical Trainer)
3. **Rower** (Rowing Machine)
4. **Indoor Bike** (Spin Bike)

Device view example for `FitShow FS-BT-D2 Indoor bike` fitness machine:

![image](images/main.png)

## Installation

### HACS

Follow [this guide](https://hacs.xyz/docs/faq/custom_repositories/) to add this git repository as a custom HACS repository. Then install from HACS as normal.

### Manual Installation

Copy `custom_components/ftms` into your Home Assistant `$HA_HOME/config` directory, then restart Home Assistant.

## Cumulative Daily / Weekly / Monthly / Yearly / Lifetime Counters

Sensors like `distance_total`, `energy_total`, and `time_elapsed` are reported directly by the fitness machine over Bluetooth FTMS. Most machines reset these values to `0` themselves whenever the machine is powered off, so there is no built-in way to see e.g. "distance run this week" or "total lifetime distance" across multiple workouts.

Rather than patching this component, use Home Assistant's built-in **Utility Meter** helper. It automatically detects when a source sensor drops back to a lower value (a "reset"), carries the previously accumulated amount forward, and keeps summing correctly across resets — exactly the behavior normally used for periodically-billed energy/water meters, repurposed here to survive the machine's own power-off reset.

### Step-by-step: creating the helpers in the UI

Repeat these steps for each source sensor you want to track cumulatively (e.g. `sensor.<device>_distance_total`, `sensor.<device>_energy_total`, `sensor.<device>_time_elapsed`) and for each period you want (Today / Week / Month / Year / Lifetime):

1. Go to **Settings → Devices & Services → Helpers**.
2. Click **+ Create Helper** and select **Utility Meter**.
3. **Name**: give it a descriptive name, e.g. `Treadmill Distance Today`.
4. **Input sensor**: pick the FTMS source sensor, e.g. `sensor.treadmill_distance_total`.
5. **Meter reset cycle**: choose the period for this helper:
   - `daily` → resets every day (use for a "Today" counter)
   - `weekly` → resets every week (use for a "This week" counter)
   - `monthly` → resets every month
   - `yearly` → resets every year
   - `none` → **never resets** — use this one for a true lifetime/all-time total
6. Leave **Tariffs** empty and **Net consumption** off (not needed for this use case).
7. Click **Submit**. HA creates a new `sensor.*` entity, e.g. `sensor.treadmill_distance_today`.

Repeat once per source sensor × period combination. For the three commonly-reset sensors (distance, energy, time) with all five periods (Today/Week/Month/Year/Lifetime), that's 15 helpers total. A typical naming/config table:

| Source sensor | Cycle | Suggested helper name |
|---|---|---|
| `sensor.<device>_distance_total` | `daily` | `<Device> Distance Today` |
| `sensor.<device>_distance_total` | `weekly` | `<Device> Distance Week` |
| `sensor.<device>_distance_total` | `monthly` | `<Device> Distance Month` |
| `sensor.<device>_distance_total` | `yearly` | `<Device> Distance Year` |
| `sensor.<device>_distance_total` | `none` | `<Device> Distance Lifetime` |
| `sensor.<device>_energy_total` | `daily`/`weekly`/`monthly`/`yearly`/`none` | same pattern, `Energy …` |
| `sensor.<device>_time_elapsed` | `daily`/`weekly`/`monthly`/`yearly`/`none` | same pattern, `Time …` |

### YAML alternative

If you prefer configuring helpers in YAML instead of the UI, add something like this to `configuration.yaml` (requires a full HA restart, unlike the UI method which applies instantly):

```yaml
utility_meter:
  treadmill_distance_today:
    source: sensor.treadmill_distance_total
    cycle: daily
  treadmill_distance_week:
    source: sensor.treadmill_distance_total
    cycle: weekly
  treadmill_distance_month:
    source: sensor.treadmill_distance_total
    cycle: monthly
  treadmill_distance_year:
    source: sensor.treadmill_distance_total
    cycle: yearly
  treadmill_distance_lifetime:
    source: sensor.treadmill_distance_total
    cycle: none
  # repeat the same five entries for sensor.treadmill_energy_total
  # and sensor.treadmill_time_elapsed
```

### Matching the icon to the source sensor (optional)

The Utility Meter helper doesn't let you set an icon while creating it. To make the new counters visually match this component's own sensors, open each new `sensor.*` entity's settings after creation and set its icon manually, using the icon this component assigns to the matching source sensor in [`custom_components/ftms/icons.json`](custom_components/ftms/icons.json) — e.g. `mdi:map-marker-distance` for `distance_total`, `mdi:fire` for `energy_total`, `mdi:timer-play` for `time_elapsed`.

### Why not patch the component itself

The Utility Meter approach survives updates to this integration, requires no code changes or PR, and is just as visible/editable in the HA UI (Settings → Devices & Services → Helpers) as any other helper — no forking required.

## Disclaimer

Since there is a lot of different equipment that I do not own, and given the fact that not all manufacturers follow the FTMS standard strictly, some functions may not work correctly or not work at all.
Please create an [issue](https://github.com/dudanov/hassio-ftms/issues), and I will try to help solve the problem.

## Support

If you find the component useful and want to support me and my work, you can do this by sending me a donation in [TONs](https://ton.org/): `UQCji6LsYAYrJP-Rij7SPjJcL0wkblVDmIkoWVpvP2YydnlA`.
