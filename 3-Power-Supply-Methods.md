# 3. Power Supply Methods

The ISURLOG features different power supply options to adapt to the greatest number of possible situations.

## 3.1. Power Supply Options

The ISURLOG features an integrated battery charger and power management circuitry, supporting three modes of operation.

> **Installation Note:** For the step-by-step procedure on how to install and remove the batteries, please refer to the **5. Installation and Commissioning** section.

### Option 1: Internal Batteries Only

The device has five battery holders on its upper part to accommodate a maximum of five **INR18650** batteries, with a total capacity of **17000 mAh**. It is not necessary to use all five batteries, and you may install one or all.

* **Polarity Warning:** The batteries must be placed respecting the polarities indicated on the PCB. **Failure to respect the polarity could irreparably damage the PCB**.
* **Safety Requirement:** It is important that all batteries connected to an ISURLOG have the same level of charge (same voltage).

<img width="600" alt="Isurlog battery holders" src="https://github.com/user-attachments/assets/5a22ff51-c3a8-4472-a032-81b1cd25321a" />

### Option 2: External Power Only

The device can be powered externally without batteries. The power source must provide a voltage between **4V and 5V**.

* **Connection Points:**
    1.  **USB-C Port:** Located on the lower right side of the PCB. A conventional 5V mobile charger providing a **minimum current of 1A** can be used.
    2.  **Pressure Terminals (PIN 5V MAX):** The last two pressure terminals on the lower right.
* **Caution:** **Do not use the USB-C port and the pressure terminals simultaneously as power sources**.

<img width="600" alt="Isurlog external power supply" src="https://github.com/user-attachments/assets/4072e4a3-cd6c-41b8-bf27-189c682b8247" />

### Option 3: Batteries + External Power (Hybrid Mode)

The last option for powering the **ISURLOG** is to combine the batteries with external power. In this mode, the PCB uses external power while available, and switches to battery power when external power is interrupted. This mode is useful for running with batteries and a solar panel, or to continue functioning during external power outages. The batteries are kept charged by the integrated battery charger on the PCB. This charger charges the batteries at a maximum current of **400mA**.

### 3.3. Jumper Configuration for Power Modes

Each of the power modes described in previous sections requires a specific jumper configuration on the **ISURLOG** PCB. **It is completely necessary to configure these jumpers correctly to ensure a stable energy supply**. The jumpers are located on the underside of the PCB.

<img width="600" alt="Configuration jumpers" src="https://github.com/user-attachments/assets/16bdc48a-c2fb-4e6c-8889-69c050efb9b0" />


#### Batteries Only

For power only with batteries, the following configuration is needed:

* **PWR IN:** Indifferent
* **3V3 CTRL:** ON Position
* **VOUT:** The configuration of the VOUT jumpers is indifferent in this case, but the following configuration is recommended for the greatest energy efficiency:
    * ON deactivated
    * 4.1V deactivated
    * 3.8V deactivated
* **MPPC:** The configuration of the MPPC jumpers is indifferent in this case, but the following configuration is recommended for the greatest energy efficiency:
    * 5V deactivated
    * 1.5V deactivated
    * 0.5V deactivated

#### External Power Only

For exclusively external power, the following configuration is needed:

* **PWR IN:**
    * For power via the USB port, it is necessary to remove all jumpers from the PWR IN jumper.
    * For power via the PIN port, it is necessary to connect pin 1 with pin 3 of the PWR IN jumper.
* **3V3 CTRL:** ON Position
* **VOUT:**
    * ON deactivated
    * 4.1V deactivated
    * 3.8V deactivated
* **MPPC:**
    * 5V deactivated
    * 1.5V deactivated
    * 0.5V deactivated

#### Batteries + External Power (Hybrid Mode)

For power with batteries + external power, the following configuration is needed:

* **PWR IN:**
    * For external power via the USB port, it is necessary to unite pin 1 and pin 2 of the jumper PWR IN, which is the **USB position**.
    * For external power via the PIN port, it is necessary to unite pin 2 and pin 3 of the jumper PWR IN, which is the **PIN position**.
* **3V3 CTRL:** ON Position.
* **VOUT:**
    * ON: activated.
    * 4.1V: activated.
    * 3.8V: deactivated.
* **MPPC:** It is necessary to select **only one** of the three available input voltages.
    * 5V: activated if the external power supply voltage is 5V, deactivated otherwise.
    * 1.5V: activated if the external power supply voltage is 1.5V, deactivated otherwise.
    * 0.5V: activated if the external power supply voltage is 0.5V, deactivated otherwise.

#### Power Source Examples for MPPC Input

The **MPPC (Maximum Power Point Control)** input setting, used in Hybrid Mode, allows the **ISURLOG** to efficiently charge batteries from various low-voltage sources:

* **5V Input:** This external power supply can be a **5V solar panel** (equipped with a regulator, as many panels produce high voltage peaks even if the nominal voltage is 5V) or a standard **5V charger**.
* **1.5V Input:** This input voltage is typically compatible with a **micro solar panel**.
* **0.5V Input:** This ultra-low voltage is often used with a **TEG (Thermoelectric Generator)**, making the device suitable for energy harvesting applications.