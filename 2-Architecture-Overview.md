# 2. Architecture Overview

The **ISURLOG** firmware is designed with a two-layer architecture. This separation is fundamental for optimizing memory management, power consumption, and, most importantly, for allowing updates to the application logic without having to recompile and reflash the entire system binary.

## 2.1 Two-Layer Architecture

The datalogger's operation is conceptually divided into two parts:

### Layer 1: The Firmware Core (Binary)

This is the low-level part, compiled into C/C++ machine code with **ESP-IDF** (as detailed in the **1. Build Environment Setup**).

* **File:** `firmware.bin`
* **Content:** Contains the **MicroPython** kernel, the base operating system, low-level drivers for the ESP32 peripherals (SPI, I2C, UART), and the logic for ultra-low power control (Deep Sleep).
* **Purpose:** Acts as the Virtual Machine (VM) that enables the Python code to run. This binary is stable and only needs to be updated on the ESP32 if the MicroPython version or low-level hardware drivers are changed.

### Layer 2: The Application Logic (Python)

This is the high-level layer that contains all the datalogger's business logic. These are Python files that reside in the device's **filesystem** and execute on top of the MicroPython binary.

* **Location:** The `/app` folder of the repository (which translates to the root of the device's filesystem).
* **Content:** Includes the main script (`main.py`), sensor modules (`sensor_modbus.py`, `sensor_analog.py`), communication modules (LoRaWAN/NB-IoT), and configuration logic (reading parameters, alarm validation, etc.).
* **Purpose:** Allows for flexible updates to the functionality, reading logic, and communication with the **IsurDASH** backend, without the need for recompilation.

## 2.2 Startup Flow

When the **ISURLOG** powers on or wakes from Deep Sleep mode, it follows this execution flow:

1.  **Hardware Initialization:** The ESP32 hardware initializes.
2.  **Core Loading:** The `firmware.bin` (Layer 1) is loaded.
3.  **MicroPython Execution:** The MicroPython core takes control and checks its filesystem.
4.  **Application Execution:** The core executes the main script (`main.py`) from Layer 2. This is where the low-power logic, sensor reading, and logging cycle begin.

## 2.3 Developer Advantages

This architecture provides two key advantages:

| Advantage | Description |
| :--- | :--- |
| **Flexible Updates** | Most of your development work will focus on the Layer 2 (`/app`) files. You can test and deploy changes to the business logic using tools like Thonny or rshell, without going through the full ESP-IDF compilation process. |
| **Core Stability** | The main binary remains stable. Non-essential code modifications are confined to Layer 2, minimizing the risk of low-level errors or the need to reflash the ESP32's memory. |

---
