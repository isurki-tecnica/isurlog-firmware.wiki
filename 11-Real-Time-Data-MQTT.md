# 11. Real-Time Data via MQTT (Push Method)

## 11.1 Overview

This integration method is designed for applications that require **immediate access to data**, such as live monitoring dashboards, real-time alerting systems, or event-driven automation. The Isurlog platform pushes data to an MQTT broker the instant it is received from a device.

### Data Format

Data is published as a **raw binary payload** (represented as a hexadecimal string) to maximize efficiency and minimize data consumption over cellular networks. Therefore, the client application **must decode this payload** to interpret the sensor values.

---

## 11.2 Connection Parameters

To receive the real-time data stream, clients must connect to the Isurlog MQTT broker using the following secure parameters:

* **Broker URL:** `mqttisurdash.isurki.com`
* **Port (TLS):** 8883 (Secure connection using TLS is mandatory)
* **MQTT Version:** The broker supports MQTT v5.0 and v3.1.1 clients.
* **Username / Password:** A unique username and password will be provided for secure access.

---

## 11.3 Topic Structure and Message Format

The topic structure and message format depend on the communication technology used by the device (LoRaWAN or NB-IoT).

### 11.3.1 LoRaWAN Devices (via ChirpStack)

LoRaWAN data is processed via the ChirpStack Network Server.

* **Topic Structure:** `application/{application-id}/device/{device_eui}/event/up`
* **Message Format:** **JSON Object with Decoded Data**. The ChirpStack Network Server automatically decodes the raw payload. Decoded sensor values are available directly within the `object` key of the JSON.
* **Metadata:** The JSON also includes valuable network metadata such as RSSI, SNR, gateway location, and transmission parameters.

#### Example of Payload JSON (ChirpStack)

This example shows the key structure and content of the `object` field with the decoded readings:

```json
{
  "deviceInfo": {
    "applicationName": "Isurlog",
    "deviceName": "c-123",
    "devEui": "xxxxxxxxxxxxx"
  },
  "fCnt": 61,
  "fPort": 2,
  "data": "AHVoyD3dAHQP5wAAAABnAPcAaIcAAv+d",
  "object": {
    "AnalogInput_0": -0.99,
    "DigitalInput_0": 0.0,
    "HumiditySensor_0": 67.5,
    "TemperatureSensor_0": 24.7,
    "UnixTime_0": 1757953501.0,
    "VoltageInput_0": 4071.0
  },
  "rxInfo": [
    {
      "gatewayId": "b827ebfffe70a454",
      "rssi": -51,
      "snr": 6.2
    }
  ],
  "txInfo": {
    "frequency": 867500000,
    "modulation": {
      "lora": {
        "spreadingFactor": 7
      }
    }
  }
}
```

### 11.3.2 NB-IoT Devices

* **Topic Structure:** `dataloggers/datos/{device_id}`
* **Message Format:** **Raw Binary Payload** (Hexadecimal String).

---

## 11.4 Payload Decoding (NB-IoT/Cayenne LPP)

The Isurlog payload format is a variant of the **Cayenne Low Power Payload (LPP)**. This format is highly efficient and allows for multiple sensor readings to be sent in a single message.

### Payload Structure

Each payload consists of one or more concatenated data chunks. Each chunk follows the structure:

`Channel (1 byte) | Data Type (1 byte) | Value (N bytes)`

* **Channel:** A user-defined identifier for the data source (0–255), typically corresponding to the physical input on the Isurlog.
* **Data Type:** A 1-byte code that specifies the type of data being sent (e.g., temperature, voltage).
* **Value:** The raw sensor reading, encoded over N bytes.

All multi-byte values are encoded in **Big-Endian** byte order. The first data payload transmitted begins with a **Unix Timestamp chunk (Type $0\times75$)**.

### Data Type Reference

| Sensor Name | Channel | Type (Hex) | Data Format | Value Calculation |
| :--- | :--- | :--- | :--- | :--- |
| **Digital Input** | 0 | $0\times00$ | 1-byte Unsigned Integer | Final Value = Integer |
| **Analog Input** | 0-3 | $0\times02$ | 2-byte Signed Integer | Final Value = Integer / 100.0 |
| **Modbus Input** | 0-3 | $0\times04$ | 2-byte Signed Integer | Final Value = Integer / 100.0 |
| **PT100 Temperature** | 0 | $0\times66$ | 2-byte Signed Integer | Final Value = Integer / 10.0 |
| **Internal Temperature** | 0 | $0\times67$ | 2-byte Signed Integer | Final Value = Integer / 10.0 |
| **Internal Humidity** | 0 | $0\times68$ | 1-byte Unsigned Integer | Final Value = Integer / 2.0 |
| **Battery Voltage** | 0 | $0\times74$ | 2-byte Unsigned Integer | Final Value = Integer (in mV) |
| **Unix Timestamp** | 0 | $0\times75$ | 4-byte Unsigned Integer | Final Value = Integer (seconds) |

## 11.5 Example: Decoding a Data Payload

Consider the following example payload received as a hexadecimal string:
`007568C7D98100741024006701370068400002021D`

This payload contains a timestamp followed by four sensor readings. The client application must process the payload in concatenated chunks:

### Chunk 1: Timestamp

* **Bytes:** `007568C7D981`
* **Type:** `0x75` (Unix Timestamp)
* **Value:** `0x68C7D981` (1757927809 decimal)
* **Result:** The reference time for this data record is 1757927809 (corresponding to Sept 15, 2025 09:16:49 UTC).

### Chunk 2: Battery Voltage

* **Bytes:** `00741024`
* **Type:** `0x74` (Battery Voltage)
* **Value:** `0x1024` (4132 decimal)
* **Result:** 4132 mV

### Chunk 3: Internal Temperature

* **Bytes:** `00670137`
* **Type:** `0x67` (Internal Temperature Sensor)
* **Value:** `0x0137` (311 decimal, signed)
* **Calculation:** $311 / 10.0 = 31.1 ^\circ C$

### Chunk 4: Internal Humidity

* **Bytes:** `006840`
* **Type:** `0x68` (Internal Humidity Sensor)
* **Value:** `0x40` (64 decimal)
* **Calculation:** $64 / 2.0 = 32.0\%$

### Chunk 5: Analog Input

* **Bytes:** `0002021D`
* **Type:** `0x02` (Analog Input)
* **Value:** `0x021D` (541 decimal, signed)
* **Calculation:** $541 / 100.0 = 5.41$ (in engineering units)

## 11.6 Reference Implementation

A complete Python script demonstrating the connection (for both NB-IoT and LoRaWAN devices), subscription, and payload decoding logic described in this section is provided in the accompanying file: **[isurlog_mqtt_example.py](https://github.com/isurki-tecnica/isurlog-firmware/blob/main/data_integration/isurlog_mqtt_example.py)**.

> **Dependency Note:** The script requires the accompanying library file, **`IsurlogLPP.py`**, to handle the decoding and calculation of sensor values from the raw Cayenne LPP payload format. Both files must be present in the same directory for the example to run.

