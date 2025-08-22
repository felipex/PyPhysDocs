# MicroPython Basics for ESP32

MicroPython brings the simplicity and power of Python to microcontrollers. This guide covers MicroPython fundamentals specifically for ESP32 development, including syntax, built-in modules, and hardware interaction.

## What is MicroPython?

MicroPython is a lean and efficient implementation of Python 3 designed for microcontrollers and embedded systems. It provides most of Python's standard features while adding hardware-specific capabilities.

### Key Features

- **Python 3 compatibility**: Familiar syntax and semantics
- **Interactive REPL**: Real-time code execution and testing
- **Hardware abstraction**: Simple APIs for GPIO, ADC, PWM, etc.
- **Built-in modules**: Network, time, math, and more
- **Memory efficiency**: Optimized for constrained environments

## Getting Started with the REPL

The REPL (Read-Eval-Print Loop) is your primary interface for MicroPython development:

### Connecting to REPL

Using your favorite terminal or IDE:

```bash
# Using screen (Linux/macOS)
screen /dev/ttyUSB0 115200

# Using PuTTY (Windows)
# Set connection type to Serial, speed to 115200
