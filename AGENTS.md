# Valve Tester contributor instructions

This repository contains the Qt desktop application for the wider Valve Tester project: an Arduino Mega 2560 valve (vacuum tube) analyser controlled over USB serial. The executable is `ValveTester`; the README calls the application Valve Workbench.

## Read first

- `docs/design/README.md`: design index and scope.
- `docs/design/architecture.md`: responsibilities and ownership.
- `docs/design/protocol.md`: host/firmware contract and timing discrepancies.
- `docs/design/sweeps-and-data.md`: measurement semantics and persistence.
- `docs/design/firmware.md`: companion firmware structure and hardware configuration.
- `docs/design/roadmap.md`: proposed work, not approved implementation.

## Repository boundaries

Desktop sources are at the repository root. The companion firmware is a separate repository, `../ValveTesterFirmware`, with canonical code in `src/` and `include/`. Its `arduino_project/` includes exported and historical sketches; do not assume those are current. Read that repository's own instructions before changing it. Keep protocol changes coordinated between repositories and document compatibility explicitly.

## Build and validation

Requires CMake 3.19+ and Qt 6.5+ Core, Widgets, SerialPort and Charts. `CMakePresets.json` contains machine-specific Qt 6.11.1 paths and Visual Studio 18 2026 / MinGW generators.

```powershell
cmake --preset default
cmake --build build --config Debug
cmake --build build --config Release
cmake --install build --config Release --prefix ./out
```

Use a matching installed compiler/Qt kit; do not replace shared presets merely to suit a local machine. CMake generates the Qt deployment script used by install. Local `.vscode` tasks are ignored and are not a portable build contract. There is currently no automated test target or CTest registration. Report commands actually run and distinguish build validation, simulator checks and physical hardware validation. Documentation-only edits require link/content and diff checks, not hardware operation.

## Change conventions

- Preserve the existing QObject signal/slot architecture and Qt parent ownership. Keep serial framing in `ValveTesterDevice`, sweep sequencing in `SweepRunner`, conversion constants in `hw_scaling.h`, and presentation in `MainWindow`.
- Use engineering units (V, mA, W) in sweep/data objects; raw ADC/DAC counts belong at the device boundary. Grid UI ranges are positive bias magnitudes; recorded grid voltages are negative.
- Update `mainwindow.ui` for Designer layout changes; never edit generated `ui_mainwindow.h` or build products.
- Preserve template string fields and user-over-system precedence unless deliberately migrating the file format. Keep runtime preferences, logs and user templates out of source control.
- Read executable code before trusting comments. In particular `iaMax` is a display scale, not a current trip, and current firmware acknowledges M0 despite stale host comments.
- Add meaningful offline tests with behavioural changes where practical, especially protocol parsing, conversion, sweep bounds and failure handling. Do not claim tests exist today.
- Update relevant design documents when behaviour or protocol changes. Separate observations of current behaviour from proposed policy.

## Hardware interaction

Do not upload firmware, open a serial connection, or run physical sweeps as an incidental build check. Such actions can drive the high-voltage hardware and need explicit task scope. Firmware test modes still require a serial-connected Arduino and grid-setting commands still access I2C DACs; they are not a wholly isolated desktop simulator.

Abort currently stops host progression only; disconnect sends M0 and immediately closes without confirming discharge. Neither is evidence that the hardware is discharged. Do not silently alter firing, timing, calibration or protection thresholds as part of unrelated work. See the documented limitations before extending acquisition.
