# Debugging ESP32 MicroPython Projects

Comprehensive guide to debugging techniques and tools for ESP32 MicroPython development.

## Basic Debugging Techniques

### Print Debugging

The most fundamental debugging technique in MicroPython:

```python
# Basic debug prints
print("Starting program...")
sensor_value = sensor.read()
print(f"Sensor reading: {sensor_value}")

# Conditional debugging
DEBUG = True

def debug_print(message, level="INFO"):
    if DEBUG:
        print(f"[{level}] {message}")

debug_print("WiFi connecting...", "INFO")
debug_print("Connection failed", "ERROR")
```

### Structured Debug Output

```python
import time

class Logger:
    def __init__(self, debug=True):
        self.debug = debug
    
    def log(self, message, level="INFO"):
        if self.debug:
            timestamp = time.ticks_ms()
            print(f"[{timestamp}] [{level}] {message}")
    
    def info(self, message):
        self.log(message, "INFO")
    
    def error(self, message):
        self.log(message, "ERROR")
    
    def warning(self, message):
        self.log(message, "WARN")

# Usage
logger = Logger(debug=True)
logger.info("Starting application")
logger.error("Sensor reading failed")
```

## REPL Debugging

### Interactive Debugging

Use the REPL for real-time debugging:

```python
# Connect to REPL via serial terminal
# Test components interactively

>>> from machine import Pin
>>> led = Pin(2, Pin.OUT)
>>> led.on()  # Test LED
>>> led.off()

>>> # Test sensor reading
>>> from machine import ADC
>>> adc = ADC(Pin(34))
>>> adc.read()
4095

>>> # Check WiFi status
>>> import network
>>> wlan = network.WLAN()
>>> wlan.isconnected()
True
```

### REPL Commands

```python
# Soft reset (restart program)
>>> import machine
>>> machine.soft_reset()

# Hard reset (complete restart)
>>> machine.reset()

# Check memory usage
>>> import gc
>>> gc.mem_free()
156608

# Force garbage collection
>>> gc.collect()
```

## Exception Handling

### Basic Exception Handling

```python
try:
    sensor_value = sensor.read()
    print(f"Temperature: {sensor_value}°C")
except OSError as e:
    print(f"Sensor communication error: {e}")
except ValueError as e:
    print(f"Invalid sensor value: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
    import sys
    sys.print_exception(e)  # Print full traceback
```

### Custom Exception Classes

```python
class SensorError(Exception):
    """Custom exception for sensor-related errors"""
    pass

class WiFiError(Exception):
    """Custom exception for WiFi-related errors"""
    pass

def read_sensor():
    try:
        value = sensor.read()
        if value < 0 or value > 100:
            raise SensorError(f"Invalid reading: {value}")
        return value
    except OSError:
        raise SensorError("Communication failed")

# Usage
try:
    temperature = read_sensor()
except SensorError as e:
    print(f"Sensor problem: {e}")
```

## Memory Debugging

### Memory Monitoring

```python
import gc
import micropython

def memory_info():
    print(f"Free memory: {gc.mem_free()} bytes")
    print(f"Allocated memory: {gc.mem_alloc()} bytes")
    print(f"Stack use: {micropython.stack_use()} bytes")

# Monitor memory usage
memory_info()
large_list = [0] * 1000
memory_info()
del large_list
gc.collect()
memory_info()
```

### Memory Leak Detection

```python
def find_memory_leaks():
    # Baseline memory
    gc.collect()
    start_mem = gc.mem_free()
    print(f"Start memory: {start_mem}")
    
    # Run test function multiple times
    for i in range(10):
        test_function()
        gc.collect()
        current_mem = gc.mem_free()
        leak = start_mem - current_mem
        print(f"Iteration {i}: {current_mem} free, leak: {leak}")

def test_function():
    # Function to test for memory leaks
    data = [i for i in range(100)]
    process_data(data)
    # Potential memory leak if 'data' isn't properly cleaned up
```

## Hardware Debugging

### GPIO Pin Testing

```python
def test_gpio_pins():
    """Test all output-capable GPIO pins"""
    import time
    from machine import Pin
    
    output_pins = [2, 4, 5, 12, 13, 14, 15, 16, 17, 18, 19, 21, 22, 23, 25, 26, 27]
    
    for pin_num in output_pins:
        try:
            pin = Pin(pin_num, Pin.OUT)
            print(f"Testing GPIO{pin_num}")
            
            # Blink test
            for _ in range(3):
                pin.on()
                time.sleep(0.2)
                pin.off()
                time.sleep(0.2)
            
            print(f"GPIO{pin_num}: OK")
        except Exception as e:
            print(f"GPIO{pin_num}: ERROR - {e}")

test_gpio_pins()
```

### I2C Device Scanning

```python
def scan_i2c_devices():
    """Scan for I2C devices on the bus"""
    from machine import I2C, Pin
    
    i2c = I2C(0, scl=Pin(22), sda=Pin(21), freq=100000)
    devices = i2c.scan()
    
    if devices:
        print(f"Found I2C devices at addresses: {devices}")
        for addr in devices:
            print(f"  - Device at 0x{addr:02x}")
    else:
        print("No I2C devices found")
    
    return devices

scan_i2c_devices()
```

### ADC Testing

```python
def test_adc_pins():
    """Test ADC functionality on all ADC-capable pins"""
    from machine import Pin, ADC
    
    # ADC1 pins (compatible with WiFi)
    adc1_pins = [32, 33, 34, 35, 36, 39]
    
    for pin_num in adc1_pins:
        try:
            adc = ADC(Pin(pin_num))
            adc.atten(ADC.ATTN_11DB)  # 0-3.3V range
            
            readings = []
            for _ in range(10):
                readings.append(adc.read())
            
            avg_reading = sum(readings) / len(readings)
            voltage = avg_reading * 3.3 / 4095
            
            print(f"GPIO{pin_num}: avg={avg_reading:.0f}, voltage={voltage:.2f}V")
            
        except Exception as e:
            print(f"GPIO{pin_num}: ERROR - {e}")

test_adc_pins()
```

## Network Debugging

### WiFi Connection Debugging

```python
import network
import time

def debug_wifi_connection(ssid, password):
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    
    print(f"Connecting to {ssid}...")
    wlan.connect(ssid, password)
    
    # Wait for connection with timeout
    timeout = 10
    while timeout > 0:
        if wlan.isconnected():
            break
        print(f"Waiting for connection... {timeout}s remaining")
        time.sleep(1)
        timeout -= 1
    
    if wlan.isconnected():
        print("WiFi connected successfully!")
        config = wlan.ifconfig()
        print(f"IP: {config[0]}")
        print(f"Subnet: {config[1]}")
        print(f"Gateway: {config[2]}")
        print(f"DNS: {config[3]}")
    else:
        print("WiFi connection failed!")
        print(f"Status: {wlan.status()}")
        
        # Scan for available networks
        print("\\nAvailable networks:")
        networks = wlan.scan()
        for net in networks:
            ssid_name = net[0].decode('utf-8')
            signal_strength = net[3]
            print(f"  {ssid_name}: {signal_strength} dBm")

debug_wifi_connection("YOUR_SSID", "YOUR_PASSWORD")
```

### HTTP Request Debugging

```python
import urequests

def debug_http_request(url):
    try:
        print(f"Making request to: {url}")
        response = urequests.get(url)
        
        print(f"Status Code: {response.status_code}")
        print(f"Headers: {response.headers}")
        print(f"Content Length: {len(response.content)}")
        
        if response.status_code == 200:
            print("Request successful!")
            print(f"Response: {response.text[:200]}...")  # First 200 chars
        else:
            print(f"Request failed with status: {response.status_code}")
        
        response.close()
        
    except Exception as e:
        print(f"HTTP request error: {e}")

debug_http_request("http://httpbin.org/get")
```

## Performance Debugging

### Timing Measurements

```python
import time

def time_function(func, *args, **kwargs):
    """Measure execution time of a function"""
    start_time = time.ticks_us()
    result = func(*args, **kwargs)
    end_time = time.ticks_us()
    
    duration = time.ticks_diff(end_time, start_time)
    print(f"Function {func.__name__} took {duration} microseconds")
    
    return result

# Usage
def slow_function():
    total = 0
    for i in range(1000):
        total += i * i
    return total

result = time_function(slow_function)
```

### Profiling Code

```python
class SimpleProfiler:
    def __init__(self):
        self.timings = {}
    
    def start(self, name):
        self.timings[name] = time.ticks_us()
    
    def end(self, name):
        if name in self.timings:
            duration = time.ticks_diff(time.ticks_us(), self.timings[name])
            print(f"{name}: {duration} us")
            del self.timings[name]

# Usage
profiler = SimpleProfiler()

profiler.start("sensor_read")
sensor_value = sensor.read()
profiler.end("sensor_read")

profiler.start("data_process")
processed_data = process(sensor_value)
profiler.end("data_process")
```

## Advanced Debugging

### Watchdog Timer Debugging

```python
from machine import WDT
import time

# Set up watchdog timer
wdt = WDT(timeout=5000)  # 5 second timeout

def main_loop():
    loop_count = 0
    
    while True:
        try:
            # Main program logic
            print(f"Loop {loop_count}")
            
            # Simulate work
            time.sleep(1)
            
            # Feed watchdog to prevent reset
            wdt.feed()
            
            loop_count += 1
            
            # Simulate hanging (remove this in real code)
            if loop_count > 10:
                print("Simulating hang...")
                time.sleep(10)  # This will trigger watchdog reset
                
        except Exception as e:
            print(f"Error in main loop: {e}")
            wdt.feed()  # Feed watchdog even on error

main_loop()
```

### Stack Trace Analysis

```python
import sys

def function_a():
    function_b()

def function_b():
    function_c()

def function_c():
    # This will cause an error
    result = 10 / 0

try:
    function_a()
except Exception as e:
    print("Exception occurred:")
    sys.print_exception(e)
    
    # Manual stack trace information
    print("\\nDebugging info:")
    print(f"Exception type: {type(e).__name__}")
    print(f"Exception message: {e}")
```

## Remote Debugging

### Web-based Debug Interface

```python
import socket
import network

class WebDebugger:
    def __init__(self):
        self.debug_messages = []
    
    def log(self, message):
        import time
        timestamp = time.ticks_ms()
        self.debug_messages.append(f"[{timestamp}] {message}")
        
        # Keep only last 50 messages
        if len(self.debug_messages) > 50:
            self.debug_messages.pop(0)
    
    def start_server(self, port=80):
        addr = socket.getaddrinfo('0.0.0.0', port)[0][-1]
        s = socket.socket()
        s.bind(addr)
        s.listen(1)
        
        print(f"Debug server listening on port {port}")
        
        while True:
            cl, addr = s.accept()
            print(f"Client connected from {addr}")
            
            request = cl.recv(1024)
            
            # Simple HTTP response with debug info
            response = "HTTP/1.0 200 OK\\r\\n\\r\\n"
            response += "<h1>ESP32 Debug Info</h1>"
            response += "<h2>Debug Messages:</h2><pre>"
            
            for msg in self.debug_messages:
                response += msg + "\\n"
            
            response += "</pre>"
            response += f"<p>Free Memory: {gc.mem_free()} bytes</p>"
            
            cl.send(response)
            cl.close()

# Usage
debugger = WebDebugger()
debugger.log("Debug server started")
debugger.start_server()
```

## Debugging Best Practices

### 1. Start Simple
```python
# Always test basic functionality first
from machine import Pin
led = Pin(2, Pin.OUT)
led.on()  # Does the LED light up?
```

### 2. Use Meaningful Debug Messages
```python
# Bad
print("Error 1")

# Good
print("DHT22 sensor communication timeout - check wiring")
```

### 3. Implement Debug Levels
```python
DEBUG_LEVEL = 2  # 0=None, 1=Errors, 2=Warnings, 3=Info

def debug(message, level=3):
    if level <= DEBUG_LEVEL:
        print(f"[DEBUG] {message}")

debug("WiFi connecting...", 3)  # Only shown if DEBUG_LEVEL >= 3
debug("Sensor error!", 1)       # Always shown unless DEBUG_LEVEL = 0
```

### 4. Clean Up Debug Code
```python
# Use constants for easy removal
ENABLE_DEBUG = True

if ENABLE_DEBUG:
    print("Debug message")

# Or use a debug function
def debug_print(msg):
    if ENABLE_DEBUG:
        print(msg)
```

Remember: Good debugging techniques save hours of development time and help create more reliable ESP32 projects!