# Comunicação WiFi com ESP32

A capacidade WiFi integrada do ESP32 o torna ideal para projetos IoT. Este guia abrangente cobre conexão WiFi, comunicação de rede e aplicações práticas usando MicroPython.

## Visão Geral do WiFi

O ESP32 suporta WiFi IEEE 802.11 b/g/n com modos Station (STA) e Access Point (AP).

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
