# ESP32 Microcontroller Overview

The ESP32 is a powerful, low-cost microcontroller that has revolutionized IoT and physical computing projects. This comprehensive overview covers everything you need to know about the ESP32's capabilities and architecture.

## What is the ESP32?

The ESP32 is a series of low-cost, low-power system-on-chip (SoC) microcontrollers with integrated Wi-Fi and Bluetooth capabilities. Developed by Espressif Systems, it's designed for a wide range of applications from sensor networks to complex IoT devices.

### Key Specifications

| Feature | Specification |
|---------|---------------|
| **CPU** | Dual-core Xtensa 32-bit LX6 @ 160/240 MHz |
| **Memory** | 520 KB SRAM, 4 MB Flash (typical) |
| **Wi-Fi** | 802.11 b/g/n (2.4 GHz) |
| **Bluetooth** | v4.2 BR/EDR and BLE |
| **GPIO** | Up to 34 programmable pins |
| **ADC** | 12-bit, up to 18 channels |
| **DAC** | 8-bit, 2 channels |
| **PWM** | 16 channels |
| **Operating Voltage** | 2.2V to 3.6V |
| **Operating Temperature** | -40°C to +85°C |

## ESP32 Architecture

```mermaid
graph TB
    subgraph "ESP32 SoC"
        CPU1[CPU Core 0<br/>Xtensa LX6]
        CPU2[CPU Core 1<br/>Xtensa LX6]
        SRAM[520KB SRAM]
        FLASH[4MB Flash]
        WIFI[Wi-Fi Radio]
        BLE[Bluetooth Radio]
        GPIO[GPIO Matrix]
        ADC[12-bit ADC]
        DAC[8-bit DAC]
        PWM[PWM Controller]
        UART[UART × 3]
        SPI[SPI × 4]
        I2C[I2C × 2]
    end
    
    CPU1 --- SRAM
    CPU2 --- SRAM
    SRAM --- FLASH
    GPIO --- ADC
    GPIO --- DAC
    GPIO --- PWM
