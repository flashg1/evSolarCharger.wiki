## GUI display examples

### Dashboard Tesla style power card

https://github.com/reptilex/tesla-style-solar-power-card

```
type: custom:tesla-style-solar-power-card
name: Power Usage
show_w_not_kw: 1

# 3 flows between bubbles
grid_to_house_entity: sensor.grid_power_import
generation_to_grid_entity: sensor.grid_power_export
generation_to_house_entity: sensor.solar_power_consumption

# optional appliances with consumption and extra values
appliance1_consumption_entity: sensor.charger_power
appliance1_extra_entity: sensor.battery

# optional 3 main bubble icons for clickable entities
grid_entity: sensor.main_power_net
house_entity: sensor.envoy_[YourEnvoyId]_current_power_consumption
# Watch this for car charge limit change
house_extra_entity: number.charge_limit
generation_entity: sensor.solar_power_production

```

### Dashboard EV solar charger control

The running instance count shows whether the automation is running or not.

```
type: entities
entities:
  - entity: automation.[YourEvName]_solar_charger_automation
  - type: attribute
    entity: automation.[YourEvName]_solar_charger_automation
    attribute: current
    name: Running instance count
  - type: attribute
    entity: automation.[YourEvName]_solar_charger_automation
    attribute: last_triggered
    name: Last triggered
  - entity: input_boolean.[YourEvName]_publish_car_charge_limit
  - entity: input_boolean.[YourEvName]_secondary_power_source
  - entity: input_number.[YourEvName]_charger_minimum_current
  - entity: input_number.[YourEvName]_power_offset
  - entity: input_boolean.[YourEvName]_stop_charging
  - entity: button.wake_up
  - entity: button.force_data_update
  - entity: device_tracker.location_tracker
  - entity: binary_sensor.charger
  - entity: binary_sensor.charging
  - entity: number.charging_amps
  - entity: sensor.range
  - entity: sensor.battery
  - entity: number.charge_limit
  - entity: sensor.time_charge_complete
  - entity: lock.charge_port_latch
```

### Dashboard EV charge limit 7 days schedule
```
type: entities
entities:
  - entity: input_boolean.[YourEvName]_set_daily_car_charge_limit
  - entity: input_boolean.[YourEvName]_adjust_charge_based_on_weather
  - entity: input_button.[YourEvName]_charge_limit_restore_defaults
  - entity: input_number.[YourEvName]_monday
  - entity: input_number.[YourEvName]_tuesday
  - entity: input_number.[YourEvName]_wednesday
  - entity: input_number.[YourEvName]_thursday
  - entity: input_number.[YourEvName]_friday
  - entity: input_number.[YourEvName]_saturday
  - entity: input_number.[YourEvName]_sunday
  - entity: input_button.[YourEvName]_charge_limit_save_defaults
title: [YourEvName] charge limit
show_header_toggle: false
```

#### Automation to save charge limit defaults
Create helper button and assign to automation, eg.
```
input_button.[YourEvName]_charge_limit_save_defaults
```

```
alias: [YourEvName] charge limit save defaults
description: Save [YourEvName] charge limit defaults on button press.
triggers:
  - trigger: state
    entity_id:
      - input_button.[YourEvName]_charge_limit_save_defaults
conditions: []
actions:
  - action: scene.create
    data:
      scene_id: [YourEvName]_charge_limit_defaults
      snapshot_entities:
        - input_number.[YourEvName]_monday
        - input_number.[YourEvName]_tuesday
        - input_number.[YourEvName]_wednesday
        - input_number.[YourEvName]_thursday
        - input_number.[YourEvName]_friday
        - input_number.[YourEvName]_saturday
        - input_number.[YourEvName]_sunday
mode: single
```

#### Automation to restore charge limit defaults
Create helper button and assign to automation, eg.
```
input_button.[YourEvName]_charge_limit_restore_defaults
```

```
alias: [YourEvName] charge limit restore defaults
description: Restore [YourEvName] charge limit defaults on button press.
triggers:
  - trigger: state
    entity_id:
      - input_button.[YourEvName]_charge_limit_restore_defaults
conditions: []
actions:
  - action: scene.turn_on
    target:
      entity_id: scene.[YourEvName]_charge_limit_defaults
    data: {}
mode: single
```


## Automation cannot be triggered

The Tesla triggers and conditions are slow to update unless car is polled often. Polling too often can drain the car battery. So might have to wait a minute or two for the conditions to refresh and the triggers to work. Please see below for possible work-arounds.

Work-arounds:

- Run the automation manually by selecting the automation and then select "Run Actions".
- Turn polling off, then on.
- Press the "Force data update" button before and after plugging in the charger.
- Create a button to manually start the automation.  See below.

Please see [this](https://github.com/alandtse/tesla/wiki/Polling-policy) for more info.


## How to create a button in HA for manually starting the automation?

Create the button, eg.
```
  - entity: input_button.[YourEvName]_start_solar_charger
```

Create automation for the button, eg.
```
alias: [YourEvName] start solar charger automation
description: Start [YourEvName] solar charger on button press.
triggers:
  - trigger: state
    entity_id:
      - input_button.[YourEvName]_start_solar_charger
conditions: []
actions:
  - action: automation.trigger
    metadata: {}
    data:
      skip_condition: true
    target:
      entity_id: automation.[YourEvName]_solar_charger_automation
mode: single
```
