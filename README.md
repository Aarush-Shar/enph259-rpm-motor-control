# ENPH 259: RPM Motor Control

Aarush Sharma's RPM motor-control project for ENPH 259, based on Experiment 7.

The circuit measures motor rotation with an optical sensor, counts pulses, stores the count in an 8-bit register, and converts it to an analog voltage with an R-2R DAC. An error amplifier compares the measured signal with a speed setpoint and drives the motor through a power transistor.

## Project files

- [Current project report](docs/report/RPM%20Motor%20Control.pdf): supplied work in progress.
- [Lab 7 reference](docs/reference/Lab7_servo_2026.pdf): supplied course handout, retained separately from the project report.
- `data/`: future measurement tables and instrument exports.
- `hardware/`: future circuit drawings and hardware design files.

## Status

The supplied report documents latch/reset generation, counter and register tests, R-2R DAC and buffer tests, and error-amplifier testing. Motor sensing, motor drive, and full closed-loop operation are not documented as completed in this version.

The PDFs are preserved as supplied. Technical statements and wiring descriptions in the work-in-progress report have not been independently validated.

## Updating the project

Keep the current report in `docs/report/`. Add editable notebook/report source files there when available. Store measurement data in `data/` and circuit files in `hardware/`, then commit related changes together with a short description of what changed.

## Attribution

The reference handout is ENPH 259 Experiment 7, Final Project: RPM Motor Control, Prof. David Jones, dated August 30, 2026. It remains course material by its original author. No open-source license is assigned to the supplied documents.
