# Serial protocol and scaling

Contract checked against desktop `valvetesterdevice.cpp`, `hw_scaling.h` and companion firmware `include/ValveTester.h`, `include/CommandParser.h`, `src/ValveTester.cpp` on 10 November 2026.

## Transport

115200 baud, 8 data bits, no parity, one stop bit, no flow control. Host writes Latin-1 text with LF; firmware accepts CR or LF terminators and ignores empty commands. Desktop buffers until LF and trims lines. There are no request IDs, checksums or protocol negotiation. I0/I1 report versions for display only.

| Command | Meaning | Success response |
| --- | --- | --- |
| I0 | Hardware identification | `OK: Info(0) = ...` |
| I1 | Firmware version (reviewed code: 2.0.0) | `OK: Info(1) = ...` |
| S0 n | Grid 1 DAC code, 0..4095 | `OK: Set(0) = n` |
| S1 n | Grid 2 DAC code, 0..4095 | `OK: Set(1) = n` |
| S2 n | HT1 target ADC count, 0..1023 | `OK: Set(2) = n` |
| S3 n | HT2 target ADC count, 0..1023 | `OK: Set(3) = n` |
| S4 n | Test mode: 0 hardware, 1 ECC83, 2 EL84 | `OK: Set(4) = n` |
| M0 | Discharge then reset both grid DACs; simulated modes bypass this | `OK: Mode(0)` |
| M1 | Charge/apply/measure, or simulated acquisition | `OK: Mode(1) ` followed by CSV |
| G0 | Read values without M1 acquisition sequence | `OK: Get(0) ` followed by CSV |
| M2 | Discharge only | `OK: Mode(2)` |
| M3 | Charge only | `OK: Mode(3)` |

The desktop exposes I0/I1, S0..S4, M0/M1; G0/M2/M3 are firmware capabilities only. Errors begin `ERR:`; setter errors also include the index/value. Firmware parser uppercases the command letter and uses sscanf; it is permissive about trailing text and has no bounds check on its 256-byte input buffer.

## Measurement CSV

Zero-based field order:

| Index | Value |
| --- | --- |
| 0, 1 | Grid 1 and grid 2 DAC codes |
| 2, 3 | Target HT1 and HT2 ADC counts |
| 4, 5 | Measured HT1 and HT2 ADC counts |
| 6, 7, 8 | Channel 1 current: low, mid, high sensitivity ADC counts |
| 9, 10, 11 | Channel 2 current: low, mid, high sensitivity ADC counts |

Desktop accepts at least nine fields, treats missing channel 2 as zero, and emits measured HT1 plus channel 1/2 currents in V and mA. It does not retain measured HT2 or returned target/grid codes. QString::toInt conversion success and count bounds are not checked. The second current is named `ig2Ma`, including when it represents the second triode's anode current.

## Conversion contract

- Grid voltage = `-code / 4095 * 4.096 * 16.5` V. The inverse clamps positive voltages to zero and excessive negative bias to about -67.6 V, rounding to the nearest count.
- HT voltage = `count * 4.096 / 1024 * (1410000 + 9400) / 9400` V, about 0.604 V/count. Inverse target conversion clamps to 0..1023.
- ADC reference is 4.096 V; current ADC has 1024 steps. Medium sense resistance is 100/3 ohms, low sense resistance 10/3 ohms, high sensitivity adds gain 4.
- Current selection uses high sensitivity if its count is below 1000, then medium below 1000, otherwise low. Resolution is approximately 0.030, 0.120 and 1.200 mA/count respectively.
- Firmware Nano high-sensitivity sentinel is 1023, so it falls through to another range. The implemented threshold is 1000 despite stale nearby comments.

These constants describe software scaling, not verified calibration or usable hardware ratings. Firmware simulator duplicates the conversions, so changes must be coordinated.

## Queue matching and timeout limitations

Desktop matches S replies by the `OK: Set(` prefix, I replies by `OK: Info(`, and M0/M1 by exact mode prefix. It does not match setter/info indices or values. Any ERR line releases the outstanding command. It dispatches the next queued command before parsing the current payload; error attribution subsequently consults the mutable last-command string. Late/unmatched M1 success lines can still emit measurementReady.

Host deadlines are 2 s for ordinary commands, 10 s for M1 and 5 s for M0. A timeout emits a generic error and dispatches the next command; it does not emit measurementFailed. Current firmware allows 30 s for each PWM charge/discharge operation. The host deadlines are therefore shorter than valid firmware operations. M0 is acknowledged in reviewed firmware; host comments claiming no reply and a guaranteed discharge wait are stale. A prompt acknowledgement also ends its timer immediately.

Do not treat port-open, sweep-complete, timeout or close as proof of a completed handshake or a discharged supply.
