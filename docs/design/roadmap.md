# Roadmap

Proposals following the 10 November 2026 source review. No implementation is authorised or implied by this list.

## 1. Make acquisition lifecycle explicit

- Introduce connecting/ready/running/stopping/discharging/fault states. Gate Run on completed handshake, not just an open port, and prevent overlapping sessions or mutable settings during a run.
- Define abort semantics across host and firmware: stop new points, cancel unsent commands, deal with an in-flight blocking command, request discharge and report confirmed completion or failure. Cover disconnect, USB loss and window close as well.
- Reconcile host deadlines with firmware's 30 s operations; propagate transport timeouts and malformed measurement replies to the runner. Avoid silent queue progression on errors that invalidate hardware setup.
- Match replies to the actual pending command before dispatching another; validate CSV shape, integer conversions and count ranges. Reject stale replies using session/operation identity where possible.
- Review firmware high-voltage transitions, decreasing target voltages, fault cleanup and communications-loss policy with the actual hardware. Bound parser input and consider cancellable/nonblocking charge/discharge. Establish explicit independent hardware protections rather than relying on post-measurement curve clipping.

## 2. Establish offline regression coverage

- Introduce a fake device/transport seam and Qt Test/CTest targets; retain a separate firmware-on-controller simulator check.
- Test DAC/HT round trips and clamping, current-range boundaries and sentinel handling.
- Test fragmented lines, malformed/late replies, setter failures, timeouts, reconnect and abort/restart.
- Test divisible/non-divisible sweep bounds, single-point curves, invalid outer axes, skipped points, power clipping, empty curves and both current channels.
- Treat the present 3*pMax clipping factor as a policy requiring review; specify per-channel limits and distinguish display scale from protection.

## 3. Preserve useful measurements

- Design a versioned measurement/session format with commanded and measured voltages on both channels, units, firmware/hardware identity, calibration metadata, and point failure/clipping status.
- Add load/save and CSV export, followed by annotated image/SVG export and comparison overlays if useful.
- Decide whether abort should retain a partial measurement and represent failed/skipped points explicitly.

## 4. Improve parameter and template handling

- Validate all finite numeric values, ranges and point counts before starting; report clamping rather than silently substituting an achievable bias. The built-in 300B template requests 80 V grid magnitude beyond the current approximately 67.6 V conversion range.
- Use one consistent bounded sweep plan for execution and progress.
- Round-trip transfer/fixed settings when saving templates. Define template versioning and validation; preserve user data on write failures with atomic replacement.
- Move runtime files to an appropriate writable user location with migration. Separate device/test enums from UI text and clarify channel 2 semantics in the data model.

## 5. Build and maintenance

- Add portable configure guidance or user presets alongside machine-specific presets; validate installation/deployment on a clean machine.
- Add CI for builds and offline tests. Keep generated Arduino exports reproducible and board configuration explicit.
- Once writable in its own workspace, add firmware-local AGENTS.md and link its canonical design documentation to this integration contract.

For each implementation, record the chosen policy and validation in the affected design document. Physical behaviour, pulse timing and calibration need separate bench validation; a successful desktop build does not establish them.
