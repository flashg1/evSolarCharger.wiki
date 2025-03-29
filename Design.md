
## evSolarCharger automation triggers

By design, there are only 2 triggers that can start this automation,

- On sunrise at specified elevation, or
- When you plug in the charger.

This will then switch on the charger once to begin the charging process. On sunset at specified elevation, or when it reaches the desired charge limit, it will then switch off the charger once to end the charging process.

To determine if the automation is running or not, you might want to add the following to your dashboard,

https://github.com/flashg1/evSolarCharger/wiki/User-guide#dashboard-ev-solar-charger-control

This automation should be controlled on the HA side only.  The Tesla side of things can have its own config, eg. schedule charging, etc, and may have different objectives. It is best to keep the 2 sides separate.

If it helps, here is a [link](https://github.com/flashg1/evSolarCharger/wiki/User-guide#how-to-create-a-button-in-ha-for-manually-starting-the-automation) on how to set up a button on HA to manually start the automation if required.
