# 2. Sensor Connections

The ISURLOG device features multiple specialized inputs to integrate seamlessly with various industrial and environmental sensors.

## 2.1. Analog Inputs (4-20mA)

The ISURLOG is equipped with four protected analog inputs (AIN0 to AIN3). It is compatible with both actively (externally) and passively (ISURLOG-supplied) powered sensors.

Each analog input is protected by an automatic reset fuse.

| Sensor Type | Wiring Diagram | Power Source |
| :--- | :--- | :--- |
| **Passive Sensor** (External current loop) | Sensor (+) connects to **VDC**; Sensor (-) connects to the desired **AINx**. | ISURLOG's internal voltage regulator (VDC). |
| **Active Sensor** (Internal current loop) | Sensor (+) connects to the desired **AINx**; Sensor (-) connects to **AGND**. | External power source. |



## 2.2. Digital Input (State and Pulse Counter)

The ISURLOG features a dry contact digital input that can be used either as a status reader (open/closed) or as a pulse counter for devices like flow meters or water meters.

The connection is made using the following pins: **VIN** and **DINO**.

### Digital Status Indicator (LED DIN)

The ISURLOG board includes a dedicated LED (**LED DIN**) that lights up continuously when the input is active (closed state).

> **Power Optimization Warning:** To save energy in battery-powered applications, this LED can be easily disabled by removing the corresponding jumper on the PCB.

## 2.3. Modbus Input (RS485)

The RS485 interface allows communication with up to 32 external sensors using the Modbus protocol. The input includes a built-in **120 Ohm termination resistor**.

The connection uses the following pins:

* **Communication:** **A** and **B** pins.
* **Power:** Sensor power can be connected to the **5V** pin or the **VDC** pin (for the 6 to 24V range). Sensor negative should connect to **GND**.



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



## 2.5. Internal Sensors and Diagnostics

The datalogger includes two internal features for monitoring and interaction:

* **BME680 Sensor:** Measures ambient temperature and humidity *inside* the enclosure. This acts as an early warning system for potential water ingress or component overheating.
* **Hall Effect Switch:** Enables manual, contactless interaction using a magnet. This function offers two operational modes:
    * **Immediate Read & Send:** Approaching the magnet for about one second forces an immediate reading and transmission cycle.
    * **Bluetooth Diagnostics:** Holding the magnet for more than five seconds activates the Bluetooth interface and pairing mode for configuration via a mobile device.