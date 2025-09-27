# System Architecture – Hardware Dataflow Graph

This document describes the high-level architecture of the **Anteater Electric Racing embedded system**. The goal is to clarify how hardware, firmware, and software modules exchange data across the car’s electronics.

---

## Overview

The system is built around a **distributed embedded architecture** that integrates sensors, microcontrollers, power systems, and a data logging/visualization stack.
Data moves from **vehicle sensors and controllers** → through a **CAN bus** → into a **Raspberry Pi telemetry system**, where it is logged, processed, and visualized.

---

## Dataflow

1. **Vehicle Sensors**

   * Brake sensors (pressure/force)
   * Linear potentiometers (suspension travel)
   * Pedal input sensors
   * IMU (via I²C)
   * GPS receiver (via UART)

2. **Teensy / Vehicle Firmware (`fsae-vehicle-fw`, `fsae-arduino`)**

   * Reads sensor values
   * Executes speed and control algorithms
   * Publishes sensor and control data to the **CAN bus**

3. **Power & Energy Systems**

   * Orion BMS (Battery Management System)
   * Elcon Charger
   * Both expose system state via **CAN bus**

4. **CAN Bus Backbone**

   * Shared communication channel between firmware, sensors, and higher-level controllers
   * Provides structured data packets for telemetry

5. **Raspberry Pi System (`fsae-raspi`)**

   * Collects CAN traffic
   * Runs the **Raspi Logger**, which:

     * Stores data into **InfluxDB** (time-series database)
     * Publishes real-time updates via **MQTT**

6. **Dashboard (`fsae-dashboard`)**

   * Subscribes to MQTT messages
   * Displays live vehicle telemetry to the driver and engineers

7. **Visualization & Analysis**

   * **Grafana** connects to InfluxDB for historical data
   * Also listens to MQTT for real-time telemetry
   * Provides a unified visualization platform for engineering analysis

---

## Summary

* **Sensors → Teensy firmware → CAN bus → Raspberry Pi logger → InfluxDB + MQTT → Dashboard & Grafana**
* The modular structure separates responsibilities between **embedded firmware, telemetry logging, and visualization**, ensuring maintainability and scalability as the racecar evolves.
