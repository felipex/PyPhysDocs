# Guia do Simulador Online Wokwi

Wokwi é um poderoso simulador de eletrônica online que permite construir e testar projetos ESP32 diretamente no seu navegador web. É perfeito para aprender, prototipar e compartilhar projetos sem precisar de hardware físico.

## Começando com o Wokwi

### O que é o Wokwi?

Wokwi é um simulador online abrangente para Arduino, ESP32 e outros microcontroladores que fornece:

- **Hardware Virtual**: Biblioteca extensa de componentes incluindo ESP32, sensores, displays e atuadores
- **Editor de Código**: Editor integrado com destaque de sintaxe e autocompletar
- **Simulação em Tempo Real**: Componentes respondem exatamente como hardware real
- **Ferramentas de Depuração**: Monitor serial, analisador lógico e osciloscópio
- **Compartilhamento**: Compartilhamento fácil de projetos com links incorporados

### Criando Seu Primeiro Projeto

1. **Visite o Wokwi**: Vá para [wokwi.com](https://wokwi.com)
2. **Escolha Template**: Selecione "ESP32" > "MicroPython ESP32"
3. **Construa o Circuito**: Arraste componentes da biblioteca de peças
4. **Escreva Código**: Use o editor MicroPython integrado
5. **Execute a Simulação**: Clique no botão play verde

## Componentes Disponíveis

### Microcontroladores
- ESP32 DevKit v1
- ESP32-S2 DevKit
- ESP32-S3 DevKit
- ESP32-C3 DevKit

### Sensores e Dispositivos de Entrada
- DHT22 (Temperatura/Umidade)
- Sensor ultrassônico (HC-SR04)
- Sensor de movimento PIR
- Sensor de luz (LDR)
- Botões e chaves
- Potenciômetros
- Encoders rotatórios

### Displays e Saídas
- Displays OLED (SSD1306)
- Displays LCD (16x2, 20x4)
- Displays de 7 segmentos
- Fitas LED NeoPixel
- LEDs regulares
- Buzzers e alto-falantes

### Módulos de Comunicação
- WiFi (integrado no ESP32)
- Bluetooth (integrado no ESP32)
- Dispositivos I2C e SPI

## Exemplo: Projeto LED Piscante

Veja como criar um projeto simples de LED piscante:

### Configuração do Circuito
1. Adicione placa ESP32 ao espaço de trabalho
2. Adicione componente LED
3. Conecte ânodo do LED (perna longa) ao GPIO2
4. Conecte cátodo do LED ao GND através do resistor 220Ω

### Código MicroPython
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