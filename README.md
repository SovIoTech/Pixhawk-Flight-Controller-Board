# Pixhawk Flight Controller Board

A custom Pixhawk compatible flight controller board. STM32H7 at the same bus assignments the Pixhawk reference firmware uses, redundant IMU stack on an isolated ground island, barometer with a vent slot, GPS and telemetry on the standard ports, PWM motor outputs sized for the client airframe motor count.

Read `CASE_STUDY.pdf` first for the engineering write up.

## What it solves

The project sits in drone and UAV electronics. A team building a custom airframe wants a flight controller they can trust under their own software stack and their own enclosure. The stock Pixhawk boards work, but the connector layout, the form factor and the peripheral set never quite match a custom airframe, and the moment the team wants to add a sensor or move a port the off the shelf board fights the integration. The team flight firmware was already validated against the Pixhawk reference, so the rule for this board was peripheral map compatibility with the reference, so the firmware boots without source changes, IMU island isolated from the motor return currents, so the calibration holds under motor load, barometer vented in the case, so a sealed unit does not turn the altitude estimate into a cabin temperature reading, and connector layout that fits the airframe harness the team had already tooled.

## Files

| File | What it is |
|---|---|
| `SCH_Schematic1_2026-06-17.pdf` | Schematic. |
| `PCB_PCB1_2026-06-17.pdf` | PCB artwork. |
| `Visuals/` | Renders and screenshots used in the case study. |

## Stack

STM32H7 Cortex M7, redundant IMU stack on the SPI bus, barometer on the I2C bus with a vent slot in the case, GPS over the canonical UART, telemetry radio over a second UART, RC receiver on the canonical pins, PWM motor outputs on the timer channels the Pixhawk firmware drives, EasyEDA Pro for schematic and PCB, four layer stackup with a star ground tie for the IMU island.
