# 6. Advanced LoRaWAN Modem Guide

This guide is intended for developers who need to modify, compile, or flash custom applications onto the **RAK3172** modem used by the ISURLOG, replacing the default AT command application.

## 6.1 Firmware Architecture (RUI3 Framework)

When developing for the RAK3172, the software environment relies on the **RUI3 (RAKwireless Unified Interface V3)** platform. It is important to understand how the module can be utilized:

1. **Default AT Command Firmware:** The module comes pre-flashed with the standard RUI3 AT command firmware. In this ecosystem, the RAK3172 acts as a standard communication peripheral controlled completely by the ESP32 via serial interface queries. 
2. **Custom Application Firmware (Arduino API):** RUI3 allows developers to compile and run standalone custom C++/Arduino applications directly inside the RAK3172’s internal STM32WLE55 microcontroller. This layer can bypass the external controller for specific tasks or fully customize how the radio stack behaves.

---

## 6.2 Prerequisites and SDK Installation

To develop, modify, or compile custom application firmware for the RAK3172 using the RUI3 framework, you must configure a compatible development environment.

### Supported IDEs
The RAK3172 RUI3 core natively supports development via the **Arduino IDE** or Visual Studio Code (with PlatformIO extension).
* **Setup and Installation:** To install the necessary RAKwireless Board Support Package (BSP) in your development environment, follow the official instructions: [https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rui3/supported-ide](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rui3/supported-ide)

### RUI3 Arduino API Reference
When compiling custom firmware to run natively on the module, developers can leverage the unified Arduino API provided by RAKwireless to manage LoRaWAN parameters, internal hardware, and peripherals: [https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rui3/arduino-api](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rui3/arduino-api)

### Required Flashing Hardware

To physically load new firmware onto the RAK3172 modem, specialized hardware is required:

* **Programmer:** A **UART TTL to USB** programmer.

---
## 6.3 UART Communication and AT Commands

The ISURLOG uses the RAK3172 module to establish LoRaWAN communication via a hardware UART port (`UART1`) using **AT commands**. The default serial configuration between the ESP32 and the RAK3172 is:

* **TX:** GPIO2
* **RX:** GPIO4
* **Baudrate:** 115200 8N1

> **Reference:** The complete and official RUI3 AT Command Manual for managing network joining (OTAA/ABP), keys (DevEUI, AppEUI, AppKey), and data transmission configurations can be found here: [https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rui3/at-command-manual/](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rui3/at-command-manual/)

---
## 6.4 Advanced Energy Management:

The RAK3172 is highly optimized for ultra-low power consumption. When the system is in an idle state between datalogging intervals, the ESP32 can transition the LoRaWAN module into its lowest consumption state via software commands:

* **Sleep Command:** Sending the `AT+SLEEP` command puts the module into low-power sleep mode (dropping current consumption down to microamps).
* **Wake-Up Routine:** The RAK3172 can be automatically awakened from sleep mode by detecting falling edges/activity on the UART RX line. Sending a dummy character sequence from the ESP32's TX line wakes up the module, making it instantly ready to receive subsequent operational AT commands.

The connection between the modules is as follows:

| Name | Pin ESP32 | Pin nRF9160 | Description |
| :--- | :--- | :--- | :--- |
| **ESP_WAKE_UP** | GPIO35 (Input) | GPIO30 (Output) | Digital input used to wake up the ESP32 when the NB-IoT module is in eDRX mode and receives a data packet. |
| **NRF_WAKE_UP** | GPIO26 (Output) | GPIO31 (Input) | Digital output used to wake up the NB-IoT module from the ESP32 when the NB-IoT module is in sleep mode. |

This functionality is particularly useful when the nRF9160 modem operates in **eDRX (Extended Discontinuous Reception)** mode. The `ESP_WAKE_UP` signal enables the nRF9160 modem to activate the ESP32. Once awake, the ESP32 can communicate with the nRF9160 via UART to process the received data. This "wake-on-demand" capability significantly reduces the latency for receiving commands or configurations from the server.

---
## 5.5 SIM Selection and GPIO Control

The nRF9160 modem selects between the **eSIM** and the **Nano-SIM** based on the state of **GPIO12**. The ESP32 can control the state of GPIO12 via AT commands.

**1. Configure GPIO12 as Output:**

`AT#XGPIOCFG=1,12`

**2. Set GPIO12 High/Low (Select SIM):**

`AT#XGPIO=0,12,val` (where `val` is the desired value, 0 for low and 1 for high).

## 5.6 Flashing Hardware Requirements and Connection

To physically load new firmware onto the nRF9160 modem, specialized hardware is required:

* **Programmer:** A **Segger J-Link** programmer.
* **Connection Method:** A **Tag-Connect** cable or equivalent connector compatible with the nRF9160's JTAG port.

### Physical Connection

The programming sequence involves connecting the **J-Link** programmer to your PC via USB. You then connect the programmer to the **JTAG port** on the ISURLOG PCB using the Tag-Connect cable.

The JTAG port on the ISURLOG PCB (which is the programming port for the nRF9160 modem) is located as shown below:

<img width="502" alt="image" src="https://github.com/user-attachments/assets/12ba796c-9691-455b-8f95-383479577900" />


