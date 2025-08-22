# Digital Input/Output with ESP32

Digital I/O is the foundation of microcontroller programming. This comprehensive guide covers digital pin operations, input/output modes, and practical applications with ESP32 and MicroPython.

## Understanding Digital Signals

Digital signals have only two states:
- **HIGH (1)**: Typically 3.3V on ESP32
- **LOW (0)**: 0V (Ground)

These binary states form the basis of all digital communication and control.

## Digital Output

### Basic LED Control

The most common digital output example is controlling an LED:

```python
from machine import Pin
import time

# Configure GPIO2 as output
led = Pin(2, Pin.OUT)

# Turn LED on and off
led.on()    # or led.value(1)
time.sleep(1)
led.off()   # or led.value(0)
