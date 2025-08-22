# Guia de Referência de Pinos ESP32

Referência completa de pinos para placas de desenvolvimento ESP32 com especificações detalhadas e recomendações de uso.

## Pinout ESP32 DevKit v1

### Mapa de Pinos GPIO

| Pino | GPIO | Função | Entrada | Saída | ADC | DAC | Touch | Notas |
|------|------|--------|---------|-------|-----|-----|-------|-------|
| 1 | 3V3 | Alimentação | - | - | - | - | - | Saída 3.3V |
| 2 | GND | Terra | - | - | - | - | - | Terra |
| 3 | GPIO0 | Digital | ✓ | ✓ | - | - | ✓ | Botão boot, pino strapping |
| 4 | GPIO2 | Digital | ✓ | ✓ | ADC2_2 | - | ✓ | LED integrado, pino strapping |
| 5 | GPIO4 | Digital | ✓ | ✓ | ADC2_0 | - | ✓ | - |
| 6 | GPIO5 | Digital | ✓ | ✓ | - | - | - | Strapping pin |
| 7 | GPIO12 | Digital | ✓ | ✓ | ADC2_5 | - | ✓ | Strapping pin |
| 8 | GPIO13 | Digital | ✓ | ✓ | ADC2_4 | - | ✓ | - |
| 9 | GPIO14 | Digital | ✓ | ✓ | ADC2_6 | - | ✓ | - |
| 10 | GPIO15 | Digital | ✓ | ✓ | ADC2_3 | - | ✓ | Strapping pin |
| 11 | 3V3 | Power | - | - | - | - | - | 3.3V output |
| 12 | GND | Ground | - | - | - | - | - | Ground |
| 13 | GPIO16 | Digital | ✓ | ✓ | - | - | - | - |
| 14 | GPIO17 | Digital | ✓ | ✓ | - | - | - | - |
| 15 | GPIO18 | Digital | ✓ | ✓ | - | - | - | - |
| 16 | GPIO19 | Digital | ✓ | ✓ | - | - | - | - |
| 17 | GPIO21 | Digital | ✓ | ✓ | - | - | - | I2C SDA (default) |
| 18 | GPIO22 | Digital | ✓ | ✓ | - | - | - | I2C SCL (default) |
| 19 | GPIO23 | Digital | ✓ | ✓ | - | - | - | - |
| 20 | GND | Ground | - | - | - | - | - | Ground |
| 21 | GPIO25 | Digital | ✓ | ✓ | ADC2_8 | DAC1 | - | - |
| 22 | GPIO26 | Digital | ✓ | ✓ | ADC2_9 | DAC2 | - | - |
| 23 | GPIO27 | Digital | ✓ | ✓ | ADC2_7 | - | ✓ | - |
| 24 | GPIO32 | Digital | ✓ | ✓ | ADC1_4 | - | ✓ | - |
| 25 | GPIO33 | Digital | ✓ | ✓ | ADC1_5 | - | ✓ | - |
| 26 | GPIO34 | Input Only | ✓ | - | ADC1_6 | - | - | Input only |
| 27 | GPIO35 | Input Only | ✓ | - | ADC1_7 | - | - | Input only |
| 28 | VN | Analog | ✓ | - | ADC1_0 | - | - | VP/VN differential |
| 29 | VP | Analog | ✓ | - | ADC1_3 | - | - | VP/VN differential |
| 30 | EN | Reset | - | - | - | - | - | Reset button |

## Funções Especiais dos Pinos

### Pinos Strapping
Estes pinos determinam o modo de boot e devem ser manuseados com cuidado:

| Pino | Padrão | Função Modo Boot |
|------|--------|------------------|
| GPIO0 | HIGH | LOW = Modo download, HIGH = Boot flash |
| GPIO2 | LOW | Deve estar LOW durante boot |
| GPIO5 | HIGH | Controla timing SDIO Slave |
| GPIO12 | LOW | Seleciona tensão flash (LOW=3.3V) |
| GPIO15 | HIGH | Silencia saída debug |

### Canais ADC

**ADC1 (compatível com WiFi):**
- GPIO32 (ADC1_4)
- GPIO33 (ADC1_5)  
- GPIO34 (ADC1_6)
- GPIO35 (ADC1_7)
- GPIO36/VP (ADC1_0)
- GPIO39/VN (ADC1_3)

**ADC2 (conflita com WiFi):**
- GPIO0, GPIO2, GPIO4, GPIO12-15, GPIO25-27

### DAC Outputs
- GPIO25 (DAC1) - 8-bit DAC output
- GPIO26 (DAC2) - 8-bit DAC output

### Touch Pins
Capacitive touch sensing:
- GPIO0, GPIO2, GPIO4, GPIO12-15, GPIO27, GPIO32, GPIO33

## Communication Interfaces

### UART
| Interface | TX Pin | RX Pin | Notes |
|-----------|--------|--------|-------|
| UART0 | GPIO1 | GPIO3 | USB/Serial (programming) |
| UART1 | GPIO10* | GPIO9* | SPI Flash (internal) |
| UART2 | GPIO17 | GPIO16 | Available for use |

*GPIO9 and GPIO10 are connected to internal flash

### SPI
| Interface | MISO | MOSI | CLK | CS | Notes |
|-----------|------|------|-----|----|---------|
| HSPI | GPIO12 | GPIO13 | GPIO14 | GPIO15 | Available |
| VSPI | GPIO19 | GPIO23 | GPIO18 | GPIO5 | Available |

### I2C
| Function | Default Pin | Configurable |
|----------|-------------|-------------|
| SDA | GPIO21 | Any GPIO |
| SCL | GPIO22 | Any GPIO |

## Pin Usage Guidelines

### Safe for General Use
These pins are safe for most applications:
- GPIO16, GPIO17, GPIO18, GPIO19
- GPIO21, GPIO22, GPIO23
- GPIO25, GPIO26, GPIO27
- GPIO32, GPIO33

### Input Only Pins
Can only be used as inputs:
- GPIO34, GPIO35, GPIO36 (VP), GPIO39 (VN)

### Avoid During Development
Avoid these pins during prototyping:
- GPIO6-11: Connected to internal flash
- GPIO1, GPIO3: Used for programming
- Strapping pins: Can affect boot sequence

## MicroPython Pin Configuration

### Basic Pin Setup
```python
from machine import Pin

# Digital output
led = Pin(2, Pin.OUT)
led.on()  # or led.value(1)

# Digital input with pull-up
button = Pin(0, Pin.IN, Pin.PULL_UP)
state = button.value()

# Digital input with pull-down
sensor = Pin(34, Pin.IN, Pin.PULL_DOWN)
```

### ADC Configuration
```python
from machine import Pin, ADC

# ADC setup (0-4095 range)
adc = ADC(Pin(34))
adc.atten(ADC.ATTN_11DB)  # 0-3.3V range
value = adc.read()
voltage = value * 3.3 / 4095
```

### PWM Configuration
```python
from machine import Pin, PWM

# PWM setup
pwm = PWM(Pin(25), freq=1000, duty=512)  # 50% duty cycle
pwm.duty(1023)  # 100% duty cycle
```

### I2C Configuration
```python
from machine import Pin, I2C

# I2C setup
i2c = I2C(0, scl=Pin(22), sda=Pin(21), freq=100000)
devices = i2c.scan()  # Scan for devices
```

## Power Considerations

### GPIO Current Limits
- **Maximum per pin**: 12mA
- **Total for all pins**: 200mA
- **Recommended per pin**: 6-8mA

### Voltage Levels
- **Logic HIGH**: 3.3V
- **Logic LOW**: 0V
- **Input tolerance**: 0V to 3.6V
- **5V tolerance**: NO - use level shifters

## Common Pin Assignments

### LED Projects
```python
# Built-in LED
built_in_led = Pin(2, Pin.OUT)

# External LED with resistor
external_led = Pin(23, Pin.OUT)
```

### Sensor Connections
```python
# Temperature sensor (DHT22)
dht_pin = Pin(4)

# Ultrasonic sensor (HC-SR04)
trigger = Pin(5, Pin.OUT)
echo = Pin(18, Pin.IN)

# Light sensor (LDR)
ldr = ADC(Pin(34))
```

### Motor Control
```python
# DC motor with L298N driver
motor1_a = Pin(16, Pin.OUT)
motor1_b = Pin(17, Pin.OUT)
motor1_pwm = PWM(Pin(25), freq=1000)

# Servo motor
servo = PWM(Pin(21), freq=50)
```

### Communication
```python
# I2C devices
i2c = I2C(0, scl=Pin(22), sda=Pin(21))

# SPI devices
from machine import SPI
spi = SPI(1, baudrate=1000000, polarity=0, phase=0,
          miso=Pin(19), mosi=Pin(23), sck=Pin(18))
cs = Pin(5, Pin.OUT)
```

## Troubleshooting Pin Issues

### Common Problems
1. **Pin not responding**: Check if it's input-only pin used as output
2. **Unexpected boot behavior**: Strapping pin conflict
3. **ADC reading 0**: Using ADC2 pin while WiFi active
4. **Inconsistent readings**: Missing pull-up/pull-down resistors

### Pin Testing Code
```python
# Test all output pins
from machine import Pin
import time

output_pins = [2, 4, 5, 12, 13, 14, 15, 16, 17, 18, 19, 21, 22, 23, 25, 26, 27]

for pin_num in output_pins:
    try:
        pin = Pin(pin_num, Pin.OUT)
        pin.on()
        time.sleep(0.1)
        pin.off()
        print(f"GPIO{pin_num}: OK")
    except Exception as e:
        print(f"GPIO{pin_num}: Error - {e}")
```

Use this reference to choose appropriate pins for your ESP32 projects and avoid common pin-related issues!