# Problemas Comuns do ESP32 e Soluções

Este guia cobre os problemas mais frequentes encontrados ao trabalhar com ESP32 e MicroPython, junto com soluções passo-a-passo.

## Problemas de Conexão e Programação

### ESP32 Não Detectado pelo Computador

**Sintomas**: ESP32 não aparece no gerenciador de dispositivos ou como porta serial.

**Causas e Soluções**:

1. **Drivers USB Ausentes**
   ```bash
   # Baixe e instale drivers CP210x ou CH340
   # Verifique Gerenciador de Dispositivos (Windows) ou dmesg (Linux)
   ```

2. **Cabo USB Defeituoso**
   - Tente um cabo USB diferente
   - Certifique-se que o cabo suporta transferência de dados (não apenas energia)

3. **Problemas da Porta USB**
   - Tente portas USB diferentes
   - Use porta USB 2.0 se USB 3.0 causar problemas

4. **Problema de Hardware**
   - Verifique LED de alimentação no ESP32
   - Verifique fonte de alimentação 3.3V
   - Teste com ESP32 sabidamente funcionando

### Não Consegue Gravar Firmware

**Sintomas**: `esptool.py` falha com timeout ou erros de conexão.

**Soluções**:

1. **Entrar no Modo Download**
   ```bash
   # Método 1: Segure botão BOOT enquanto pressiona RESET
   # Método 2: Conecte GPIO0 ao GND durante reset
   ```

2. **Porta e Taxa de Baud Corretas**
   ```bash
   # Verificar portas disponíveis
   python -m serial.tools.list_ports
   
   # Usar porta correta
   esptool.py --port /dev/ttyUSB0 --baud 115200 chip_id
   ```

3. **Erase Flash First**
   ```bash
   esptool.py --port /dev/ttyUSB0 erase_flash
   ```

### MicroPython REPL Not Responding

**Symptoms**: No response from REPL or garbled output.

**Solutions**:

1. **Check Baud Rate**
   ```python
   # MicroPython uses 115200 baud by default
   # Some terminals default to 9600
   ```

2. **Reset ESP32**
   ```python
   # Press EN/RESET button
   # Or use Ctrl+D in REPL
   # Or soft reset: machine.soft_reset()
   ```

3. **Clear Terminal**
   ```python
   # Press Ctrl+C to interrupt
   # Press Ctrl+D for soft reboot
   ```

## WiFi Connection Problems

### Cannot Connect to WiFi

**Symptoms**: `wlan.connect()` fails or returns `False`.

**Solutions**:

1. **Check Credentials**
   ```python
   import network
   
   wlan = network.WLAN(network.STA_IF)
   wlan.active(True)
   
   # Verify SSID and password
   wlan.connect('YOUR_SSID', 'YOUR_PASSWORD')
   
   # Wait and check status
   import time
   for i in range(10):
       if wlan.isconnected():
           break
       time.sleep(1)
   else:
       print("Connection failed")
   ```

2. **Check WiFi Band**
   ```python
   # ESP32 only supports 2.4GHz
   # Ensure router broadcasts 2.4GHz network
   ```

3. **Signal Strength Issues**
   ```python
   # Check available networks
   wlan.scan()
   
   # Move ESP32 closer to router
   # Check for interference
   ```

4. **Security Protocol**
   ```python
   # ESP32 supports WEP, WPA, WPA2
   # WPA3 may not be supported on all firmware
   ```

### Intermittent WiFi Disconnections

**Symptoms**: WiFi connection drops randomly.

**Solutions**:

1. **Power Supply Issues**
   ```python
   # Use adequate power supply (>=500mA)
   # Check for voltage drops during WiFi transmission
   ```

2. **Reconnection Logic**
   ```python
   import network
   import time
   
   def ensure_connected():
       wlan = network.WLAN(network.STA_IF)
       if not wlan.isconnected():
           print("Reconnecting to WiFi...")
           wlan.connect('SSID', 'password')
           while not wlan.isconnected():
               time.sleep(1)
       return wlan.ifconfig()
   ```

3. **WiFi Sleep Mode**
   ```python
   # Disable WiFi sleep mode
   wlan.config(pm=0xa11140)  # Disable power management
   ```

## Sensor Reading Issues

### ADC Readings Are Incorrect

**Symptoms**: Analog readings are 0, 4095, or unstable.

**Solutions**:

1. **ADC2 vs WiFi Conflict**
   ```python
   # ADC2 pins cannot be used when WiFi is active
   # Use ADC1 pins: GPIO32, 33, 34, 35, 36, 39
   
   from machine import Pin, ADC
   adc = ADC(Pin(34))  # Use ADC1 pin
   adc.atten(ADC.ATTN_11DB)  # 0-3.3V range
   ```

2. **Incorrect Attenuation**
   ```python
   # Set correct attenuation for voltage range
   adc.atten(ADC.ATTN_0DB)    # 0-1.1V
   adc.atten(ADC.ATTN_2_5DB)  # 0-1.5V
   adc.atten(ADC.ATTN_6DB)    # 0-2.2V
   adc.atten(ADC.ATTN_11DB)   # 0-3.3V
   ```

3. **Missing Pull-up/Pull-down**
   ```python
   # Add external pull-up/pull-down resistors
   # Or use internal pull resistors
   pin = Pin(34, Pin.IN, Pin.PULL_UP)
   ```

### Sensor Not Responding

**Symptoms**: Sensor returns no data or error messages.

**Solutions**:

1. **Check Wiring**
   ```python
   # Verify power (3.3V), ground, and data connections
   # Use multimeter to check continuity
   ```

2. **I2C Device Issues**
   ```python
   from machine import I2C, Pin
   
   i2c = I2C(0, scl=Pin(22), sda=Pin(21))
   devices = i2c.scan()
   print(f"Found devices: {devices}")
   
   # Check if device address is in list
   ```

3. **Power Supply Problems**
   ```python
   # Some sensors need more current
   # Check if sensor has separate power requirements
   ```

## Memory and Performance Issues

### MemoryError Exceptions

**Symptoms**: `MemoryError` when allocating memory.

**Solutions**:

1. **Check Available Memory**
   ```python
   import gc
   
   print(f"Free memory: {gc.mem_free()} bytes")
   print(f"Allocated: {gc.mem_alloc()} bytes")
   
   # Force garbage collection
   gc.collect()
   ```

2. **Optimize Code**
   ```python
   # Use generators instead of lists
   def data_generator():
       for i in range(1000):
           yield process_data(i)
   
   # Pre-allocate buffers
   buffer = bytearray(1024)
   
   # Delete unused variables
   del large_variable
   gc.collect()
   ```

3. **Stream Data Processing**
   ```python
   # Process data in chunks instead of loading all at once
   def process_file_chunks(filename):
       with open(filename, 'rb') as f:
           while True:
               chunk = f.read(1024)
               if not chunk:
                   break
               process(chunk)
   ```

### ESP32 Resets Unexpectedly

**Symptoms**: ESP32 restarts randomly or during operation.

**Solutions**:

1. **Watchdog Timer**
   ```python
   from machine import WDT
   
   # Feed watchdog in main loop
   wdt = WDT(timeout=5000)  # 5 second timeout
   
   while True:
       # Main program logic
       do_work()
       wdt.feed()  # Reset watchdog timer
   ```

2. **Power Supply Issues**
   ```python
   # Use capacitors for power supply stabilization
   # Check for voltage drops during high current operations
   ```

3. **Exception Handling**
   ```python
   import sys
   
   try:
       main_program()
   except Exception as e:
       print(f"Error: {e}")
       sys.print_exception(e)
       # Optional: save error log to file
   ```

## GPIO and Hardware Issues

### GPIO Pin Not Working

**Symptoms**: Pin doesn't respond to output or input commands.

**Solutions**:

1. **Check Pin Capabilities**
   ```python
   # Some pins are input-only (GPIO34, 35, 36, 39)
   # Some pins have special functions (strapping pins)
   
   # Use pin reference guide to verify capabilities
   ```

2. **Pin Configuration**
   ```python
   from machine import Pin
   
   # Ensure correct pin mode
   output_pin = Pin(2, Pin.OUT)
   input_pin = Pin(34, Pin.IN, Pin.PULL_UP)
   
   # Test pin functionality
   output_pin.on()
   print(f"Input state: {input_pin.value()}")
   ```

3. **Hardware Conflicts**
   ```python
   # Check for short circuits
   # Verify component orientations (LEDs, sensors)
   # Test with minimal circuit
   ```

### PWM Not Working Correctly

**Symptoms**: PWM output is not smooth or doesn't work.

**Solutions**:

1. **PWM Configuration**
   ```python
   from machine import Pin, PWM
   
   # Initialize PWM with correct frequency and duty cycle
   pwm = PWM(Pin(25), freq=1000, duty=512)  # 50% duty cycle
   
   # Adjust duty cycle (0-1023)
   pwm.duty(256)  # 25% duty cycle
   ```

2. **Pin Selection**
   ```python
   # Avoid using ADC2 pins for PWM when WiFi is active
   # Use dedicated PWM-capable pins
   ```

## Development Environment Issues

### IDE or Editor Problems

**Symptoms**: Code upload fails or editor doesn't recognize ESP32.

**Solutions**:

1. **Thonny Configuration**
   ```python
   # Tools > Options > Interpreter
   # Select "MicroPython (ESP32)"
   # Set correct COM port
   ```

2. **VSCode with Pymakr**
   ```python
   # Install Pymakr extension
   # Configure pymakr.conf file
   # Set correct device address
   ```

3. **File Upload Issues**
   ```bash
   # Using ampy
   pip install adafruit-ampy
   ampy --port COM3 put main.py
   
   # Check file was uploaded
   ampy --port COM3 ls
   ```

## Debugging Techniques

### General Debugging Steps

1. **Start Simple**
   ```python
   # Test with minimal code first
   from machine import Pin
   led = Pin(2, Pin.OUT)
   led.on()
   ```

2. **Add Debug Output**
   ```python
   DEBUG = True
   
   def debug_print(msg):
       if DEBUG:
           print(f"DEBUG: {msg}")
   
   debug_print("Starting sensor reading...")
   ```

3. **Use Try-Except Blocks**
   ```python
   try:
       sensor_value = sensor.read()
       print(f"Sensor: {sensor_value}")
   except Exception as e:
       print(f"Sensor error: {e}")
   ```

4. **Check Hardware Step by Step**
   - Verify power connections
   - Test each component individually  
   - Use multimeter to check voltages
   - Check for loose connections

### When to Seek Help

If problems persist after trying these solutions:
1. Check ESP32 and MicroPython documentation
2. Search online forums (ESP32 subreddit, MicroPython forums)
3. Create minimal reproducible example
4. Include hardware setup details and error messages

Remember: Most ESP32 issues are related to power supply, wiring, or software configuration. Systematic troubleshooting usually identifies the root cause!