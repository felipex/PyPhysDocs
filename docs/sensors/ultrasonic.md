# Ultrasonic Distance Sensors with ESP32

Ultrasonic sensors measure distance by emitting sound waves and measuring the time for echoes to return. They're perfect for obstacle detection, level measurement, and proximity sensing in robotics and automation projects.

## How Ultrasonic Sensors Work

Ultrasonic sensors operate using the time-of-flight principle:

1. **Trigger**: Send a short ultrasonic pulse (40kHz)
2. **Travel**: Sound wave travels to object and reflects back
3. **Receive**: Sensor detects the echo
4. **Calculate**: Distance = (Time × Speed of Sound) ÷ 2

```mermaid
sequenceDiagram
    participant ESP32
    participant Sensor
    participant Object
    
    ESP32->>Sensor: Trigger pulse (10µs)
    Sensor->>Object: Ultrasonic wave (40kHz)
    Object->>Sensor: Reflected wave
    Sensor->>ESP32: Echo pulse (duration = distance)
    ESP32->>ESP32: Calculate distance
