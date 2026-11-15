<h1 align="center">LoRa SX1280 Transmitter</h1>

<p align="center">
  <b>2.4 GHz LoRa transmitter with an own SX1280 driver, on an STM32F446RE</b>
</p>

<p align="center">
  <img alt="C" src="https://img.shields.io/badge/C-STM32%20HAL-A8B9CC?logo=c&logoColor=white">
  <img alt="STM32F446RE" src="https://img.shields.io/badge/MCU-STM32F446RE-03234B?logo=stmicroelectronics&logoColor=white">
  <img alt="SX1280" src="https://img.shields.io/badge/Radio-SX1280%20LoRa%202.4%20GHz-1F6FEB">
</p>

## Overview

The sending half of a LoRa link; the receiving half is
[`LoRa_sx1280_Receiver`](https://github.com/alexpopova366/LoRa_sx1280_Receiver).
The whole driver is written from the Semtech SX1280 datasheet. The files `SX128x.cpp`,
`SX128x_driver.cpp`, and `SX128x_OBJ.*` are in the project but are not used.

The transmitter keeps outgoing packets in a FIFO of ten 8-byte packets and sends a test packet
`{1, 2, 3, 4, 5, 6, 7, 8}`.

## Radio settings

| Setting | Value |
|---|---|
| Frequency | about 2.400 GHz |
| Spreading factor | SF7 |
| Bandwidth | 400 kHz |
| Coding rate | 4/5 |
| Preamble | 12 symbols |
| Header | implicit, 8-byte payload, CRC on |
| Output power | +13 dBm |

## Driver functions (`LoRa_Transmit/Core/Src/main.c`)

| Step | Functions |
|---|---|
| Chip control | `ResetChip`, `SelectChip`, `SPI_WaitUntilReady` (BUSY line), `GetStatus` |
| Configuration | `SetStandby`, `setLoRaMode`, `setFrequency`, `setBufferBaseAddress`, `setModulationParams`, `setPacketParams`, `setTxParams`, `setDioIrqParams` |
| Sending | `WriteBuffer`, `SendPayload`, `setTx`, `setDioIrqParamsForTxDone`, `ClrIrqStatus` |
| Check | `ReadBuffer` |

## Hardware

| Part | Connection |
|---|---|
| STM32F446RE (Nucleo) | host |
| SX1280 module, 3.3 V | SPI1 + NSS, BUSY, and RESET lines |
| Serial log | USART2 (ST-LINK virtual COM port) |

## Running it

Open `LoRa_Transmit` in STM32CubeIDE, build, and flash. Start the receiver board, then the transmitter.

## Author

**Aleksandra Popova**, RWTH Aachen University.
