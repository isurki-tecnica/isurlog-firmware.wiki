# 6. Datalogger Operation

The ISURLOG is an intelligent datalogger designed to operate autonomously for long periods in ultra-low power mode. Its core functionality revolves around the **Normal Logging Cycle** and a manual **Bluetooth Diagnostics Mode**.

## 6.1. Bluetooth Diagnostics Mode (Magnet Activated)

This mode allows field personnel to interact directly with the ISURLOG via a local connection.

### 1. Activation

By approaching and holding a magnet on the magnetic sensor zone (refer to **2. Sensor Connections** for details), the ISURLOG immediately wakes up and enters this special mode. The BLINKY status LED will begin to flash with a distinct pattern to indicate it is ready (refer to **6.2. Field Diagnostics (LED BLINKY)**).

### 2. Connection Wait

The datalogger activates its Bluetooth and enters pairing mode, waiting for a mobile phone or tablet to connect via the IsurDASH application or web interface.
The ISURLOG will wait for a maximum of **2 minutes (120 seconds)** for a connection. If no client connects within this time, it will cancel the Bluetooth mode and continue with its normal logging cycle.

### 3. Live Data Session

Once a client connects, the datalogger enters a "live data" mode. In this state, the device:
* Performs **continuous readings** of all enabled sensors.
* **Sends this data in real-time** to the connected device (phone or tablet) via Bluetooth, allowing values to be viewed instantly.
* During this time, the user can also **send new configurations** to the datalogger from the application.

### 4. Termination

The Bluetooth session ends when the user disconnects from the application. At that moment, the ISURLOG exits Bluetooth mode and resumes its programmed normal logging cycle.