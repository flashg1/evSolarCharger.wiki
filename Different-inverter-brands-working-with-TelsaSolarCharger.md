Please let me know your inverter brand, model, the "Grid Power Net" sensor formula together with any special HA instructions so that I can update the FAQ to help others.

Please see this thread for more [info](https://github.com/flashg1/TeslaSolarCharger/issues/24).

## Definition for "Grid Power Net"
Charge from excess solar adjusting Tesla car charging current according to feedback loop value "Grid Power Net".  The "Grid Power Net" sensor expresses negative power in Watts when exporting to grid, and positive power when consuming from grid.

## /config/configuration.yaml
Place your "Grid Power Net" sensor in the template section of /config/configuration.yaml file.

## Examples

### Enphase Envoy-S Metered
```
    # Enphase Envoy-S Metered configured to update HA every 30 seconds.
    - sensor:
        name: Grid Power Net
        state_class: measurement
        icon: mdi:transmission-tower
        unit_of_measurement: W
        device_class: power
        state: >
            {{ states('sensor.envoy_[YourEnvoyId]_current_power_consumption')|int - states('sensor.envoy_[YourEnvoyId]_current_power_production')|int }}
```

## sensor.deye_inverter_sun12k_total_grid_power_2
I have a sensor from my inverter with the correct negative and positive values in W.


## grid sensor
I have a digital power meter and I can view the export/import via my P1 meter.  The sensor value is seen as string instead of int.

## Simelezer +

## SolarEdge Genesis Inverter
I'm using a Solar Inverter SolarEdge Genesis Inverter 10kW 1 Phase (SE10000H-AUL00BEU4) inverter, with this HACS addon in Home Assistant to talk to it locally via ModBus - https://github.com/WillCodeForCats/solaredge-modbus-multi seems to work pretty well.
