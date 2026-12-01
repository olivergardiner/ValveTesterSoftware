# Sweeps, plotting and persistence

## Sweep semantics

The UI offers Anode Characteristic for Triode, Double Triode and Pentode. Transfer Characteristic is offered only for Pentode, although SweepRunner contains branches for other device types. Device/test identities are currently case-sensitive display strings.

| Test | Outer loop / curve | Inner loop / point | Setup |
| --- | --- | --- | --- |
| Anode | Grid 1 bias magnitude increasing from vgStart | Va increasing from vaStart | S0 each curve; S2 each point |
| Pentode transfer | Screen voltage increasing from vg2Start | Grid 1 magnitude decreasing from vgStop | Fixed Va via S2 and screen via S3 each curve; S0 each point |

Anode pentode sweeps hold S3 at fixed screen voltage. Double-triode anode sweeps set both grid DACs identically and make HT2 track HT1. Other anode branches also set grid DAC 2, but a single-triode run does not explicitly reset HT2. Each point ends with M1 and waits for a measurement signal.

Grid UI inputs are positive magnitudes; commands convert their negation into DAC counts and samples store negative grid voltages. Transfer runs move from most negative bias toward higher current. Counts use rounded span/step plus one. Successful anode progression instead checks the next voltage against the stop, so non-divisible spans can disagree with progress estimates; transfer counts may overshoot the requested bias range. The UI validates only the inner axis, not all fields or outer-loop ranges.

## Results and clipping

SweepSample stores measured Va, commanded Vg1, Ia and channel 2 current (V/mA). Sweep groups samples with Vg1/Vg2 labels. Measurement groups curves with device name/type, test type and timestamp. Results are in memory only; no measurement import/export or session persistence is implemented.

The runner appends/emits a sample before checking power. If `Va * Ia / 1000 > 3 * pMax` with pMax positive, it retains that sample and partial curve and proceeds to the next outer-loop value. This is post-measurement curve clipping, not pre-emptive hardware protection. `iaMax` controls chart scaling only despite an outdated SweepParams comment; no current limit or second-channel/screen power check is implemented. The factor of three is existing code policy, not independently validated by this review.

An M1 ERR normally skips a point; a curve can be empty if every point failed. Completion is still emitted and Measurement::isEmpty tests only whether the curve list is empty. Abort emits no partial Measurement; already plotted points remain visible.

## Chart presentation

MainWindow plots Ia as solid blue and channel 2 as dashed red, with checkbox visibility. Labels depend on Vg1 for anode curves and Vg2 for transfer curves; the legend is hidden. Both series are populated even when hidden. Channel 2 is labelled as second-triode current for Double Triode and screen current for Pentode. X uses measured Va or commanded Vg1. A new run removes existing series and creates new axes. Last completed data is separate from the live chart.

## Preferences and templates

All runtime files are beside the executable, using QCoreApplication::applicationDirPath():

| File | Format and behaviour |
| --- | --- |
| ValveTester.json | JSON object: enableLogging boolean (default false), testMode integer (default 0) |
| templates.json | Object mapping template names to objects of string-valued fields; user entries only |
| ValveTester.log | Appended TX/RX lines with time-of-day and optional session start |

Preferences load creates defaults if the file cannot be opened. TemplateStore starts with compiled defaults (ECC81/82/83 and US aliases, 300B, 2A3, EL34, EL84, 6L6, KT88, EF86); user entries override system names. Names are uppercased by the save UI, but load does not normalise arbitrary JSON keys. There is no schema version, strict validation, atomic write or comprehensive write-error reporting. Executable-adjacent storage may be unwritable in installed locations.

Template fields mirror DeviceTemplate: deviceType/testType, anodeStart/Stop/Step, vaFixed, gridStart/Stop/Step, gridStepTransfer, screenStart/Fixed/Stop/Step, iaMax, iaMaxTransfer and pMax. Values stay strings to populate line edits. Transfer loading falls back from vaFixed to anodeStart, gridStepTransfer to gridStep and iaMaxTransfer to iaMax. Anode screen loading falls back from screenFixed to screenStart.

The save UI currently captures the shared visible fields only, omitting vaFixed, screenFixed, gridStepTransfer and iaMaxTransfer even though TemplateStore can serialize them. Saving therefore does not fully round-trip every template setting. Switching test/device type reapplies the active template and can overwrite unsaved field edits.
