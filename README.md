<div align="center">

# ⚡ Industry 4.0 TinyML Testbench Simulator

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0F766E?style=for-the-badge)](https://tomota113.github.io/simulateur-banc-industriel/)
[![Hardware Companion](https://img.shields.io/badge/Hardware%20Firmware-ESP32%20TinyML-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](https://github.com/Tomota113/esp32-predictive-maintenance)

**Interactive browser-based testbench dashboard for TinyML predictive maintenance simulation, fault injection, and Finite State Machine (FSM) safety monitoring.**

</div>

---

## 🌐 Live Interactive Demo

👉 **[Open the Simulator Dashboard](https://tomota113.github.io/simulateur-banc-industriel/)**

## ✨ Capabilities

- **Live Telemetry & Acoustic Simulation**: Simulates turbine motor health state (`STATE_NORMAL`, `STATE_WARNING`, `STATE_ALARM`) with interactive acoustic buzzer & fan speed feedback.
- **Fault Injection & Emergency Cutoff**: Trigger vibration or thermal anomalies, test emergency motor stops, and practice safety FSM re-arming (`triggerRearm`).
- **Multi-Tab Engineering Views**: Live monitoring (`Live`), testbench controls (`Bench`), and hardware wiring overview (`Wiring`).

## 🔗 Companion Firmware & MLOps Pipeline

This simulator pairs with **[`esp32-predictive-maintenance`](https://github.com/Tomota113/esp32-predictive-maintenance)**, which implements the real embedded C++17 DSP + 64-pt FFT + zero-heap Random Forest TinyML firmware on ESP32 and automated Python 3 MLOps model generation.
