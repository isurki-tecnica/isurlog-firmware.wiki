# Reference Configuration Parameters

This section details the meaning of each parameter that can be configured on an **ISURLOG** through the IsurDASH platform.

## 8.1. General Parameters

These parameters affect the global behavior of the datalogger.

### Latency Time

* **Description:** Defines the frequency with which the **ISURLOG** wakes up from deep sleep mode to perform a complete sensor reading cycle.
* **Values:** Can be configured in predefined intervals of 5, 10, 15, 30, 60, 120, 360, 720, or 1440 minutes.
* **Example:** A value of **60** will cause the device to take a data sample every hour.

### Record Accumulator

* **Description:** Controls how many reading cycles (records) the **ISURLOG** must store in its internal memory before performing a data transmission to the IsurDASH platform.
* **Example:** If the Latency Time is **10 minutes** and the Accumulator is **6**, the **ISURLOG** will wake up every 10 minutes to read, but will only connect to the network and send the 6 accumulated records every **60 minutes**, thereby optimizing battery consumption.

### Logging Mode

* **Description:** Determines the logic that the **ISURLOG** uses to decide when it must transmit the accumulated data. This parameter is fundamental for alarm management.
* **Options:**
    * **Fixed:** In this mode, the **ISURLOG** transmits data only when the number of cycles defined in the **Record Accumulator** has been completed. Any alarms that may be generated will be saved in the record but will not force an immediate send.
    * **Conditional:** In this mode, the **ISURLOG** transmits if either of the following two conditions is met: 1) the cycle count of the **Record Accumulator** has been completed, OR 2) an alarm condition has been detected in any of the sensors. This mode ensures that critical events are notified instantly.

### Latitude and Longitude

* **Description:** Allows establishing the geographical coordinates (in decimal degrees) where the device is installed. This information is used to correctly position the **ISURLOG** on the Dashboard map.

### RTC Synchronization

* **Description:** This parameter (activated/deactivated) controls whether sensor readings are performed at fixed and predictable time intervals (synchronized with the clock) or at intervals relative to the device's power-on time.
* **Options:**
    * **Activated (Recommended):** When this option is activated, the **ISURLOG** adjusts its work cycle to perform readings at exact multiples of the latency time.
        * **Example:** If the Latency Time is 5 minutes, the device will schedule its readings to occur on the hour, and five, and ten, etc. (e.g., 14:00, 14:05, 14:10).
    * **Deactivated:** If synchronization is deactivated, the **ISURLOG** will perform the first reading at the moment it is powered on, and subsequent readings will occur at intervals relative to that start time.
        * **Example:** If the Latency Time is 5 minutes and the device is powered on at 14:12, the subsequent readings will occur at 14:17, 14:22, 14:27, and so on.

## 8.2. Sensor Parameters

These parameters are configured when adding or editing a specific sensor from the "Sensor List" in the configuration tab of the device.

### Analog Sensor (4-20mA Inputs)

This section allows configuring any of the **four analog inputs** of the **ISURLOG** to read sensors with a 4-20mA current output, whether they are active (externally powered) or passive (powered by the **ISURLOG**).

> **Note:** For the physical connection scheme of the sensors to the terminals, refer to the **2. Sensor Connections** section.

#### Analog Input Parameters

* **Analog Input Number:**
    * **Description:** Selects the physical terminal of the **ISURLOG** board (numbered from **0 to 3**) to which the sensor is connected.
* **Pre-acquisition Time:**
    * **Description:** Defines a waiting time in milliseconds (ms) from when the **ISURLOG** powers the 12V output until it performs the reading. This is useful for sensors that require time to stabilize after being powered on.
* **Description:**
    * **Description:** A name or descriptive text to identify this input in the IsurDASH platform (e.g., "North Tank Level," "Pump 2 Pressure").
* **Units:**
    * **Description:** The engineering units in which the measured value will be displayed after conversion (e.g., "m," "bar," "pH").
* **Zero:**
    * **Description:** The engineering value that corresponds to the **4mA** current reading from the sensor.
    * **Example:** If a 0 to 5 meter level sensor measures 4mA when the tank is empty, the "Zero" value would be **0**.
* **Full Scale:**
    * **Description:** The engineering value that corresponds to the **20mA** current reading from the sensor.
    * **Example:** For the same 0 to 5 meter level sensor, the "Full Scale" would be **5**, as this corresponds to the 20mA reading when the tank is full.
* **Low Alarm:**
    * **Description:** Defines the lower numerical threshold for this input. If the measured value (in its engineering units) falls below this threshold, an alarm will be recorded.
* **High Alarm:**
    * **Description:** Defines the upper numerical threshold. If the measured value exceeds this threshold, an alarm will be recorded.
* **Activate Low Alarm:**
    * **Description:** This is a checkbox field. If activated, the system will send an alarm notification via the configured text/messaging options (SMS, Telegram, Email) *in addition* to recording the alarm on the platform. This is independent of the "Conditional" Logging Mode transmission.".
* **Activate High Alarm:**
    * **Description:** This is a checkbox field. If activated, the system will send an alarm notification via the configured text/messaging options (SMS, Telegram, Email) *in addition* to recording the alarm on the platform. This is independent of the "Conditional" Logging Mode transmission.
* **Activate Low Alarm Condition:**
    * **Description:** This is a checkbox field. If activated, a low-value alarm will force an **immediate data transmission** when the Logging Mode is set to "**Conditional**".
* **Activate High Alarm Condition:**
    * **Description:** This is a checkbox field. If activated, a high-value alarm will force an **immediate transmission** when the Logging Mode is set to "**Conditional**".

### Digital Sensor

This section details the configuration of the digital input on the **ISURLOG**. The input can operate as a state detector (open/closed) or as a pulse counter.

> **Note:** For the physical connection scheme of the sensor to the terminals, the user should consult the **2. Sensor Connections** section.

#### Digital Sensor Parameters

* **Description:**
    * **Description:** A name or descriptive text to identify this input in the IsurDASH platform (e.g., "Farm Water Meter," "Ship Hatch Alarm").
* **Unit:**
    * **Description:** The unit of measure for the registered value. In "Counter" mode, this can be "pulses," "liters," "m³," "kW," etc..
* **Mode:**
    * **Description:** Defines the behavior of the digital input.
    * **Options:**
        * **State:** In this mode, the **ISURLOG** will read and register the binary state of the input in each cycle: **1** (active/closed) or **0** (inactive/open).
        * **Counter:** In this mode, the **ISURLOG** utilizes its ultra-low consumption processor to count the pulses received, even while the device is in deep sleep. In each reading cycle, the total number of pulses counted since the last counter reset is registered.
* **Pulse Value:**
    * **Description:** Parameter applicable only in "Counter" mode. It allows assigning a weight or value to each counted pulse to convert it to engineering units. The final registered value will be (Number of Pulses) x (Pulse Value).
    * **Example:** If a water meter emits one pulse for every 10 liters, the "Pulse Value" should be configured to **10**.
* **Pulses to Wake Up:**
    * **Description:** Parameter applicable only in "Counter" mode. Defines a number of pulses that, when reached, will immediately wake up the **ISURLOG** and force a data transmission, without waiting for the next Latency Time.
* **Low Alarm:**
    * **Description:** Defines the lower numerical threshold. If the final measured value (the state, or the pulses multiplied by their value) falls below this threshold, an alarm will be recorded.
* **High Alarm:**
    * **Description:** Defines the upper numerical threshold. If the final measured value exceeds this threshold, an alarm will be recorded.
* **Activate High Alarm:**
    * **Description:** This is a checkbox field. If activated, the system will send an alarm notification via the configured text/messaging options (SMS, Telegram, Email) *in addition* to recording the alarm on the platform. This is independent of the "Conditional" Logging Mode transmission.
* **Activate Low Alarm Condition:**
    * **Description:** This is a checkbox field. If activated, a low-value alarm will force an **immediate data transmission** when the Logging Mode is set to "**Conditional**".
* **Activate High Alarm Condition:**
    * **Description:** This is a checkbox field. If activated, a high-value alarm will force an **immediate transmission** when the Logging Mode is set to "**Conditional**".