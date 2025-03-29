
## Which inverter brands are you using with TelsaSolarCharger?
Check out this [page](https://github.com/flashg1/evSolarCharger/wiki/Different-inverter-brands-working-with-evSolarCharger).

## How to migrate from TeslaSolarCharger to evSolarCharger?
Please see this [page](https://github.com/flashg1/evSolarCharger/wiki/How-to-migrate-from-TeslaSolarCharger-to-evSolarCharger).

## How to set up home location in HA?
Home location must be defined in HA in order for HA to detect Tesla is at home.
Settings > System > General > Edit location

## How to debug the automation if something is not right?
See [this](https://github.com/flashg1/evSolarCharger/wiki/How-to-debug-the-automation-if-something-is-not-right).

## How to workaround limits with number of Tesla API calls?
See suggestion from this [thread](https://github.com/flashg1/TeslaSolarCharger/issues/22#issuecomment-2475996057).
See [note](https://github.com/pkuehnel/TeslaSolarCharger#install-and-setup-ble-api) from pkuehnel on Bluetooth device placement.  Try [evSolarCharger](https://github.com/flashg1/evSolarCharger), select "Tesla BLE MQTT API" and set "Wait status update" to 25 seconds.

## Interesting discussion from PVi1 on 3 phase charger voltage.
See this [thread](https://github.com/flashg1/TeslaSolarCharger/issues/18).

## How to guarantee car has minimum charge current when there is not enough solar electricity?
Use grid electricity by setting the charger minimum current above zero.  Do not confuse power offset with charger minimum current setting.  Power offset sets the maximum power from secondary power source (grid/battery) that can be used to charge car but is shared among all appliances of which the car charger has the lowest priority.

## How to change Enphase update frequency?
See [this](https://www.home-assistant.io/integrations/enphase_envoy#data-polling-interval).

## What does the home battery config do in the Blueprint?
It currently does nothing, so please leave it set to default in the config.  It is just a placeholder for future enhancement.

## evSolarCharger exits with charger not ready when using "Tesla BLE MQTT API".
Set "Wait status update" to 25 seconds if using "Tesla BLE MQTT API".

## evSolarCharger automation triggers
See [this](https://github.com/flashg1/evSolarCharger/wiki/evSolarCharger-automation-triggers)

## How to create a button in HA to start the automation?
See [this](https://github.com/flashg1/evSolarCharger/wiki/How-to-create-a-button-in-HA-to-start-the-automation).

## [Sites](https://github.com/flashg1/evSolarCharger/wiki/Sites-of-interest) of interest.


