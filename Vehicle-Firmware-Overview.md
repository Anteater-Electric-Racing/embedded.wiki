This document describes the source tree of the **vehicle firmware** (`fsae-vehicle-fw/src`) and explains the role of each subsystem. The firmware runs on the **Teensy 4.1** and implements low-level drivers, safety logic, and vehicle-specific control.

---

## Top-Level Files

* **`main.cpp`**
  Firmware entry point. Initializes peripherals, registers callbacks, and runs the main control loop.

* **`callbacks.cpp` / `callbacks.h`**
  Central location for interrupt and event callbacks. Bridges hardware events (e.g., CAN RX, ADC complete) to higher-level code.

---

## Subdirectories

### `peripherals/`

Low-level hardware drivers and board support.

* **`adc.cpp` / `adc.h`** — Analog-to-digital driver for brake pressure, pedal sensors, etc.
* **`can.cpp` / `can.h`** — CAN bus driver: message setup, transmit/receive, error handling.
* **`gpio.cpp` / `gpio.h`** — General purpose I/O setup and helpers.
* **`peripherals.cpp` / `peripherals.h`** — Aggregator for peripheral initialization and lifecycle.

---

### `utils/`

Common helpers and reusable components.

* **`setpoint_controller.h`** — Header for control logic that drives actuators to a desired setpoint (likely PID-based).
* **`utils.h`** — Miscellaneous math, filters, and convenience functions used across modules.

---

### `vehicle/`

Core vehicle-specific subsystems. Each file models a distinct component or safety function.

* **`apps.cpp` / `apps.h`** — Accelerator Pedal Position Sensor logic. Reads and validates pedal input, applies plausibility checks.
* **`bse.cpp` / `bse.h`** — Brake System Encoder logic. Ensures brake plausibility and redundancy checks.
* **`faults.cpp` / `faults.h`** — Fault manager. Defines and handles error states, propagating shutdown or limp-mode conditions.
* **`ifl100-36.cpp` / `ifl100-36.h`** — Interface to the IFL100-36 motor inverter. Implements CAN messaging and control commands.
* **`motor.cpp` / `motor.h`** — Higher-level motor controller abstraction. Generates torque requests, applies limits.
* **`rtm_button.cpp` / `rtm_button.h`** — Real-Time Mode / Reset-To-Manual button handling for driver input.
* **`telemetry.cpp` / `telemetry.h`** — Packages vehicle state and sensor data into CAN or serial telemetry frames.
* **`thermal.cpp` / `thermal.h`** — Thermal management logic. Monitors temperature sensors and enforces limits.

---

## Related Libraries

* **`lib/pid/`** — Standalone PID controller library (with its own `src/`). Likely used by `setpoint_controller.h` and control logic in `motor` or `apps`.

---

## Testing

* **`test/fault_testing/test_apps_fault.cpp`** — Unit test targeting accelerator pedal plausibility fault handling. Demonstrates the test harness.

---

## Summary

The firmware source is organized into three main domains:

* **Peripherals**: hardware drivers (ADC, CAN, GPIO).
* **Vehicle**: car-specific subsystems (APPS, BSE, motor, inverter, telemetry, safety).
* **Utilities**: generic helpers and controllers (PID, setpoint controller, math).