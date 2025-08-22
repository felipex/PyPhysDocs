# Physical Computing with ESP32 and MicroPython

Welcome to the comprehensive guide for physical computing using the ESP32 microcontroller and MicroPython programming language. This documentation will take you from basic concepts to advanced IoT projects.

## What You'll Learn

!!! info "Course Overview"
    This guide covers everything from setting up your development environment to building complex IoT projects with sensors, actuators, and wireless communication.

### 🚀 Getting Started
- [Introduction to Physical Computing](getting-started/introduction.md)
- [Setting up Your Development Environment](getting-started/setup-environment.md)
- [Your First ESP32 Project](getting-started/first-project.md)

### 🔧 Fundamentals
- [ESP32 Microcontroller Overview](fundamentals/esp32-overview.md)
- [MicroPython Programming Basics](fundamentals/micropython-basics.md)
- [Understanding GPIO Pins](fundamentals/gpio-pins.md)
- [Digital and Analog I/O](fundamentals/digital-io.md)

### 📡 Sensors & Actuators
- [Working with Temperature Sensors](sensors/temperature-sensors.md)
- [Controlling LEDs and Motors](actuators/leds.md)
- [Wireless Communication](communication/wifi.md)

### 🏗️ Real-World Projects
- [Build a Weather Station](projects/weather-station.md)
- [Smart Home Controller](projects/smart-home.md)
- [IoT Dashboard](projects/iot-dashboard.md)

### 🛠️ Development Tools
- [Wokwi Online Simulator](tools/wokwi-guide.md)
- [Tinkercad Circuits](tools/tinkercad-guide.md)

## Why ESP32 + MicroPython?

### ESP32 Advantages
- **Dual-core processor** for multitasking
- **Built-in WiFi and Bluetooth** connectivity
- **Rich GPIO options** with ADC, DAC, PWM
- **Low power consumption** for battery projects
- **Affordable and accessible** hardware

### MicroPython Benefits
- **Python syntax** - easy to learn and use
- **Interactive REPL** for quick testing
- **Rich libraries** for sensors and communication
- **Rapid prototyping** capabilities
- **Great for education** and beginners

## Quick Start

```python
# Your first MicroPython program on ESP32
from machine import Pin
import time

# Create LED object on pin 2
led = Pin(2, Pin.OUT)

# Blink the LED
while True:
    led.on()
    time.sleep(0.5)
    led.off()
    time.sleep(0.5)
