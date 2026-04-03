# 2. Sensor Connections

The ISURLOG device features multiple specialized inputs to integrate seamlessly with various industrial and environmental sensors.

## 2.1. Analog Inputs (4-20mA)

The ISURLOG is equipped with four protected analog inputs (AIN0 to AIN3). It is compatible with both actively (externally) and passively (ISURLOG-supplied) powered sensors.

Each analog input is protected by an automatic reset fuse.

| Sensor Type | Wiring Diagram | Power Source |
| :--- | :--- | :--- |
| **Passive Sensor** (External current loop) | Sensor (+) connects to **VDC**; Sensor (-) connects to the desired **AINx**. | ISURLOG's internal voltage regulator (VDC). |
| **Active Sensor** (Internal current loop) | Sensor (+) connects to the desired **AINx**; Sensor (-) connects to **AGND**. | External power source. |

<img width="500" alt="image" src="https://github.com/user-attachments/assets/bd0100e6-ae60-4323-acdf-64f56cb4b5e8" />

## 2.2. Digital Input (State and Pulse Counter)

The ISURLOG features a dry contact digital input that can be used either as a status reader (open/closed) or as a pulse counter for devices like flow meters or water meters.

The connection is made using the following pins: **VIN** and **DINO**.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/9d59d0a0-5cd7-4145-8c78-cf66b4fdff60" />


### Digital Status Indicator (LED DIN)

The ISURLOG board includes a dedicated LED (**LED DIN**) that lights up continuously when the input is active (closed state).

> **Power Optimization Warning:** To save energy in battery-powered applications, this LED can be easily disabled by removing the corresponding jumper on the PCB.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d6a92bb3-88f7-4b0f-b504-d35576e86f42" />


## 2.3. Modbus Input (RS485)

The RS485 interface allows communication with up to 32 external sensors using the Modbus protocol. The input includes a built-in **120 Ohm termination resistor**.

The connection uses the following pins:

* **Communication:** **A** and **B** pins.
* **Power:** Sensor power can be connected to the **5V** pin or the **VDC** pin (for the 6 to 24V range). Sensor negative should connect to **GND**.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/18d8bcf3-30ff-406b-ba45-18e7804ff477" />

## 2.4. PT100 Temperature Sensor Input

The ISURLOG supports PT100 temperature probes configured for 2, 3, or 4 wires.

### Dual Configuration Requirement

Achieving an accurate reading requires **two steps** of configuration:

1.  **Hardware (Jumpers):** Soldering or removing the appropriate jumpers on the underside of the PCB.
2.  **Software (Parameter):** Setting the correct wire count within the MicroPython configuration via IsurDASH.

| Wire Configuration | Required Jumpers | Connection to F+/F- |
| :--- | :--- | :--- |
| **2-Wire** | Join the **2 WIRE**, **2/3 WIRE**, and **2/4 WIRE** jumpers. | The two sensor wires connect to F+ and F-. |
| **3-Wire** | Join the **2/3 WIRE** and **3 WIRE** jumpers; leave the rest open. | Connect the two common wires (typically $\approx 2\Omega$) to **F+**. Connect the third wire (typically $100\Omega$) to **F-**. |
| **4-Wire** | Join the **2/4 WIRE** jumper; leave the rest open. | Connect the pairs of common wires (typically $\approx 2\Omega$) together to **F+** and **F-**. |

<img width="300" alt="image" src="https://github.com/user-attachments/assets/0311a036-dcd1-415b-930b-7f829c3b5be5" />
<img width="600" alt="image" src="https://github.com/user-attachments/assets/457cdfa4-39c0-447d-a125-04248dd6f129" />

## 2.5. Internal Sensors and Diagnostics

The datalogger includes two key internal features for monitoring and field interaction:

1.  **BME680 Sensor**
    This sensor measures ambient **temperature and humidity** *inside* the enclosure. This acts as an **early warning system** for potential water ingress or component overheating, allowing for preventive maintenance.

2.  **Hall Effect Switch (On-Demand Wake-up)**
    The ISURLOG is equipped with a digital Hall effect switch that allows for **manual, instantaneous interaction** with the device using a magnet. This "on-demand wake-up" function offers two operational modes:

    | Mode | Magnet Interaction | Datalogger Action |
    | :--- | :--- | :--- |
    | **Immediate Read & Send** | Hold the magnet near the sensor for approximately **one second**. | The datalogger exits low-power mode, performs a **complete cycle of sensor reading**, and **immediately transmits** the data to the platform, without waiting for the next scheduled interval. |
    | **Bluetooth Diagnostics Mode** | Hold the magnet near the sensor for **more than five seconds**. | The ISURLOG activates its **Bluetooth interface** and enters pairing mode. This allows field personnel to connect directly for configurations and real-time sensor viewing. |

#### Location

The magnetic sensor is positioned on the **lower left corner** of the PCB board, adjacent to the analog input connector and the first battery compartment (counting from the left).

<img width="468" height="642" alt="image" src="https://github.com/user-attachments/assets/494a1a27-4fdc-46e1-9b30-22ff1bb1f7db" />

> **Note for IP67 Enclosure:** For ISURLOG dataloggers equipped with the IP67 enclosure, it is **not necessary to open the casing** for activation. The sensor is designed to be operated from the exterior by approaching a magnet to the **lower part of the left side panel** of the enclosure.

<img width="238" height="270" alt="image" src="https://github.com/user-attachments/assets/6b452fa3-7b84-4bef-802e-67e048e90d90" />

