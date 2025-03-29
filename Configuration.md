## Different inverter brands working with evSolarCharger

Please let me know your inverter brand, model, the "Grid Power Net" sensor formula together with any special HA instructions so that I can update the FAQ to help others.

Please see this thread for more [info](https://github.com/flashg1/TeslaSolarCharger/issues/24).

### Definition for "Main Power Net"
Charge from excess solar adjusting Tesla car charging current according to feedback loop value "Main Power Net".  The "Main Power Net" sensor expresses negative power in Watts when exporting to grid, and positive power when consuming from grid.

### Enphase Envoy-S Metered
Place your "Main Power Net" sensor in the template section of /config/configuration.yaml file.
```
    # Enphase Envoy-S Metered configured to update HA every 30 seconds.
    - sensor:
        name: Main Power Net
        state_class: measurement
        icon: mdi:transmission-tower
        unit_of_measurement: W
        device_class: power
        state: >
            {{ states('sensor.envoy_[YourEnvoyId]_current_power_consumption')|int - states('sensor.envoy_[YourEnvoyId]_current_power_production')|int }}
```

### sensor.deye_inverter_sun12k_total_grid_power_2
I have a sensor from my inverter with the correct negative and positive values in W.


### grid sensor
I have a digital power meter and I can view the export/import via my P1 meter.  The sensor value is seen as string instead of int.

### Simelezer +

### SolarEdge Genesis Inverter
I'm using a Solar Inverter SolarEdge Genesis Inverter 10kW 1 Phase (SE10000H-AUL00BEU4) inverter, with this HACS addon in Home Assistant to talk to it locally via ModBus - https://github.com/WillCodeForCats/solaredge-modbus-multi seems to work pretty well.


## How to set up home location in HA?
Home location must be defined in HA in order for HA to detect Tesla is at home.
Settings > System > General > Edit location


## Daily car charge limit settings

- If set daily car charge limit is toggled off, charge limit will be set according to the Tesla app.
- If set daily car charge limit is toggled on and charge car based on weather is disabled, charge limit will be set according to the limit configured for the day.
- If set daily car charge limit is toggled on and charge car based on weather is enabled, charge limit will be adjusted to the highest limit set within the rainy forecast period taking into account the car charge limit on bad weather setting.
- If charge car based on weather is enabled, daily car charge limit and weather provider settings must be configured.


## Charge mutiple EVs at the same time based on power allocation weighting for each car

Note: This is theoretical only since I don't have 2 EVs to test this, but happy for any feedback.  To ensure power is allocated according to weighting, the "Main power net" update cycle should be the same as the script looping cycle, ie. 1 minute.

- Create power allocation weighting for each car.  For example, to create for car1,
```
Settings > Devices & services > Helpers > Create helper > Number >
Name: Car1 power allocation weight
Minimum value: 1
Maximum value: 10
```
- Create power allocation sensor for each car.  For example, to create power allocation sensor for car1 assuming we have car1 and car2,
```
Settings > Devices & services > Helpers > Create helper > Template > Template a sensor >
Name: Car1 power allocation
State template: {{ states('sensor.main_power_net')|int * states('input_number.car1_power_allocation_weight')|int / (state_attr('automation.car1_solar_charger_automation', 'current') * states('input_number.car1_power_allocation_weight')|int + state_attr('automation.car2_solar_charger_automation', 'current') * states('input_number.car2_power_allocation_weight')|int) }}
Unit of measurement: W
Device class: Power
State class: Measurement
```
- Use the power allocation sensors defined above as input to "Main power net" in each car's Blueprint.


