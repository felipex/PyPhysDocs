# WiFi Communication with ESP32

The ESP32's built-in WiFi capability makes it ideal for IoT projects. This comprehensive guide covers WiFi connection, network communication, and practical applications using MicroPython.

## WiFi Overview

The ESP32 supports IEEE 802.11 b/g/n WiFi with both Station (STA) and Access Point (AP) modes.

```mermaid
graph TB
    ESP32[ESP32 WiFi] --> STA[Station Mode]
    ESP32 --> AP[Access Point Mode]
    ESP32 --> BOTH[Mixed Mode]
    
    STA --> CONNECT[Connect to existing WiFi]
    STA --> CLIENT[Act as WiFi client]
    
    AP --> CREATE[Create WiFi hotspot]
    AP --> SERVER[Act as WiFi server]
    
    BOTH --> BRIDGE[Bridge networks]
    BOTH --> GATEWAY[Gateway functionality]
