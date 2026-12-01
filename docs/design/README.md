# Design documentation

Source review: 10 November 2026. Desktop baseline: commit `34ff78d` before these documentation changes. Companion firmware was read from the neighbouring local checkout; its Git metadata was inaccessible, so no firmware revision is asserted.

| Document | Contents |
| --- | --- |
| [Architecture](architecture.md) | Desktop layers, ownership and event flow |
| [Protocol](protocol.md) | Serial commands, response layout, units and failure handling |
| [Sweeps and data](sweeps-and-data.md) | Sweep ordering, plotting, templates and preferences |
| [Firmware](firmware.md) | Mega configuration, acquisition and source boundaries |
| [Roadmap](roadmap.md) | Prioritised suggestions and validation needs |

These describe implemented code, including limitations. The roadmap is a proposal. This documentation lives in the desktop repository; the firmware is separately versioned. No physical hardware behaviour was verified during this review.
