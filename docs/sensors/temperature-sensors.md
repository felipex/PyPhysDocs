# Sensores de Temperatura com ESP32

Sensoriamento de temperatura é fundamental para muitos projetos IoT e de computação física. Este guia abrangente cobre vários tipos de sensores de temperatura, métodos de interface e aplicações práticas com ESP32 e MicroPython.

## Visão Geral dos Tipos de Sensores de Temperatura

Diferentes sensores servem para diferentes aplicações baseadas em precisão, alcance, interface e requisitos de custo.

```mermaid
graph TB
    TEMP[Temperature Sensors] --> ANALOG[Analog Sensors]
    TEMP --> DIGITAL[Digital Sensors]
    
    ANALOG --> LM35[LM35<br/>Linear, Simple]
    ANALOG --> TMP36[TMP36<br/>Wide range]
    ANALOG --> THERMISTOR[Thermistor<br/>High sensitivity]
    
    DIGITAL --> DHT[DHT22/DHT11<br/>Temp + Humidity]
    DIGITAL --> DS18B20[DS18B20<br/>1-Wire, Waterproof]
    DIGITAL --> BMP280[BMP280<br/>Temp + Pressure]
    DIGITAL --> SHT30[SHT30<br/>I2C, High accuracy]
