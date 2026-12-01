# Architecture

## System boundary

The Qt Widgets desktop application selects valve parameters, sequences measurement points and plots returned data. USB serial connects it to the Arduino firmware. Firmware controls two grid DACs and two high-voltage channels and returns raw ADC readings. Conversion into engineering units is performed by the desktop app.

## Desktop responsibilities

| Source | Responsibility |
| --- | --- |
| `main.cpp` | QApplication and MainWindow entry point |
| `mainwindow.{h,cpp,ui}` | Port selection, preferences/templates, parameter parsing, chart and progress |
| `valvetesterdevice.{h,cpp}` | QSerialPort ownership, command queue, response timeout, framing and parsing |
| `sweeprunner.{h,cpp}` | Point sequencing, curve accumulation, completion and abort signals |
| `hw_scaling.h` | Inline ADC/DAC conversions and hardware constants |
| `measurement.h` | SweepSample, Sweep, Measurement value types |
| `devicetemplate.h`, `templatestore.*` | Template values, built-in defaults, JSON user overrides |
| `preferences.*`, `preferencesdialog.*` | Logging/test mode settings and editor |
| `loadtemplatedialog.*` | System/user template selection |

MainWindow parents the device and runner; the device parents its serial port and timer. SweepRunner retains a non-owning device pointer. Acquisition is asynchronous on the Qt event loop; no worker thread is introduced. MainWindow keeps the last completed measurement in memory and maintains chart series independently.

## Acquisition flow

1. MainWindow enumerates all serial ports and automatically connects when exactly one is available; it does not filter by device identity.
2. Port opening emits `connected` immediately. A two-second timer later queues I0, I1 and S4. There is no separate handshake-ready state.
3. Run parses current fields into SweepParams, validates the inner sweep range, clears the chart and starts SweepRunner if connected and idle.
4. SweepRunner queues grid/HT setup and M1. ValveTesterDevice permits one outstanding command and advances its queue on an accepted response or timeout.
5. A measurement signal appends a sample, updates live chart series, and advances the sweep. Firmware errors can skip a point.
6. Normal completion optionally queues M0 and immediately emits completion; this signal does not wait for discharge acknowledgement.

## Error/lifecycle gaps

Transport errors are displayed in the status bar. The runner does not subscribe to device error/disconnect signals; timeouts or malformed M1 payloads can leave it running without a next point. Abort clears only its running flag, without clearing pending commands or requesting M0. A late reply can therefore outlive an aborted run. Disconnect clears the device queue and writes M0 directly before closing, but does not wait for a reply. Delayed connection callbacks have no connection-generation identity.

These are current implementation limitations, not intended safety guarantees. Proposed changes belong in the roadmap.
