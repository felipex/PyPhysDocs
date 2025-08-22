# Computação Física com ESP32 e MicroPython

Bem-vindo ao guia completo sobre computação física usando o microcontrolador ESP32 e a linguagem de programação MicroPython. Esta documentação irá levá-lo desde conceitos básicos até projetos IoT avançados.

## O que Você Aprenderá

!!! info "Visão Geral do Curso"
    Este guia cobre tudo desde configurar seu ambiente de desenvolvimento até construir projetos IoT complexos com sensores, atuadores e comunicação sem fio.

### 🚀 Primeiros Passos
- [Introdução à Computação Física](getting-started/introduction.md)
- [Configurando Seu Ambiente de Desenvolvimento](getting-started/setup-environment.md)
- [Seu Primeiro Projeto ESP32](getting-started/first-project.md)

### 🔧 Fundamentos
- [Visão Geral do Microcontrolador ESP32](fundamentals/esp32-overview.md)
- [Básico de Programação MicroPython](fundamentals/micropython-basics.md)
- [Entendendo os Pinos GPIO](fundamentals/gpio-pins.md)
- [Entrada e Saída Digital e Analógica](fundamentals/digital-io.md)

### 📡 Sensores e Atuadores
- [Trabalhando com Sensores de Temperatura](sensors/temperature-sensors.md)
- [Controlando LEDs e Motores](actuators/leds.md)
- [Comunicação Sem Fio](communication/wifi.md)

### 🏗️ Projetos do Mundo Real
- [Construa uma Estação Meteorológica](projects/weather-station.md)
- [Controlador de Casa Inteligente](projects/smart-home.md)
- [Painel IoT](projects/iot-dashboard.md)

### 🛠️ Ferramentas de Desenvolvimento
- [Simulador Online Wokwi](tools/wokwi-guide.md)
- [Circuitos Tinkercad](tools/tinkercad-guide.md)

## Por que ESP32 + MicroPython?

### Vantagens do ESP32
- **Processador dual-core** para multitarefa
- **WiFi e Bluetooth integrados** para conectividade
- **Opções GPIO ricas** com ADC, DAC, PWM
- **Baixo consumo de energia** para projetos com bateria
- **Hardware acessível e barato**

### Benefícios do MicroPython
- **Sintaxe Python** - fácil de aprender e usar
- **REPL interativo** para testes rápidos
- **Bibliotecas ricas** para sensores e comunicação
- **Capacidades de prototipagem rápida**
- **Ótimo para educação** e iniciantes

## Início Rápido

```python
# Seu primeiro programa MicroPython no ESP32
from machine import Pin
import time

# Cria objeto LED no pino 2
led = Pin(2, Pin.OUT)

# Pisca o LED
while True:
    led.on()
    time.sleep(0.5)
    led.off()
    time.sleep(0.5)
