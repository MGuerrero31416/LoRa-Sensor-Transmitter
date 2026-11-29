# ESP32 LoRa Modbus Sensor Transmitter

Wireless sensor transmitter based on the **Heltec WiFi LoRa 32 V3 and V4 (SX1262)**. It supports either the Sensirion SEN54 environmental sensor or a Modbus RTU analog sensor connected through an RS-485 transceiver.

The current Modbus configuration reads a single unsigned 16-bit analog register. The register mapping, data type, scaling and offset can be adjusted to match the connected sensor. The implementation can also be extended to support multiple registers or other data types.

This project is the transmitter side of the **LoRa BACnet Gateway** located here:

https://github.com/MGuerrero31416/LoRa-BACnet-Gateway

The selected sensor's measurements are sent over LoRa to the gateway, which exposes them through **BACnet MS/TP** for building automation integration. Tested with a Johnson Controls Metasys.

## Sensor Selection

Choose **Sensor type** in ESP-IDF menuconfig (`idf.py menuconfig`). The default is **SEN54**; select **Modbus RTU** to use an RS-485 analog sensor. Rebuild after changing the choice. Only the selected sensor is initialized or read.

**SEN54** uses Device ID `1` and sends temperature, humidity, PM2.5, and VOC in their original packet fields. 
**Modbus** uses Device ID `2` and sends its analog register value in the packet's VOC field. Temperature, humidity, and PM2.5 are set to `-1.0` to indicate unavailable measurements.. Use the matching Device ID and sensor selection expected by the gateway. 

Both selections retain the 26-byte packet format and 2-second transmission interval.

## Hardware Photos

<img src="docs/images/TX.jpg" alt="LoRa sensor transmitter" />
<img src="docs/images/TX_2.jpg" alt="LoRa sensor transmitter" />
<img src="docs/images/TX-RX.jpg" alt="LoRa transmitter and receiver setup" />
<img src="docs/images/RX_2.jpg" alt="LoRa receiver connected to Johnson Controls NAE" />

## System Architecture

```text
SEN54 (I2C) ──┐
              ├──> ESP32-S3 + SX1262 ──LoRa──> LoRa BACnet Gateway
Modbus RTU ───┘                                      |
 (RS-485)                                            | RS-485 / BACnet MS/TP
                                                     v
                                               Building Automation System
```

Only one sensor can be selected at a time. SEN54 uses I2C on GPIO4 (SDA) and GPIO6 (SCL), while Modbus uses UART1 on GPIO4 (TX) and GPIO6 (RX). These interfaces share pins and therefore cannot be used simultaneously.

## Related Project

The corresponding receiving gateway is the [LoRa BACnet Gateway](https://github.com/MGuerrero31416/LoRa-BACnet-Gateway). It decodes the transmitter's packet and exposes the received values through BACnet MS/TP.

## Modbus RTU / RS-485 Wiring

When **Modbus RTU** is selected, the Modbus master uses UART1 and an external RS-485 transceiver:

- ESP32 TX: `GPIO4` to transceiver DI
- ESP32 RX: `GPIO6` from transceiver RO
- UART RTS: `GPIO5` connected to both transceiver DE and active-low `/RE`
- Transceiver A/B: to the Modbus device's RS-485 pair; connect grounds

GPIO4, GPIO5 and GPIO6 are exposed on the Heltec V4.2.0 header J3 pins 15, 16 and 17, respectively.

**V4.3 radio wiring conflict:** the V4.3 KCT8103L radio uses GPIO5 as CTX. The existing Modbus RTS mapping also uses GPIO5, so Modbus RS-485 and the V4.3 radio cannot both use GPIO5 simultaneously. Reassign the Modbus RTS pin and update `MODBUS_UART_RTS_GPIO` before using Modbus RTU on a V4.3 board.

The ESP-Modbus RTU master configures UART1 for hardware RS-485 half-duplex operation. No separate GPIO direction-control task is used.

Modbus settings are grouped at the top of main/modbus_sensor.c:

- Slave/unit ID: 1
- Register function: 0x04 (Read Input Registers)
- Register address: 0 (zero-based)
- Register count: 1
- Baud rate: 9600
- Serial format: 8N1
- Scale: 1.0
- Offset: 0.0

Adjust these settings to match the connected device.

The default measurement is an unsigned 16-bit register value converted using:

measurement = raw * scale + offset

## OLED GPIO / I2C Wiring

The SSD1306 OLED uses a separate I2C bus:

- Display: SSD1306 128x64
- I2C bus: `I2C_NUM_0`
- SDA GPIO: `GPIO17`
- SCL GPIO: `GPIO18`
- I2C address: `0x3C`
- Clock speed: `400000 Hz`
- Reset GPIO: `GPIO21`
- Power-enable GPIO: `GPIO36`

GPIO36 is active-low VEXT. It is initialized and held low by the LoRa radio initialization, independently of OLED enable or OLED initialization.

## LoRa Radio and FEM Wiring

The radio implementation targets the Heltec WiFi LoRa 32 V4.3 KCT8103L FEM configuration:

- SX1262 NSS: `GPIO8`
- SPI SCK: `GPIO9`
- SPI MOSI: `GPIO10`
- SPI MISO: `GPIO11`
- Radio RESET: `GPIO12`
- Radio BUSY: `GPIO13`
- Radio DIO1: `GPIO14`
- FEM power: `GPIO7`
- FEM CSD: `GPIO2`
- FEM CTX: `GPIO5`
- Board VEXT: `GPIO36`, active-low

SX1262 DIO2 controls the KCT8103L CPS function through the RF-switch configuration. CTX is low for RX and high for TX. FEM power and CSD are enabled during radio initialization.

The SX1262 TCXO setting remains 3.3 V with a 5 ms startup delay. The TCXO voltage setting must not be changed without verified hardware information.

LDRO is calculated automatically from the configured spreading factor and bandwidth:

```text
symbol_duration = 2^SF / LoRa_bandwidth
LDRO = 1 when symbol_duration >= 16 ms, otherwise 0
```

For the current 125 kHz bandwidth:

- SF10: LDRO 0
- SF11: LDRO 1
- SF12: LDRO 1

The current radio settings are 923 MHz, 125 kHz bandwidth, SF10, coding rate 4/5, preamble length 12, 22 dBm TX power, explicit header, and CRC enabled.

## LoRa Packet

The transmitter sends a fixed 26-byte packet. All multi-byte values use little-endian byte order, and floating-point values use the ESP32's 32-bit IEEE-754 representation.

| Offset | Size | Field | Encoding |
| ---: | ---: | --- | --- |
| 0 | 1 | Protocol version | `uint8_t` |
| 1 | 4 | Device ID | `uint32_t`, little-endian |
| 5 | 4 | Sequence number | `uint32_t`, little-endian |
| 9 | 4 | Temperature (SEN54) / unavailable (`-1.0`, Modbus) | 32-bit float, little-endian |
| 13 | 4 | Relative humidity (SEN54) / unavailable (`-1.0`, Modbus) | 32-bit float, little-endian |
| 17 | 4 | PM2.5 (SEN54) / unavailable (`-1.0`, Modbus) | 32-bit float, little-endian |
| 21 | 4 | VOC index (SEN54) / analog measurement (Modbus) | 32-bit float, little-endian |
| 25 | 1 | Status | Bit 0 is the boot flag |

With SEN54 selected (Device ID `1`), offsets 9, 13, 17, and 21 contain temperature, relative humidity, PM2.5, and VOC respectively. With Modbus RTU selected (Device ID `2`), offset 21 contains the converted analog register value (`raw * scale + offset`); the other three float fields are `-1.0`. If Modbus initialization or a register read fails, the value at offset 21 is also `-1.0`, and the transmitter sends the packet and retries on its normal cycle. A failed SEN54 read is logged and that cycle is skipped rather than transmitting a packet.

The first successfully transmitted packet after startup has the boot flag set. Sequence numbers increment after successful transmissions.

## Hardware

- Heltec WiFi LoRa 32 V3 and V4
- ESP32-S3
- SX1262 LoRa transceiver
- SEN54 environmental sensor OR Modbus RTU analog sensor and RS-485 transceiver
- SSD1306 128×64 OLED

## User Settings

Choose the sensor with `idf.py menuconfig`, then build with `idf.py build`. The `sdkconfig` file stores the selection for the local build. Flash only after confirming the sensor selection, wiring, and gateway configuration.

The Sensor type option is present in the menuconfig generated for this workspace. It appears as a top-level item just after “Partition Table”—it isn’t inside Application Manager or Component config. In the menu, move down to Sensor type, press Enter, choose SEN54 or Modbus RTU, then save with S. If it’s hard to locate, press / in menuconfig and search for SENSOR_TYPE_MODBUS

- Firmware revision and date: `FIRMWARE_REVISION` and `FIRMWARE_DATE` in [main/main.c](main/main.c).
- Sensor selection and Device ID: choose the sensor in menuconfig. SEN54 uses ID `1`; Modbus RTU uses ID `2`.
- Transmission interval: `TRANSMIT_PERIOD_MS` in [main/main.c](main/main.c), in milliseconds.
- LoRa frequency and transmit power: `LORA_FREQUENCY_HZ` and `LORA_TX_POWER_DBM` in [main/lora_sx1262.h](main/lora_sx1262.h). The gateway and regional radio configuration must use a compatible frequency.
- LoRa modulation: `LORA_BANDWIDTH`, `LORA_SPREADING_FACTOR`, `LORA_CODING_RATE`, and `LORA_PREAMBLE_LENGTH` in [main/lora_sx1262.h](main/lora_sx1262.h). These settings must match the gateway.
- Packet format: `TELEMETRY_PACKET_VERSION` and `TELEMETRY_PACKET_LEN` in [main/telemetry_packet.h](main/telemetry_packet.h). Changes require corresponding gateway updates.
- OLED I2C address and speed: `OLED_ADDRESS` and `OLED_I2C_FREQUENCY_HZ` in [main/display.h](main/display.h).
- Board radio/FEM, VEXT, and SPI pin mappings: [main/lora_sx1262.c](main/lora_sx1262.c).

Hardware pin mappings are defined in [main/lora_sx1262.c](main/lora_sx1262.c), [main/modbus_sensor.c](main/modbus_sensor.c), and [main/display.c](main/display.c).

## Development Status

The Modbus RTU transmitter and LoRa BACnet gateway have been tested as a complete wireless link.

The SEN54 configuration preserves the original sensor acquisition and telemetry behavior. Both configurations use the same 26-byte packet format and 2-second transmission interval, with sensor-specific measurement handling as described above.