# MicroPython Library Reference for ESP32

Comprehensive reference for MicroPython libraries commonly used with ESP32 development.

## Core Libraries

### machine
Hardware abstraction layer for ESP32:

```python
from machine import Pin, ADC, PWM, I2C, SPI, Timer
```

**Key Classes:**
- `Pin()` - GPIO pin control
- `ADC()` - Analog-to-digital converter  
- `PWM()` - Pulse width modulation
- `I2C()` - I2C communication
- `SPI()` - SPI communication
- `Timer()` - Hardware timers
- `RTC()` - Real-time clock
- `WDT()` - Watchdog timer

### time
Time-related functions:

```python
import time

time.sleep(1)        # Sleep for 1 second
time.sleep_ms(100)   # Sleep for 100 milliseconds
time.sleep_us(1000)  # Sleep for 1000 microseconds
time.ticks_ms()      # Get millisecond timestamp
time.ticks_diff(t2, t1)  # Calculate time difference
```

### network
Network configuration and management:

```python
import network

# WiFi station mode
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect('SSID', 'password')

# Access point mode
ap = network.WLAN(network.AP_IF)
ap.active(True)
ap.config(essid='ESP32-AP')
```

### socket
Network socket programming:

```python
import socket

# TCP client
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect(('example.com', 80))
s.send(b'GET / HTTP/1.0\r\n\r\n')
response = s.recv(1024)
s.close()
```

## ESP32-Specific Libraries

### esp32
ESP32-specific functionality:

```python
import esp32

# Temperature sensor
temp = esp32.raw_temperature()  # Celsius * 100

# Hall sensor (magnetic field)
hall = esp32.hall_sensor()

# Touch pins
from machine import TouchPad
touch = TouchPad(Pin(4))
reading = touch.read()

# Deep sleep
import machine
machine.deepsleep(60000)  # Sleep for 60 seconds
```

### bluetooth
Bluetooth Low Energy support:

```python
import bluetooth

# Initialize Bluetooth
ble = bluetooth.BLE()
ble.active(True)

# Scan for devices
ble.gap_scan(2000)  # Scan for 2 seconds
```

### esp
Low-level ESP32 functions:

```python
import esp

# Flash operations
esp.flash_read(addr, buf)
esp.flash_write(addr, buf)
esp.flash_erase(addr)

# Memory information
esp.flash_size()
esp.flash_id()
```

## Networking Libraries

### urequests
HTTP client library:

```python
import urequests

# GET request
response = urequests.get('http://example.com/api')
print(response.text)
response.close()

# POST request
data = {'key': 'value'}
response = urequests.post('http://example.com/api', json=data)
```

### umqtt.simple
MQTT client:

```python
from umqtt.simple import MQTTClient

# Connect to MQTT broker
client = MQTTClient('esp32', 'broker.hivemq.com')
client.connect()

# Publish message
client.publish('topic/test', 'Hello World')

# Subscribe and listen
def callback(topic, msg):
    print(f'Received: {msg} on topic: {topic}')

client.set_callback(callback)
client.subscribe('topic/test')
client.wait_msg()
```

### websocket
WebSocket client:

```python
import websocket

# Connect to WebSocket server
ws = websocket.websocket()
ws.connect('ws://echo.websocket.org')
ws.send('Hello WebSocket')
response = ws.recv()
ws.close()
```

## Data Libraries

### ujson
JSON encoding/decoding:

```python
import ujson

# Encode Python object to JSON
data = {'temperature': 25.5, 'humidity': 60}
json_string = ujson.dumps(data)

# Decode JSON to Python object
parsed_data = ujson.loads(json_string)
```

### ubinascii
Binary data encoding:

```python
import ubinascii

# Base64 encoding
encoded = ubinascii.b2a_base64(b'hello')
decoded = ubinascii.a2b_base64(encoded)

# Hexadecimal encoding
hex_data = ubinascii.hexlify(b'hello')
bin_data = ubinascii.unhexlify(hex_data)
```

### hashlib
Cryptographic hash functions:

```python
import hashlib

# SHA256 hash
sha = hashlib.sha256()
sha.update(b'hello world')
hash_value = sha.digest()
```

## File System Libraries

### os
Operating system interface:

```python
import os

# File operations
os.listdir('/')          # List directory contents
os.mkdir('data')         # Create directory
os.remove('file.txt')    # Delete file
os.rename('old.txt', 'new.txt')  # Rename file

# Path operations
os.getcwd()              # Current directory
os.chdir('/data')        # Change directory
```

### sys
System-specific parameters:

```python
import sys

print(sys.platform)      # Platform identifier
print(sys.version)       # Python version
print(sys.modules)       # Loaded modules
sys.exit()              # Exit program
```

## Sensor Libraries

### dht
Temperature and humidity sensors:

```python
import dht
from machine import Pin

# DHT22 sensor
sensor = dht.DHT22(Pin(4))
sensor.measure()
temperature = sensor.temperature()
humidity = sensor.humidity()
```

### ds18x20 & onewire
Temperature sensors (DS18B20):

```python
import onewire, ds18x20
from machine import Pin

# One-wire setup
ow = onewire.OneWire(Pin(4))
ds = ds18x20.DS18X20(ow)

# Read temperature
roms = ds.scan()
ds.convert_temp()
for rom in roms:
    temp = ds.read_temp(rom)
    print(f'Temperature: {temp}°C')
```

## Display Libraries

### ssd1306
OLED display driver:

```python
from machine import Pin, I2C
import ssd1306

# Initialize I2C
i2c = I2C(-1, scl=Pin(22), sda=Pin(21))

# Initialize display
oled = ssd1306.SSD1306_I2C(128, 64, i2c)

# Draw on display
oled.text('Hello World', 0, 0)
oled.show()
```

### framebuf
Frame buffer for displays:

```python
import framebuf

# Create buffer
buffer = bytearray(128 * 64 // 8)
fb = framebuf.FrameBuffer(buffer, 128, 64, framebuf.MONO_HLSB)

# Draw shapes
fb.pixel(x, y, 1)
fb.line(x1, y1, x2, y2, 1)
fb.rect(x, y, w, h, 1)
fb.text('Hello', x, y, 1)
```

## Utility Functions

### gc
Garbage collector:

```python
import gc

gc.collect()             # Force garbage collection
gc.mem_free()           # Free memory
gc.mem_alloc()          # Allocated memory
gc.disable()            # Disable auto collection
gc.enable()             # Enable auto collection
```

### micropython
MicroPython-specific functions:

```python
import micropython

micropython.mem_info()   # Memory information
micropython.qstr_info()  # String interning info
micropython.stack_use()  # Stack usage
micropython.heap_lock()  # Lock heap
micropython.heap_unlock()  # Unlock heap
```

## Custom Libraries

### Creating Custom Libraries

Create a file `mylib.py`:

```python
# mylib.py
def hello(name):
    return f"Hello, {name}!"

class Sensor:
    def __init__(self, pin):
        self.pin = pin
    
    def read(self):
        return self.pin.value()
```

Use the custom library:

```python
# main.py
import mylib

# Use function
greeting = mylib.hello("World")

# Use class
from machine import Pin
sensor = mylib.Sensor(Pin(34, Pin.IN))
value = sensor.read()
```

### Installing External Libraries

Using `upip` (if available):

```python
import upip
upip.install('micropython-library-name')
```

Manual installation:
1. Download library files
2. Upload to ESP32 using ampy or IDE
3. Import and use

## Error Handling

### Common Exceptions

```python
try:
    # Code that might fail
    value = sensor.read()
except OSError as e:
    print(f"Sensor error: {e}")
except ValueError as e:
    print(f"Value error: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
finally:
    # Cleanup code
    sensor.cleanup()
```

### Memory Errors

```python
try:
    large_list = [0] * 10000
except MemoryError:
    print("Not enough memory!")
    gc.collect()  # Try to free memory
```

## Performance Tips

### Efficient Code Practices

```python
# Use local variables in loops
def fast_loop():
    local_pin = pin  # Copy to local variable
    for i in range(1000):
        local_pin.value(i % 2)

# Pre-allocate buffers
buffer = bytearray(100)
def read_data():
    # Reuse buffer instead of creating new one
    sensor.readinto(buffer)

# Use const() for constants
from micropython import const
LED_PIN = const(2)
```

### Memory Management

```python
# Regular garbage collection in long-running programs
import gc
loop_count = 0

while True:
    # Main program logic
    process_data()
    
    loop_count += 1
    if loop_count % 100 == 0:
        gc.collect()
```

This library reference provides the essential tools for ESP32 MicroPython development. Combine these libraries to create powerful IoT applications!