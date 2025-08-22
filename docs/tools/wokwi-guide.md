# Wokwi Online Simulator Guide

Wokwi is a powerful online electronics simulator that allows you to build and test ESP32 projects directly in your web browser. It's perfect for learning, prototyping, and sharing projects without needing physical hardware.

## Getting Started with Wokwi

### What is Wokwi?

Wokwi is a comprehensive online simulator for Arduino, ESP32, and other microcontrollers that provides:

- **Virtual Hardware**: Extensive library of components including ESP32, sensors, displays, and actuators
- **Code Editor**: Built-in editor with syntax highlighting and autocomplete
- **Real-time Simulation**: Components respond exactly like real hardware
- **Debugging Tools**: Serial monitor, logic analyzer, and oscilloscope
- **Sharing**: Easy project sharing with embedded links

### Creating Your First Project

1. **Visit Wokwi**: Go to [wokwi.com](https://wokwi.com)
2. **Choose Template**: Select "ESP32" > "MicroPython ESP32"
3. **Build Circuit**: Drag components from the parts library
4. **Write Code**: Use the built-in MicroPython editor
5. **Run Simulation**: Click the green play button

## Components Available

### Microcontrollers
- ESP32 DevKit v1
- ESP32-S2 DevKit
- ESP32-S3 DevKit
- ESP32-C3 DevKit

### Sensors and Input Devices
- DHT22 (Temperature/Humidity)
- Ultrasonic sensor (HC-SR04)
- PIR motion sensor
- Light sensor (LDR)
- Push buttons and switches
- Potentiometers
- Rotary encoders

### Displays and Outputs
- OLED displays (SSD1306)
- LCD displays (16x2, 20x4)
- 7-segment displays
- NeoPixel LED strips
- Regular LEDs
- Buzzers and speakers

### Communication Modules
- WiFi (built into ESP32)
- Bluetooth (built into ESP32)
- I2C and SPI devices

## Example: LED Blink Project

Here's how to create a simple LED blinking project:

### Circuit Setup
1. Add ESP32 board to workspace
2. Add LED component
3. Connect LED anode (long leg) to GPIO2
4. Connect LED cathode to GND through 220Ω resistor

### MicroPython Code
```python
from machine import Pin
import time

# Create LED object
led = Pin(2, Pin.OUT)

# Blink loop
while True:
    led.on()
    time.sleep(0.5)
    led.off()
    time.sleep(0.5)
```

### Running the Simulation
1. Click the green "Start Simulation" button
2. Watch the LED blink in real-time
3. Open Serial Monitor to see debug output

## Advanced Features

### Serial Monitor
Monitor debug output and interact with your ESP32:
- View `print()` statements
- Send input to your program
- Monitor communication protocols

### Logic Analyzer
Analyze digital signals in real-time:
- Capture timing diagrams
- Debug I2C/SPI communications
- Analyze PWM signals

### Custom Components
Create your own components:
- Draw custom PCBs
- Define component behavior
- Share with the community

## Working with Libraries

### Installing Libraries
Wokwi includes many popular MicroPython libraries:
- `umqtt.simple` for MQTT
- `urequests` for HTTP requests
- `ujson` for JSON parsing
- Device-specific drivers

### Example: Using DHT22 Sensor
```python
from machine import Pin
import dht
import time

# Initialize DHT22 on pin 4
sensor = dht.DHT22(Pin(4))

while True:
    try:
        sensor.measure()
        temperature = sensor.temperature()
        humidity = sensor.humidity()
        
        print(f"Temperature: {temperature}°C")
        print(f"Humidity: {humidity}%")
        
    except OSError as e:
        print("Failed to read sensor:", e)
    
    time.sleep(2)
```

## Sharing Your Projects

### Project URLs
Every Wokwi project gets a unique URL that you can share:
- Public projects are searchable
- Private projects require the exact link
- Embed projects in websites and documentation

### Embedding Projects
Use iframe to embed interactive simulations:
```html
<iframe 
    width="100%" 
    height="500" 
    src="https://wokwi.com/projects/your-project-id"
    frameborder="0">
</iframe>
```

## Tips for Success

### Circuit Building
- Start with simple circuits and gradually add complexity
- Double-check connections before running simulation
- Use breadboard power rails for clean wiring
- Label components for better organization

### Code Development
- Use `print()` statements for debugging
- Break complex code into functions
- Test one feature at a time
- Use meaningful variable names

### Troubleshooting
- Check all connections if simulation doesn't work
- Verify component orientations (LEDs, sensors)
- Use Serial Monitor to debug code issues
- Review MicroPython syntax for errors

## Popular Project Examples

### Beginner Projects
- [LED Traffic Light](https://wokwi.com/projects/traffic-light-esp32)
- [Temperature Monitor](https://wokwi.com/projects/dht22-esp32)
- [Button Counter](https://wokwi.com/projects/button-counter-esp32)

### Intermediate Projects  
- [WiFi Weather Station](https://wokwi.com/projects/wifi-weather-station)
- [OLED Clock Display](https://wokwi.com/projects/oled-clock-esp32)
- [Motion-Activated Light](https://wokwi.com/projects/pir-led-esp32)

### Advanced Projects
- [IoT Dashboard](https://wokwi.com/projects/iot-dashboard-esp32)
- [Smart Home Controller](https://wokwi.com/projects/smart-home-esp32)
- [Robot Car Simulator](https://wokwi.com/projects/robot-car-esp32)

## From Simulation to Hardware

When you're ready to build the real thing:

1. **Export Part List**: Wokwi shows all components used
2. **Generate Wiring Diagram**: Use circuit layout as reference  
3. **Copy Code**: Your MicroPython code works unchanged
4. **Order Components**: Use the parts list for shopping
5. **Build and Test**: Physical circuit should work identically

Wokwi bridges the gap between learning and building, making ESP32 development accessible to everyone!