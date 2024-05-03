## Uplinks
* Change downlink period
    * By making this a large value, this meets the requirement to stop downlinking completely
* No-op

## Downlinks
* ChipSats shall not downlink at the same time. One ChipSat will have an initial delay to make the ChipSats offset.
* ChipSats shall stop downlinking if they have not received an uplink in over 24 hours. This requirement is met by using an alive time counter which is NOT stored in EEPROM. If alive time exceeds 24 hours, downlinking is disabled.
* Downlinks are always the same length. If a sensor fails, those sensor values are 0.

## T&C Overview

![Radio State Diagram](https://github.com/Alpha-CubeSat/oop-chipsat-code/assets/21164787/d78458df-9aa8-4032-8435-120c96587b6f)
![GPS State Diagram](https://github.com/Alpha-CubeSat/oop-chipsat-code/assets/21164787/83a5ed83-5042-4c85-a569-d1f7b3375b91)
