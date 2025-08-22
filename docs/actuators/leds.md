# LEDs and LED Control with ESP32

LEDs (Light Emitting Diodes) are fundamental components for visual feedback, status indication, and lighting effects in physical computing projects. This comprehensive guide covers basic LED control to advanced techniques with ESP32 and MicroPython.

## LED Basics

LEDs are semiconductor devices that emit light when current flows through them in the forward direction. Understanding LED characteristics is crucial for proper implementation.

### LED Specifications

| Parameter | Typical Values |
|-----------|----------------|
| Forward Voltage | Red: 1.8-2.2V, Blue/Green/White: 3.0-3.4V |
| Forward Current | 20mA (maximum), 10-15mA (recommended) |
| Lifespan | 50,000+ hours |
| Efficiency | High (most energy converted to light) |
| Response Time | Nanoseconds (instant on/off) |

```mermaid
graph TB
    LED[LED Circuit] --> CURRENT[Current Limiting]
    LED --> POLARITY[Polarity Important]
    LED --> VOLTAGE[Voltage Drop]
    
    CURRENT --> RESISTOR[Resistor Required<br/>R = (Vcc - Vf) / If]
    POLARITY --> ANODE[Long leg = Anode (+)]
    POLARITY --> CATHODE[Short leg = Cathode (-)]
    VOLTAGE --> FORWARD[Forward Voltage Drop<br/>Must be overcome]
