# 5. Installation and Commissioning

This section covers the physical installation, safety warnings, and the final power-up sequence for the ISURLOG datalogger.

## 5.1. Safety Warnings (Lithium Batteries)

The ISURLOG is powered by lithium batteries. Manipulation, installation, and disposal must adhere to current European standards (Directive 2006/66/CE, Regulation (EU) 2019/1020).

### Key Safety Instructions

* **Battery Type:** Use only the battery type and model specified by the manufacturer.
* **Mixing:** Do not mix new and used batteries, or combine batteries of different capacity, type, or manufacturer.
* **Polarity:** Always respect the correct polarity (+/-) indicated in the battery compartment. Incorrect polarity can cause short circuits or overheating.
* **Damage:** Insert batteries gently to avoid damaging the insulating sleeve. Do not puncture or deform the batteries.
* **Exposure:** Avoid exposing the device or batteries to heat sources above $60^{\circ}C$, humidity, or liquids.
* **Storage:** If the product will not be used for a prolonged period, remove the batteries.
* **Disposal:** Do not dispose of batteries with household waste. Deposit them at authorized selective collection points (ISURKI is a member of ERP, certificate n° 4598).

## 5.2. Physical Mounting

The ISURLOG's IP67 enclosure offers two methods for wall fixation.

### Standard Mounting

This method uses the four mounting holes provided inside the enclosure.

* **Procedure:** The front cover must be opened to access the anchor points.
* **Hole Distance (Center-to-Center):** 90 mm (width) x 110 mm (height).

### External Mounting Accessory (Optional)

An optional ASA support accessory simplifies installation, allowing mounting without opening the device, thus maintaining the IP67 seal integrity.

* **Hole Distance (Center-to-Center):** 136 mm (width) x 96 mm (height).
* **3D Model Link:** You can download the 3D print file for this accessory here: **[nVent Hoffman Easy Mount Bars](https://www.printables.com/model/1481289-nvent-hoffman-easy-mount-bars-install-without-open)**

## 5.3. Battery Removal and Insertion

For safety and to prevent damage to the batteries or the datalogger, follow these instructions:

### Removal Process

1.  **Power Off:** Turn off the ISURLOG using the **ON/OFF** switch. Disconnect any external power source (USB-C or PIN terminals) before switching off.
2.  **Lift Negative Pole:** Gently lift the battery's negative pole first.
<img width="440" alt="image" src="https://github.com/user-attachments/assets/2610ac5e-8535-4185-9532-9d9697e4459e" />

3.  **Slide:** Slide the battery towards the negative pole.
<img width="440" alt="image" src="https://github.com/user-attachments/assets/28688120-e675-4d9e-ba3d-2b6978ea09c2" />

4.  **Remove:** The battery can now be removed.
<img width="440" alt="image" src="https://github.com/user-attachments/assets/6c898a22-67ed-4f9e-8fb6-ff7e5d1d9465" />


### Insertion Process

1.  **Power Off:** Ensure the ISURLOG is off and any external power is disconnected.
2.  **Insert Positive Pole:** Insert the battery's positive pole first.
<img width="440"  alt="image" src="https://github.com/user-attachments/assets/ca774ec3-08e6-4bb4-8178-3d081a5c19b9" />

3.  **Push:** Push the battery towards the positive pole.
<img width="440" alt="image" src="https://github.com/user-attachments/assets/9f692a05-3f89-48c1-812d-9f60e4380eb7" />

4.  **Insert Negative Pole:** Finally, insert the negative pole.
<img width="440" alt="image" src="https://github.com/user-attachments/assets/b44541a6-4b97-4878-bc71-859bb95d07d3" />

## 5.4. Power-Up Sequence

Once the power system (batteries or external source) is correctly configured (refer to **3. Power Supply and Mounting**) and external sensors are connected, the device is ready for initial activation.

### Step 1: Verify Antenna Connection

Before switching on, it is crucial to verify that the communication antenna (LoRaWAN or NB-IoT) is correctly connected to the U.FL socket on the PCB to ensure reliable data transmission and prevent damage to the RF circuit.

### Step 2: Locate the Switch

Locate the **ON/OFF** switch on the PCB.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/373aa077-410e-4022-9c54-e6557895c58e" />

### Step 3: Power On

Move the switch from the initial **OFF** position (left) to the **ON** position (right).

### Step 4: Initial Activation Confirmation

A few seconds after activation, the device's status LED (**BLINKY**) will begin to flash, indicating that the startup sequence has begun. Refer to [6. Datalogger Operation](6-Datalogger-Operation) for interpreting the LED patterns.

---