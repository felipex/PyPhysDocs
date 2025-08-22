# Projeto Estação Meteorológica

<div class="difficulty-badge difficulty-intermediate">Intermediário</div>

Construa uma estação de monitoramento meteorológico completa que mede temperatura, umidade, pressão e níveis de luz, enviando dados para a nuvem para monitoramento remoto e análise histórica.

## Visão Geral do Projeto

**O que você construirá**: Uma estação meteorológica abrangente com múltiplos sensores, display local e conectividade na nuvem.

**Habilidades que você aprenderá**:
- Integração multi-sensores
- Comunicação I2C
- Registro e visualização de dados
- Serviços IoT em nuvem
- Medições baseadas em tempo
- Controle de display OLED

**Tempo estimado**: 4-6 horas

### Componentes Necessários

<div class="hw-requirements">

**Componentes Essenciais:**
- Placa de desenvolvimento ESP32
- Sensor de temperatura/umidade DHT22
- Sensor de pressão BMP280
- LDR (Resistor Dependente de Luz)
- Display OLED 0.96" (SSD1306)
- Resistor 10kΩ (para o LDR)
- Protoboard e fios jumper

**Melhorias Opcionais:**
- Módulo relógio tempo real (DS3231)
- Módulo cartão microSD para registro local
- Painel solar para instalação externa
- Gabinete à prova de intempéries

</div>

## Diagrama do Circuito

A estação meteorológica usa I2C para a maioria dos sensores, minimizando o uso de pinos e simplificando as conexões.

```svg
<svg width="700" height="500" viewBox="0 0 700 500" xmlns="http://www.w3.org/2000/svg">
  <!-- Title -->
  <text x="350" y="30" text-anchor="middle" font-size="20" font-weight="bold" fill="#333">ESP32 Weather Station Circuit</text>
  
  <!-- ESP32 -->
  <rect x="250" y="150" width="100" height="120" fill="#000080" stroke="#000" stroke-width="2"/>
  <text x="300" y="175" text-anchor="middle" fill="white" font-size="12">ESP32</text>
  <text x="260" y="190" fill="white" font-size="8">3.3V</text>
  <text x="260" y="205" fill="white" font-size="8">GND</text>
  <text x="260" y="220" fill="white" font-size="8">SDA-21</text>
  <text x="260" y="235" fill="white" font-size="8">SCL-22</text>
  <text x="260" y="250" fill="white" font-size="8">GPIO36</text>
  
  <!-- OLED Display -->
  <rect x="50" y="100" width="80" height="60" fill="#000" stroke="#333" stroke-width="2"/>
  <rect x="60" y="110" width="60" height="40" fill="#0066cc"/>
  <text x="90" y="135" text-anchor="middle" fill="white" font-size="10">Weather</text>
  <text x="90" y="145" text-anchor="middle" fill="white" font-size="8">25.3°C</text>
  <text x="90" y="85" text-anchor="middle" font-size="10">OLED Display</text>
  
  <!-- DHT22 Sensor -->
  <rect x="450" y="100" width="60" height="40" fill="#4CAF50" stroke="#000" stroke-width="1"/>
  <text x="480" y="125" text-anchor="middle" fill="white" font-size="10">DHT22</text>
  <text x="480" y="85" text-anchor="middle" font-size="10">Temp/Humidity</text>
  
  <!-- BMP280 Sensor -->
  <rect x="450" y="200" width="60" height="40" fill="#FF9800" stroke="#000" stroke-width="1"/>
  <text x="480" y="225" text-anchor="middle" fill="white" font-size="10">BMP280</text>
  <text x="480" y="185" text-anchor="middle" font-size="10">Pressure</text>
  
  <!-- LDR Circuit -->
  <rect x="450" y="300" width="30" height="15" fill="#8B4513" stroke="#000" stroke-width="1"/>
  <text x="465" y="285" text-anchor="middle" font-size="10">LDR</text>
  <rect x="490" y="325" width="8" height="30" fill="#cc9966" stroke="#000" stroke-width="1"/>
  <text x="505" y="335" font-size="8">10kΩ</text>
  
  <!-- Power Bus -->
  <line x1="200" y1="60" x2="550" y2="60" stroke="#ff0000" stroke-width="3"/>
  <line x1="200" y1="400" x2="550" y2="400" stroke="#000" stroke-width="3"/>
  <text x="205" y="55" font-size="10">+3.3V</text>
  <text x="205" y="415" font-size="10">GND</text>
  
  <!-- I2C Bus -->
  <line x1="180" y1="350" x2="520" y2="350" stroke="#00ff00" stroke-width="2"/>
  <line x1="180" y1="370" x2="520" y2="370" stroke="#ffff00" stroke-width="2"/>
  <text x="185" y="345" font-size="8">SDA</text>
  <text x="185" y="365" font-size="8">SCL</text>
  
  <!-- Connections -->
  <!-- OLED to ESP32 -->
  <line x1="130" y1="130" x2="180" y2="130" stroke="#00ff00" stroke-width="2"/>
  <line x1="180" y1="130" x2="180" y2="350" stroke="#00ff00" stroke-width="2"/>
  <line x1="180" y1="350" x2="250" y2="350" stroke="#00ff00" stroke-width="2"/>
  <line x1="250" y1="350" x2="250" y2="220" stroke="#00ff00" stroke-width="2"/>
  
  <line x1="130" y1="140" x2="170" y2="140" stroke="#ffff00" stroke-width="2"/>
  <line x1="170" y1="140" x2="170" y2="370" stroke="#ffff00" stroke-width="2"/>
  <line x1="170" y1="370" x2="250" y2="370" stroke="#ffff00" stroke-width="2"/>
  <line x1="250" y1="370" x2="250" y2="235" stroke="#ffff00" stroke-width="2"/>
  
  <!-- DHT22 connections -->
  <line x1="450" y1="120" x2="380" y2="120" stroke="#0000ff" stroke-width="2"/>
  <line x1="380" y1="120" x2="380" y2="180" stroke="#0000ff" stroke-width="2"/>
  <line x1="380" y1="180" x2="350" y2="180" stroke="#0000ff" stroke-width="2"/>
  
  <!-- BMP280 I2C connections -->
  <line x1="450" y1="210" x2="350" y2="210" stroke="#00ff00" stroke-width="2"/>
  <line x1="350" y1="210" x2="350" y2="220" stroke="#00ff00" stroke-width="2"/>
  
  <line x1="450" y1="220" x2="360" y2="220" stroke="#ffff00" stroke-width="2"/>
  <line x1="360" y1="220" x2="360" y2="235" stroke="#ffff00" stroke-width="2"/>
  <line x1="360" y1="235" x2="350" y2="235" stroke="#ffff00" stroke-width="2"/>
  
  <!-- LDR connections -->
  <line x1="450" y1="307" x2="400" y2="307" stroke="#0000ff" stroke-width="2"/>
  <line x1="400" y1="307" x2="400" y2="250" stroke="#0000ff" stroke-width="2"/>
  <line x1="400" y1="250" x2="350" y2="250" stroke="#0000ff" stroke-width="2"/>
  
  <line x1="480" y1="315" x2="494" y2="315" stroke="#0000ff" stroke-width="2"/>
  <line x1="494" y1="315" x2="494" y2="325" stroke="#0000ff" stroke-width="2"/>
  <line x1="494" y1="355" x2="494" y2="400" stroke="#000" stroke-width="2"/>
  
  <!-- Power connections -->
  <line x1="90" y1="100" x2="90" y2="60" stroke="#ff0000" stroke-width="2"/>
  <line x1="90" y1="160" x2="90" y2="400" stroke="#000" stroke-width="2"/>
  
  <line x1="480" y1="100" x2="480" y2="60" stroke="#ff0000" stroke-width="2"/>
  <line x1="480" y1="140" x2="480" y2="400" stroke="#000" stroke-width="2"/>
  
  <line x1="480" y1="200" x2="480" y2="60" stroke="#ff0000" stroke-width="2"/>
  <line x1="480" y1="240" x2="480" y2="400" stroke="#000" stroke-width="2"/>
  
  <line x1="465" y1="300" x2="465" y2="60" stroke="#ff0000" stroke-width="2"/>
  
  <line x1="250" y1="190" x2="200" y2="190" stroke="#ff0000" stroke-width="2"/>
  <line x1="200" y1="190" x2="200" y2="60" stroke="#ff0000" stroke-width="2"/>
  
  <line x1="250" y1="205" x2="200" y2="205" stroke="#000" stroke-width="2"/>
  <line x1="200" y1="205" x2="200" y2="400" stroke="#000" stroke-width="2"/>
  
  <!-- Labels -->
  <text x="50" y="460" font-size="12" font-weight="bold">Sensor Addresses:</text>
  <text x="50" y="480" font-size="10">• OLED SSD1306: 0x3C</text>
  <text x="250" y="480" font-size="10">• BMP280: 0x76 or 0x77</text>
  <text x="450" y="480" font-size="10">• DHT22: Digital Pin (GPIO4)</text>
</svg>
