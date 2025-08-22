# Temperature Sensors with ESP32

Temperature sensing is fundamental to many IoT and physical computing projects. This comprehensive guide covers various temperature sensor types, interfacing methods, and practical applications with ESP32 and MicroPython.

## Temperature Sensor Types Overview

Different sensors suit different applications based on accuracy, range, interface, and cost requirements.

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
