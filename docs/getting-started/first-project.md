# Your First ESP32 Project

Let's build your first physical computing project! We'll create an interactive LED system that responds to a button press. This project introduces fundamental concepts while being simple enough for beginners.

## Project Overview

**What we'll build**: A button-controlled LED with different blinking patterns.

**What you'll learn**:
- GPIO pin configuration
- Digital input and output
- Event-driven programming
- Basic control structures

**Components needed**:
- ESP32 development board
- 1 LED
- 1 push button
- 2 resistors (220Ω for LED, 10kΩ for button)
- Breadboard and jumper wires

!!! tip "No Hardware?"
    Follow along using the [Wokwi simulator](https://wokwi.com/projects/new/micropython-esp32) - all components are available virtually!

## Circuit Diagram

```svg
<svg width="600" height="400" viewBox="0 0 600 400" xmlns="http://www.w3.org/2000/svg">
  <!-- Breadboard -->
  <rect x="50" y="100" width="500" height="200" fill="#f0f0f0" stroke="#ccc" stroke-width="2"/>
  
  <!-- ESP32 -->
  <rect x="200" y="150" width="80" height="100" fill="#000080" stroke="#000" stroke-width="1"/>
  <text x="240" y="170" text-anchor="middle" fill="white" font-size="10">ESP32</text>
  
  <!-- LED -->
  <circle cx="350" cy="180" r="8" fill="#ff0000" stroke="#000"/>
  <text x="350" y="160" text-anchor="middle" font-size="8">LED</text>
  
  <!-- Button -->
  <rect x="120" y="220" width="20" height="20" fill="#888" stroke="#000"/>
  <text x="130" y="210" text-anchor="middle" font-size="8">BTN</text>
  
  <!-- Resistors -->
  <rect x="300" y="175" width="30" height="8" fill="#cc9966" stroke="#000"/>
  <text x="315" y="170" text-anchor="middle" font-size="8">220Ω</text>
  
  <rect x="160" y="215" width="30" height="8" fill="#cc9966" stroke="#000"/>
  <text x="175" y="210" text-anchor="middle" font-size="8">10kΩ</text>
  
  <!-- Connections -->
  <line x1="280" y1="180" x2="300" y2="180" stroke="#ff0000" stroke-width="2"/>
  <line x1="330" y1="180" x2="342" y2="180" stroke="#ff0000" stroke-width="2"/>
  <line x1="350" y1="188" x2="350" y2="280" stroke="#000" stroke-width="2"/>
  
  <line x1="200" y1="220" x2="140" y2="220" stroke="#0000ff" stroke-width="2"/>
  <line x1="160" y1="220" x2="140" y2="220" stroke="#0000ff" stroke-width="2"/>
  <line x1="175" y1="223" x2="175" y2="280" stroke="#000" stroke-width="2"/>
  
  <!-- Labels -->
  <text x="100" y="50" font-size="16" font-weight="bold">ESP32 Button-LED Controller</text>
  <text x="100" y="330" font-size="10">Pin 2: LED Output (through 220Ω resistor)</text>
  <text x="100" y="345" font-size="10">Pin 18: Button Input (with 10kΩ pull-down)</text>
  <text x="100" y="360" font-size="10">GND: Common ground for LED and button</text>
</svg>
