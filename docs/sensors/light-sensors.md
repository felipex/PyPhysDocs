# Light Sensors with ESP32

Light sensing enables your ESP32 projects to respond to ambient lighting conditions, detect day/night cycles, and implement automatic lighting systems. This comprehensive guide covers various light sensor types and practical applications.

## Light Sensor Types Overview

Different light sensors suit different applications based on spectral response, sensitivity, and output characteristics.

```mermaid
graph TB
    LIGHT[Light Sensors] --> ANALOG[Analog Output]
    LIGHT --> DIGITAL[Digital Output]
    
    ANALOG --> LDR[LDR/Photoresistor<br/>Simple, Low cost]
    ANALOG --> PHOTODIODE[Photodiode<br/>Fast response]
    ANALOG --> PHOTOTRANS[Phototransistor<br/>Amplified output]
    
    DIGITAL --> TSL2561[TSL2561<br/>Lux measurement]
    DIGITAL --> BH1750[BH1750<br/>High accuracy]
    DIGITAL --> APDS9960[APDS9960<br/>Gesture + Light]
    
    LIGHT --> SPECIALTY[Specialty Sensors]
    SPECIALTY --> UV[UV Sensors<br/>UV-A, UV-B detection]
    SPECIALTY --> IR[IR Sensors<br/>Infrared detection]
    SPECIALTY --> COLOR[Color Sensors<br/>RGB detection]
