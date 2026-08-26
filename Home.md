# ISURLOG: Industrial IoT Datalogger (Open Source)

> 🚀 **This wiki has moved and is now archived.**
>
> The current, up-to-date documentation lives at **[ISURLOG Docs](https://isurki-tecnica.github.io/isurlog-firmware/)** — hardware, firmware, data integration, power consumption & battery life (including an interactive calculator), and troubleshooting, all in one place. This wiki is kept as a frozen snapshot and is no longer updated.

The ISURLOG datalogger is a highly versatile **ESP32-based** device that integrates multiple functionalities for data acquisition and logging in diverse environments. It is a complete and efficient solution for monitoring industrial signals (4-20mA, Modbus RS485, PT100) with advanced connectivity (NB-IoT/LoRaWAN, Wi-Fi, and Bluetooth).
This datalogger runs on an **optimized MicroPython firmware** for low power consumption ($20\mu A$ in sleep mode), making it ideal for battery-powered applications.

<img width="884" height="780" alt="image" src="images/home-pcb-photo.png" />

## 🧭 Audience Selector: Where to Begin

| 🛠️ **OPERATION & HARDWARE (End User / Installer)** | 💻 **CODE & FIRMWARE (Developer / Contributor)** | ☁️ **DATA INTEGRATION & APIs (System Integrator / Backend)** |
| :--- | :--- | :--- |
| **I just received the ISURLOG:** This section contains the official documentation for physical installation, sensor setup (4-20mA, Modbus), field diagnostics, and usage of the cloud platform, **IsurDASH**. | **I want to modify the MicroPython firmware:** This section provides all the technical information needed to set up your build environment (Ubuntu/WSL), compile the MicroPython binary, understand the code architecture, and start contributing. | **I want to access data from the Isurki Cloud:** This section provides comprehensive technical documentation for accessing historical data (InfluxDB API) or real-time data (MQTT Push) for integration into SCADA, BI, or custom applications. |
| **Start Here:** [2. Sensor Connections](2-Sensor-Connections) | **Start Here:** [1. Build Environment Setup](1-Build-Environment-Setup) | **Start Here:** [9. Data Access Overview](9-Data-Access-Overview) |

---

## 🔗 Quick Resources

* **GitHub Repository:** [isurki-tecnica/isurlog-firmware](https://github.com/isurki-tecnica/isurlog-firmware)
* **Firmware Releases:** [Releases page](https://github.com/isurki-tecnica/isurlog-firmware/releases)
* **IsurDASH Cloud Platform Login:** [https://isurdash.isurki.com/login](https://isurdash.isurki.com/login)
* **3D Printed Accessories (Mounts, Enclosures, etc.):** [Printables @isurki_3854777](https://www.printables.com/@isurki_3854777/models)
* **Technical Support:** For unlimited support inquiries, please contact: (+34) 943-635437 or email tecnica@isurki.com.