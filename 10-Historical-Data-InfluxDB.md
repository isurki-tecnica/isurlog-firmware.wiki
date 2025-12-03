# 10. Historical Data via InfluxDB API (Pull Method)

## 10.1 Overview

All historical data from Isurlog devices is stored in **InfluxDB**, a high-performance, open-source time-series database. It is specifically designed to handle large volumes of timestamped data, making it ideal for IoT and monitoring applications.

Data accessed via this method is **fully decoded** and available in a human-readable format, ready for direct integration into SCADA systems, BI tools, or custom applications **without the need for payload decoding**.

## 10.2 Client Libraries & Documentation

InfluxDB provides a wide range of officially supported client libraries for popular programming languages, including Python, JavaScript, Java, Go, and C#, which simplifies data interaction.

* The complete official documentation for the InfluxDB v2 API and these client libraries can be found at the following URL:
    * `https://docs.influxdata.com/influxdb/v2/api-guide/client-libraries/`

## 10.3 Connection Parameters

The following parameters are required to establish a secure connection to the Isurlog InfluxDB instance:

* **Endpoint URL:** `https://influxisurdash.isurki.com`
* **Organization:** `isurki`
* **Bucket:** A unique bucket name will be provided for each client (e.g., `Isurlog_ClientName`). This bucket contains data exclusively from that client's registered Isurlog devices.
* **API Token:** A unique, private API token will be provided to each client for secure access. This token must be included in the authorization header of all API requests. Please contact our support team to receive your token.

## 10.4 Data Schema: Field Key Reference

This section provides the mapping between the physical and virtual inputs of the Isurlog datalogger and the corresponding `_field` keys used in the InfluxDB database. The value associated with each field key represents the final **processed and scaled measurement** from the sensor, ready for use in engineering units.

> **Note:** For analog, digital, and Modbus inputs, the final value and its engineering unit (e.g., $m^{3}$, bar, pH) are determined by the scaling and configuration applied in the IsurDASH application. The value stored in the database is the final, scaled result.

| Isurlog Input | InfluxDB `_field` Key | Description |
| :--- | :--- | :--- |
| **Analog Input 0** | `AnalogInput0` | The measurement in engineering units as configured in IsurDASH. |
| **Analog Input 1** | `AnalogInput1` | The measurement in engineering units as configured in IsurDASH. |
| **Analog Input 2** | `AnalogInput2` | The measurement in engineering units as configured in IsurDASH. |
| **Analog Input 3** | `AnalogInput3` | The measurement in engineering units as configured in IsurDASH. |
| **Digital Input 0** | `DigitalInput0` | Depends on IsurDASH configuration: a numeric value for pulse counting or a binary state (0 for open, 1 for closed). |
| **Modbus Virtual 0** | `ModbusInput0` | The measurement in engineering units as configured in IsurDASH. |
| **Modbus Virtual 1** | `ModbusInput1` | The measurement in engineering units as configured in IsurDASH. |
| **Modbus Virtual 2** | `ModbusInput2` | The measurement in engineering units as configured in IsurDASH. |
| **Modbus Virtual 3** | `ModbusInput3` | The measurement in engineering units as configured in IsurDASH. |
| **PT100 Input** | `TemperatureInput0` | Temperature measurement from the external PT100 sensor in degrees Celsius ($^\circ$C). |
| **Internal Temperature** | `TemperatureSensor0` | Temperature from the internal sensor in degrees Celsius ($^\circ$C). |
| **Internal Humidity** | `HumiditySensor0` | Relative humidity from the internal sensor (%). |
| **Battery Voltage** | `VoltageInput` | The device's battery voltage in millivolts (mV). |

## 10.5 Reference Implementation

A complete Python script demonstrating how to connect to the InfluxDB API and query the last known values for a specific device is provided in the accompanying file: **[influx_query_example.py](https://github.com/isurki-tecnica/isurlog-firmware/blob/main/data_integration/influx_query_example.py)**.
