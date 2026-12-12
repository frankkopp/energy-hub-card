# Energy Hub Card

A Home Assistant Lovelace card that shows your whole house as a hub with every load around it, and animated pulses
running along each wire at a speed that follows the power flowing.

![Preview](images/preview.png)

- Pylon for the grid, tall battery graphic (fill follows state of charge, purple shimmer while charging, outline glows
  green to red as discharge approaches the inverter limit)
- Grid-fed loads such as an EV charger sit above the pylon, fed from the grid rather than the battery
- Up to 19 loads in two rings around the house; outer connectors fork into two curves as the count grows
- Ring loads auto-hide when idle; each device keeps its colour; glow grows with power

## Install

### HACS / Home Assistant Marketplace (custom repository)
1. Open HACS (or the Marketplace, on 2026.11+) and add `https://github.com/jontntam-creator/energy-hub-card` as a
   **custom repository**, category **Dashboard**. (You may need to connect a GitHub account to add custom repositories.)
2. Install **Energy Hub Card** and reload the browser.

### Manual
Copy `energy-hub-card.js` to `/config/www/` and add a dashboard resource:
`/local/energy-hub-card.js` (type **JavaScript module**). Add `?v=2` etc. to the URL when you update it.

See [`example-dashboard.yaml`](example-dashboard.yaml) for a fuller, commented config.

## Example

```yaml
type: custom:energy-hub-card
title: House Consumption
grid: sensor.grid_power            # + import, - export (grid_invert: true to flip)
battery_charge: sensor.battery_charge_power
battery_discharge: sensor.battery_discharge_power
battery_soc: sensor.battery_soc
inverter_limit: 11000              # W
fuse_rating: 100                   # A
devices:
  - entity: sensor.car_charger_power
    source: grid                   # fed from the grid, shown above the pylon
    name: Car Charger
    icon: mdi:car
  - sensor.fridge_power
  - entity: sensor.heat_pump_power
    always_show: true
```

## Options

| Option | Default | Description |
|---|---|---|
| `grid` | required | Grid power sensor (W) |
| `grid_invert` | `false` | Set if your sensor is + for export |
| `grid_current` | | Grid amps sensor; otherwise amps = W / `grid_voltage` |
| `grid_voltage` | `230` | Number or voltage sensor |
| `battery_charge` / `battery_discharge` | | Power into / out of the battery (W) |
| `battery_soc` | | State of charge (%) |
| `battery` / `battery_invert` | | Single signed battery sensor fallback |
| `inverter_limit` | `11000` | W at which the battery outline is fully red (`battery_max_power` still works) |
| `fuse_rating` | `100` | Incoming fuse (A); pylon turns yellow/amber/red/purple at 30/60/75/85 % |
| `grid_bands` | | Explicit `[[amps, colour], ...]` overriding the fuse-based bands |
| `device_glow_max` | `2000` | W at which a device's glow is strongest |
| `devices` | `[]` | Entity ids or `{entity, name, icon, color, source: grid, always_show}` |
| `auto_discover` | `false` | Also show power-class sensors that are drawing power |
| `exclude` / `max_auto` | `[]` / `6` | Filters for auto discovery |
| `auto_hold` | `120` | Seconds a ring device stays after going idle |
| `hide_below` | `5` | W below which a wire is idle |
| `speed` / `pulse_spacing` | `1` / `26` | Pulse speed multiplier / spacing (px) |
| `colors` | | `grid`, `battery`, `charge_shimmer`, `battery_fill` |

Devices not marked `source: grid` or `always_show` hide automatically when idle.

## Licence
MIT
