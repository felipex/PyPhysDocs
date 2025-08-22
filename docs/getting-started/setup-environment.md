# Setting Up Your Development Environment

This guide will help you set up everything needed to start developing with ESP32 and MicroPython, whether you're using physical hardware or simulators.

## Hardware Setup

### Required Hardware

!!! info "Minimum Requirements"
    - **ESP32 Development Board** (ESP32-DevKitC, NodeMCU-32S, or similar)
    - **USB Cable** (usually USB-A to micro-USB)
    - **Computer** with Windows, macOS, or Linux

### Recommended Hardware

For following all examples in this guide:

- **Breadboard** (half-size or full-size)
- **Jumper wires** (male-to-male, male-to-female)
- **Resistors** (220Ω, 1kΩ, 10kΩ)
- **LEDs** (various colors)
- **Push buttons**
- **Basic sensors** (DHT22, LDR, ultrasonic sensor)

### ESP32 Board Selection

Popular ESP32 development boards include:

| Board | Features | Best For |
|-------|----------|----------|
| ESP32-DevKitC | Basic, affordable | Learning, prototyping |
| ESP32-WROVER-KIT | More RAM, camera support | Advanced projects |
| NodeMCU-32S | Breadboard-friendly | Prototyping |
| ESP32-CAM | Built-in camera | IoT vision projects |

## Software Setup

### 1. Install Python

MicroPython development tools require Python 3.6 or newer.

=== "Windows"
    1. Download Python from [python.org](https://www.python.org/downloads/)
    2. During installation, check "Add Python to PATH"
    3. Verify installation:
    ```cmd
    python --version
    pip --version
    ```

=== "macOS"
    ```bash
    # Using Homebrew (recommended)
    brew install python3
    
    # Verify installation
    python3 --version
    pip3 --version
    ```

=== "Linux (Ubuntu/Debian)"
    ```bash
    sudo apt update
    sudo apt install python3 python3-pip
    
    # Verify installation
    python3 --version
    pip3 --version
    ```

### 2. Install esptool

ESPTool is used for flashing firmware to the ESP32:

```bash
pip install esptool
