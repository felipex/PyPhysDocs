# Visão Geral do Microcontrolador ESP32

O ESP32 é um microcontrolador poderoso e de baixo custo que revolucionou projetos IoT e de computação física. Esta visão geral abrangente cobre tudo que você precisa saber sobre as capacidades e arquitetura do ESP32.

## O que é o ESP32?

O ESP32 é uma série de microcontroladores system-on-chip (SoC) de baixo custo e baixo consumo com capacidades integradas de Wi-Fi e Bluetooth. Desenvolvido pela Espressif Systems, foi projetado para uma ampla gama de aplicações desde redes de sensores até dispositivos IoT complexos.

### Especificações Principais

| Recurso | Especificação |
|---------|---------------|
| **CPU** | Dual-core Xtensa 32-bit LX6 @ 160/240 MHz |
| **Memória** | 520 KB SRAM, 4 MB Flash (típico) |
| **Wi-Fi** | 802.11 b/g/n (2.4 GHz) |
| **Bluetooth** | v4.2 BR/EDR e BLE |
| **GPIO** | Até 34 pinos programáveis |
| **ADC** | 12-bit, até 18 canais |
| **DAC** | 8-bit, 2 canais |
| **PWM** | 16 canais |
| **Tensão de Operação** | 2.2V a 3.6V |
| **Temperatura de Operação** | -40°C a +85°C |

## Arquitetura do ESP32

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
