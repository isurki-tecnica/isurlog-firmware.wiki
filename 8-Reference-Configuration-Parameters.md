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