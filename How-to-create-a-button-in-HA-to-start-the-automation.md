

Create the button, eg.
```
  - entity: input_button.tesla23m3_start_solar_charger
```

Create automation for the button, eg.
```
alias: Tesla23m3 start solar charger automation
description: Start Tesla23m3 solar charger on button press.
triggers:
  - trigger: state
    entity_id:
      - input_button.tesla23m3_start_solar_charger
conditions: []
actions:
  - action: automation.trigger
    metadata: {}
    data:
      skip_condition: true
    target:
      entity_id: automation.tesla23m3_solar_charger_automation
mode: single
```
