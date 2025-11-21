# 5. Advanced NB-IoT Modem Guide

This guide is intended for developers who need to modify, compile, or flash custom applications onto the **nRF9160** modem (Actinius-SoM) used by the ISURLOG, replacing the default AT command application.

The ISURLOG uses the nRF9160 modem to establish NB-IoT communication via a UART port and **AT commands**. The default UART port configuration is:
* **TX:** GPIO2
* **RX:** GPIO4
* **Baudrate:** 115200 8N1

> **Reference:** The complete and official AT command reference for the nRF9160 modem can be found in the Nordic Semiconductor documentation: [https://docs.nordicsemi.com/bundle/ncs-latest/page/nrf/applications/serial_lte_modem/README.html](https://docs.nordicsemi.com/bundle/ncs-latest/page/nrf/applications/serial_lte_modem/README.html)

---

## 5.1 Advanced Energy Management: ESP32 - nRF9160 Pins

In addition to data communication via the UART port, the ESP32 and the nRF9160 modem are connected through two dedicated GPIO lines. These connections enable dynamic and efficient management of both processors' low-power modes, optimizing the autonomy of the **ISURLOG**.

The connection between the modules is as follows:

| Name | Pin ESP32 | Pin nRF9160 | Description |
| :--- | :--- | :--- | :--- |
| **ESP_WAK_UP** | GPIO34 (Input) | GPIO30 (Output) | Digital input used to wake up the ESP32 when the NB-IoT module is in eDRX mode and receives a data packet. |
| **NRF_WAKE_UP** | GPIO18 (Output) | GPIO31 (Input) | Digital output used to wake up the NB-IoT module from the ESP32 when the NB-IoT module is in sleep mode. |

This functionality is particularly useful when the nRF9160 modem operates in **eDRX (Extended Discontinuous Reception)** mode. The `ESP_WAKE_UP` signal enables the nRF9160 modem to activate the ESP32. Once awake, the ESP32 can communicate with the nRF9160 via UART to process the received data. This "wake-on-demand" capability significantly reduces the latency for receiving commands or configurations from the server.

---

## 5.2 SIM Selection and GPIO Control

The nRF9160 modem selects between the **eSIM** and the **Nano-SIM** based on the state of **GPIO12**. The ESP32 can control the state of GPIO12 via AT commands.

To configure GPIO12 as an output on the nRF9160:

`AT#XGPIOCFG=1,12`

To set GPIO12 high or low (to select the desired SIM, where 0 is low and 1 is high):

`AT#XGPIO=0,12,val` (where `val` is the desired value)

---

¿Qué te parece este contenido? ¿Te gustaría que continuemos con la sección de flasheo avanzado con J-Link?