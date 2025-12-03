# 12. Remote Configuration API (Downlink)

This guide documents the structure and mapping of configuration commands that can be sent remotely to the **ISURLOG** device via Downlink messages (e.g., through LoRaWAN downlinks or specific NB-IoT commands). The commands utilize a binary structure, processed by the accompanying Python library, `IsurlogLPP.py`.

## Configuration Parameter Reference (config_types)

This comprehensive table defines all available remote configuration functions, their unique type code, data size, and scaling factors for encoding values.

| Function Name | Type (Hex) | Size (Bytes) | Multiplier | Range (Min/Max) | Description / Equivalent Parameter |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Global Parameters** | | | | | |
| `setLatencyTime` | `A0` | 1 | 1 | 1-255 | Sets the time (minutes) between reading cycles. |
| `setRtcSync` | `A1` | 1 | 1 | 0-1 | Enables/Disables RTC Synchronization (0=Off, 1=On). |
| `setRegisterMode` | `A2` | 1 | 1 | 0-1 | Sets Logging Mode (0=Fixed, 1=Conditional). |
| `setRegisterAccumulator` | `A3` | 1 | 1 | 0-255 | Sets the number of records to accumulate before sending. |
| `setMagnetWakeup` | `A4` | 1 | 1 | 0-1 | Enables/Disables the magnetic switch wake-up feature. |
| `setDebugLED` | `A5` | 1 | 1 | 0-1 | Enables/Disables the LED indicator on the PCB (BLINKY/LED DIN). |
| **LoRaWAN / NB-IoT Credentials** | | | | | |
| `setLoRaWANDevEUI` | `A6` | 8 | 1 | N/A | Sets the LoRaWAN Device EUI. |
| `setLoRaWANAppEUI` | `A7` | 8 | 1 | N/A | Sets the LoRaWAN Application EUI. |
| `setLoRaWANAppKey` | `A8` | 16 | 1 | N/A | Sets the LoRaWAN Application Key. |
| `setNB_IoTeDRX` | `A9` | 1 | 1 | 0-1 | Enables/Disables NB-IoT eDRX mode. |
| **Analog Input Configuration** | | | | | |
| `setAnalogPreAcquisition` | `AA` | 2 | 1 | 0-65535 | Sets pre-acquisition time (ms) for analog inputs. |
| `setAnalogInputEnable` | `AB` | 1 | 1 | 0-1 | Enables/Disables the Analog Input. |
| `setAnalogInputZero` | `AC` | 2 | 100 | -327.68 to 327.67 | Sets the 4mA engineering value (scaled by 100). |
| `setAnalogInputFullScale` | `AD` | 2 | 100 | -327.68 to 327.67 | Sets the 20mA engineering value (scaled by 100). |
| `setAnalogInputLow` | `AE` | 2 | 100 | -327.68 to 327.67 | Sets the Low Alarm threshold (scaled by 100). |
| `setAnalogInputHigh` | `AF` | 2 | 100 | -327.68 to 327.67 | Sets the High Alarm threshold (scaled by 100). |
| `setAnalogInputLowCond` | `B0` | 1 | 1 | 0-1 | Enables/Disables Low Alarm conditional transmission. |
| `setAnalogInputHighCond` | `B1` | 1 | 1 | 0-1 | Enables/Disables High Alarm conditional transmission. |
| **Digital Input Configuration** | | | | | |
| `setDigitalEnable` | `B2` | 1 | 1 | 0-1 | Enables/Disables the Digital Input. |
| `setDigitalCounter` | `B3` | 1 | 1 | 0-1 | Enables/Disables Digital Input Counter Mode. |
| `setDigitalPulseWeight` | `B4` | 1 | 1 | 0-255 | Sets the Pulse Value/Weight (e.g., 10 liters/pulse). |
| `setDigitalWake` | `B5` | 1 | 1 | 0-255 | Sets the number of pulses required to wake the device. |
| `setDigitalLow` | `B6` | 1 | 1 | 0-255 | Sets the Low Alarm threshold. |
| `setDigitalHigh` | `B7` | 1 | 1 | 0-255 | Sets the High Alarm threshold. |
| `setDigitalLowCond` | `B8` | 1 | 1 | 0-1 | Enables/Disables Low Alarm conditional transmission. |
| `setDigitalHighCond` | `B9` | 1 | 1 | 0-1 | Enables/Disables High Alarm conditional transmission. |
| **Modbus Configuration (Base)** | | | | | |
| `setModbusPreAcquisition` | `BA` | 2 | 1 | 0-65535 | Sets pre-acquisition time (ms) for Modbus inputs. |
| `setModbusInputEnable` | `BB` | 1 | 1 | 0-1 | Enables/Disables the Modbus Input. |
| `setModbusInputSlaveAddress` | `BC` | 1 | 1 | 0-255 | Sets the Modbus Slave Address. |
| `setModbusInputRegisterAddress` | `BD` | 2 | 1 | 0-65535 | Sets the Register Address to read. |
| `setModbusInputFc` | `BE` | 1 | 1 | 0-255 | Sets the Modbus Function Code (FC). |
| `setModbusInputNumberOfDecimals` | `BF` | 1 | 1 | 0-255 | Sets the number of decimal places for scaling. |
| `setModbusInputIsFP` | `C0` | 1 | 1 | 0-1 | Enables/Disables Floating Point (IEEE754) decoding. |
| `setModbusInputInvert` | `C1` | 1 | 1 | 0-1 | Enables/Disables Inverse Offset Mode. |
| `setModbusInputOffset` | `C2` | 2 | 100 | -327.68 to 327.67 | Sets the Modbus reading Offset (scaled by 100). |
| `setModbusInputLow` | `C3` | 2 | 100 | -327.68 to 327.67 | Sets the Low Alarm threshold (scaled by 100). |
| `setModbusInputHigh` | `C4` | 2 | 100 | -327.68 to 327.67 | Sets the High Alarm threshold (scaled by 100). |
| `setModbusInputLowCond` | `C5` | 1 | 1 | 0-1 | Enables/Disables Low Alarm conditional transmission. |
| `setModbusInputHighCond` | `C6` | 1 | 1 | 0-1 | Enables/Disables High Alarm conditional transmission. |
| **Modbus Configuration (Advanced)** | | | | | |
| `setModbusInputBaudrate` | `FF` | 1 | 1 | 0-255 | Sets the Modbus Baudrate. |
| `setModbusInputDataBits` | `80` | 1 | 1 | 0-255 | Sets the Modbus Data Bits. |
| `setModbusInputStopBits` | `81` | 1 | 1 | 0-255 | Sets the Modbus Stop Bits. |
| `setModbusInputParity` | `82` | 1 | 1 | 0-255 | Sets the Modbus Parity. |
| `setContinuousMode` | `83` | 1 | 1 | 0-1 | Enables/Disables Modbus Continuous Mode. |
| `setLoopCycles` | `84` | 1 | 1 | 0-255 | Configures the number of loops per reading cycle in Modbus. |
| **PT100 Configuration** | | | | | |
| `setPT100Enable` | `C7` | 1 | 1 | 0-1 | Enables/Disables the PT100 Input. |
| `setPT100Wires` | `C8` | 1 | 1 | 0-1 | Sets the number of wires (Value requires checking against firmware logic, likely 2/3/4). |
| `setPT100Low` | `C9` | 2 | 100 | -327.68 to 327.67 | Sets the Low Alarm threshold (scaled by 100). |
| `setPT100High` | `CA` | 2 | 100 | -327.68 to 327.67 | Sets the High Alarm threshold (scaled by 100). |
| `setPT100LowCond` | `CB` | 1 | 1 | 0-1 | Enables/Disables Low Alarm conditional transmission. |
| `setPT100HighCond` | `CC` | 1 | 1 | 0-1 | Enables/Disables High Alarm conditional transmission. |
| **BME680 Configuration** | | | | | |
| `setINTTHEnable` | `CD` | 1 | 1 | 0-1 | Enables/Disables the BME680 Internal Sensor. |
| `setINTTHTemperatureLow` | `CE` | 2 | 100 | -327.68 to 327.67 | Sets the Low Temp Alarm threshold (scaled by 100). |
| `setINTTHTemperatureHigh` | `CF` | 2 | 100 | -327.68 to 327.67 | Sets the High Temp Alarm threshold (scaled by 100). |
| `setINTTHTemperatureLowCond` | `D0` | 1 | 1 | 0-1 | Enables/Disables Low Temp Alarm conditional transmission. |
| `setINTTHTemperatureHighCond` | `D1` | 1 | 1 | 0-1 | Enables/Disables High Temp Alarm conditional transmission. |
| `setINTTHHumidityLow` | `D2` | 2 | 100 | -327.68 to 327.67 | Sets the Low Humidity Alarm threshold (scaled by 100). |
| `setINTTHHumidityHigh` | `D3` | 2 | 100 | -327.68 to 327.67 | Sets the High Humidity Alarm threshold (scaled by 100). |
| `setINTTHHumidityLowCond` | `D4` | 1 | 1 | 0-1 | Enables/Disables Low Humidity Alarm conditional transmission. |
| `setINTTHHumidityHighCond` | `D5` | 1 | 1 | 0-1 | Enables/Disables High Humidity Alarm conditional transmission. |
| **External T/H Sensors (BME280/680)** | | | | | |
| `setEXTTHEnable` | `85` | 1 | 1 | 0-1 | Enables/Disables the External T/H Sensor. |
| `setEXTTHTemperatureLow` | `86` | 2 | 100 | -327.68 to 327.67 | Sets the Low Temp Alarm threshold (scaled by 100). |
| `setEXTTHTemperatureHigh` | `87` | 2 | 100 | -327.68 to 327.67 | Sets the High Temp Alarm threshold (scaled by 100). |
| `setEXTTHTemperatureLowCond` | `88` | 1 | 1 | 0-1 | Enables/Disables Low Temp Alarm conditional transmission. |
| `setEXTTHTemperatureHighCond` | `89` | 1 | 1 | 0-1 | Enables/Disables High Temp Alarm conditional transmission. |
| `setEXTTHHumidityLow` | `8A` | 2 | 100 | -327.68 to 327.67 | Sets the Low Humidity Alarm threshold (scaled by 100). |
| `setEXTTHHumidityHigh` | `8B` | 2 | 100 | -327.68 to 327.67 | Sets the High Humidity Alarm threshold (scaled by 100). |
| `setEXTTHHumidityLowCond` | `8C` | 1 | 1 | 0-1 | Enables/Disables Low Humidity Alarm conditional transmission. |
| `setEXTTHHumidityHighCond` | `8D` | 1 | 1 | 0-1 | Enables/Disables High Humidity Alarm conditional transmission. |
| **Isurnode Expansion Module [Future Use]** | | | | | |
| `setIsurnodeEnable` | `D6` | 1 | 1 | 0-1 | Enables/Disables the Isurnode Module (Modbus Slave). |
| `setIsurnodeSlaveAddress` | `D7` | 1 | 1 | 0-255 | Sets the Isurnode Modbus Slave Address. |
| `setIsurnodeAnalogInputAddress` | `E1` | 2 | 1 | 0-65535 | Sets the Isurnode Analog Input Register Address. |

---

¡Excelente! Con esto, el **Módulo C: DATA INTEGRATION & APIs** está ahora **completamente terminado**.

El siguiente y último paso pendiente de tu plan de Wiki es la guía para el modem **LoRaWAN (RAK3172)**, que será la página **`6. Advanced LoRaWAN Modem Guide`**. ¿Deseas que continuemos con la redacción de esa guía ahora?