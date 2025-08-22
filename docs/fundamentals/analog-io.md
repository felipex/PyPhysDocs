# Analog Input/Output with ESP32

Analog signals represent continuous values, unlike digital signals that are either HIGH or LOW. The ESP32's analog capabilities allow you to interface with real-world sensors and create variable outputs like dimming lights or controlling motor speed.

## Understanding Analog Signals

Analog signals vary continuously over a range of voltages:
- **Voltage Range**: 0V to 3.3V on ESP32
- **Resolution**: 12-bit ADC (0-4095 values), 8-bit DAC (0-255 values)
- **Applications**: Sensors, audio, variable control

```mermaid
graph LR
    A[Real World<br/>Analog Signal] --> B[ADC<br/>Analog to Digital]
    B --> C[ESP32<br/>Digital Processing]
    C --> D[DAC<br/>Digital to Analog]
    D --> E[Real World<br/>Analog Output]
