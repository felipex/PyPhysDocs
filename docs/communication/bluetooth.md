# Bluetooth Communication with ESP32

The ESP32's built-in Bluetooth capabilities enable wireless communication with smartphones, computers, and other Bluetooth devices. This guide covers both Bluetooth Classic and Bluetooth Low Energy (BLE) with practical MicroPython examples.

## Bluetooth Overview

The ESP32 supports both Bluetooth Classic and Bluetooth Low Energy (BLE), offering versatile wireless communication options.

```mermaid
graph TB
    BT[ESP32 Bluetooth] --> CLASSIC[Bluetooth Classic]
    BT --> BLE[Bluetooth Low Energy]
    
    CLASSIC --> SPP[Serial Port Profile]
    CLASSIC --> A2DP[Audio Profile]
    CLASSIC --> HID[Human Interface Device]
    
    BLE --> GATT[GATT Server/Client]
    BLE --> BEACON[iBeacon/Eddystone]
    BLE --> MESH[Bluetooth Mesh]
    
    SPP --> SERIAL[Serial Communication]
    GATT --> SERVICES[Custom Services]
    SERVICES --> CHARACTERISTICS[Characteristics]
