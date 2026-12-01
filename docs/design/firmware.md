# Companion firmware and hardware

Reviewed locally in `../ValveTesterFirmware`; this is a separate repository outside this desktop workspace's writable scope. This document records integration knowledge, not changes to that repository or a verified hardware specification.

## Canonical sources

| Path in firmware repository | Role |
| --- | --- |
| platformio.ini | Arduino/atmelavr environments for Mega 2560 and two Nano variants |
| src/main.cpp | Serial 115200, external ADC reference, tester construction and input loop |
| include/Hardware.h | Pin mappings, HARDWARE_TYPE and ORIGINAL_CHARGE_MODE switches |
| include/CommandParser.h | Character buffering and I/M/G/S command dispatch |
| include/ValveTester.h | Command indices, target/measured state and operation interface |
| src/ValveTester.cpp | DAC writes, acquisition, charge/discharge, simulators and replies |
| make_arduino_project.ps1 / .py | Arduino IDE export helpers |
| arduino_project/ | Exported project plus historical sketch; not the primary source tree |

The selected header configuration is `HARDWARE_TYPE MEGA2560` and `ORIGINAL_CHARGE_MODE 0` (PWM path). Merely choosing a Nano PlatformIO environment does not change that macro. The implementation includes `hardware.h` while the file is `Hardware.h`, a portability concern on case-sensitive filesystems.

## Mega pin mapping

| Function | Channel 1 | Channel 2 |
| --- | --- | --- |
| Charge MOSFET | 6 | 4 |
| Discharge MOSFET | 5 | 3 |
| Apply HT / fire | 14 | 15 |
| HT sense | A8 | A9 |
| Current high sensitivity | A4 | A7 |
| Current mid sensitivity | A3 | A5 |
| Current low sensitivity | A2 | A6 |

MCP4725 grid DAC addresses are 0x60 and 0x61. Wire begins with address 0x0A. ADC conversion assumes external 4.096 V. For Nano, high-sensitivity currents return sentinel 1023; the alternative mapping also shares A6/A7 between HT and current inputs and needs hardware-specific review before use. The intended project hardware here is Mega 2560.

## Physical acquisition

Construction configures charge, discharge and fire outputs LOW. S0/S1 immediately write their DAC via I2C; S2/S3 store HT targets. M1 charges both channels, raises both fire outputs, waits 10 microseconds, reads HT/current ADCs sequentially and lowers fire outputs. The 10 microseconds is a pre-read settling delay, not the whole fire pulse duration.

PWM charge/discharge uses software-generated 2000 microsecond periods with independent channel on-times. Constants target a 2.5 W average resistor limit with the code's assumed 1 kohm resistance; full drive is selected for voltage differences up to 82 ADC counts. Both operations time out after 30 s; discharge completes when both voltage readings are at most 5 counts. These are implementation parameters, not independently measured guarantees.

Charging only raises voltage until readings meet/exceed targets. It does not actively reduce a capacitor voltage above a newly lowered target. The legacy ORIGINAL_CHARGE_MODE path has blocking loops without the PWM path's deadline. Firmware processes serial input synchronously; charge/discharge blocks processing of new commands, including a later M0. No independent communications-loss watchdog is implemented in the reviewed sources.

M0 in normal mode discharges and then applies zero to both grid DACs; target HT values remain stored. Its success reply follows these operations. Closing the desktop port cannot establish that the operation finished.

## Firmware test modes

S4=1 computes an ECC83 Cohen-Helie triode model, with channel 2 using mu 98 rather than 100. S4=2 computes EL84 anode and screen currents with the simple pentode model. M1 simulates a delay based on the maximum HT target and returns quantized ADC counts. M0/M2 return success without discharge in these modes; S0/S1 still perform physical I2C writes, and M3 still calls real chargeHT. This is firmware-assisted simulation requiring a connected controller, not a fully isolated simulator.

## Build reference

From the firmware repository with PlatformIO installed:

```powershell
pio run -e megaatmega2560
```

This command builds only. Uploading is a separate hardware action. No firmware build, upload or physical test was performed for this documentation task. Review the header configuration before selecting another board or exporting sketches.
