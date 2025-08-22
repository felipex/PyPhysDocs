# Development Tools for ESP32

This guide covers essential development tools for ESP32 and MicroPython programming, from code editors to hardware debugging tools.

## Code Editors and IDEs

### Thonny (Recommended for Beginners)
- **Best for**: Learning MicroPython, beginners
- **Features**: Built-in MicroPython support, simple interface
- **Installation**: Download from thonny.org
- **ESP32 Setup**: Automatic device detection and REPL

### Visual Studio Code
- **Best for**: Advanced development, professional projects
- **Features**: Extensions, debugging, Git integration
- **ESP32 Extensions**: MicroPython, Pymakr
- **Setup**: Install Python and MicroPython extensions

### PyCharm
- **Best for**: Large projects, professional development
- **Features**: Advanced debugging, code analysis
- **MicroPython Plugin**: Available in marketplace
- **Setup**: Configure MicroPython interpreter

## Terminal Tools

### esptool.py
Flash firmware and manage ESP32:
```bash
# Install esptool
pip install esptool

# Flash MicroPython firmware
esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash -z 0x1000 firmware.bin

# Erase flash
esptool.py --chip esp32 --port /dev/ttyUSB0 erase_flash
```

### ampy
File management for MicroPython:
```bash
# Install ampy
pip install adafruit-ampy

# Upload file
ampy --port /dev/ttyUSB0 put main.py

# Download file
ampy --port /dev/ttyUSB0 get boot.py

# List files
ampy --port /dev/ttyUSB0 ls
```

### rshell
Remote shell for MicroPython:
```bash
# Install rshell
pip install rshell

# Connect to ESP32
rshell --port /dev/ttyUSB0

# Copy files
cp main.py /pyboard/

# Enter REPL
repl
```

## Serial Communication

### PuTTY (Windows)
- **Connection Type**: Serial
- **Speed**: 115200 baud
- **Port**: Check Device Manager

### screen (Linux/macOS)
```bash
# Connect to ESP32
screen /dev/ttyUSB0 115200

# Exit screen: Ctrl+A, then K
```

### minicom (Linux)
```bash
# Install minicom
sudo apt install minicom

# Configure and connect
sudo minicom -s
```

## Hardware Tools

### Multimeter
**Essential for**:
- Voltage measurements
- Continuity testing
- Current monitoring
- Component testing

### Logic Analyzer
**Useful for**:
- I2C/SPI debugging
- Timing analysis
- Protocol verification
- Signal quality check

### Oscilloscope
**Advanced debugging**:
- Analog signal analysis
- PWM verification
- Noise analysis
- Timing measurements

## Online Tools

### Circuit Simulators
- **Wokwi**: ESP32-specific simulation
- **Tinkercad**: Arduino-compatible circuits
- **Falstad**: Circuit analysis and simulation

### Code Sharing
- **GitHub**: Version control and collaboration
- **Gist**: Quick code snippets
- **Pastebin**: Temporary code sharing

### Documentation
- **ESP32 Technical Reference**: Official hardware docs
- **MicroPython Docs**: Language reference
- **Pinout Diagrams**: Pin reference charts

## Setting Up Development Environment

### Windows Setup
1. **Install Python**: Download from python.org
2. **Install CP210x Drivers**: For ESP32 USB communication
3. **Install Thonny**: Easiest MicroPython IDE
4. **Flash MicroPython**: Use esptool or Thonny

### macOS Setup
1. **Install Homebrew**: Package manager
2. **Install Python**: `brew install python3`
3. **Install Tools**: `pip3 install esptool ampy`
4. **Configure IDE**: Install preferred editor

### Linux Setup
1. **Install Python**: Usually pre-installed
2. **Add User to dialout**: `sudo usermod -a -G dialout $USER`
3. **Install Tools**: `pip3 install esptool ampy thonny`
4. **Reboot**: To apply group changes

## Project Organization

### File Structure
```
esp32-project/
├── main.py          # Main application code
├── boot.py          # Boot configuration
├── lib/             # Custom libraries
│   ├── sensors.py
│   └── wifi_manager.py
├── config/          # Configuration files
│   └── settings.json
└── docs/            # Documentation
    └── README.md
```

### Version Control
```bash
# Initialize Git repository
git init

# Add files
git add .

# Commit changes
git commit -m "Initial ESP32 project"

# Connect to GitHub
git remote add origin <repository-url>
git push -u origin main
```

## Debugging Techniques

### Print Debugging
```python
# Add debug prints
print(f"Sensor value: {sensor.read()}")
print(f"WiFi connected: {wlan.isconnected()}")

# Use different levels
DEBUG = True

def debug_print(msg):
    if DEBUG:
        print(f"DEBUG: {msg}")
```

### Exception Handling
```python
try:
    sensor.read()
except OSError as e:
    print(f"Sensor error: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
```

### Memory Monitoring
```python
import gc

# Check free memory
print(f"Free memory: {gc.mem_free()} bytes")

# Force garbage collection
gc.collect()
```

## Performance Optimization

### Code Optimization
- Use local variables instead of globals
- Minimize imports in loops
- Use generators for large datasets
- Profile code execution time

### Memory Management
- Pre-allocate buffers when possible
- Use `const()` for constants
- Delete unused objects
- Regular garbage collection

### Power Optimization
- Use deep sleep modes
- Optimize WiFi usage
- Reduce CPU frequency when possible
- Turn off unused peripherals

## Common Development Workflow

1. **Plan**: Design circuit and code structure
2. **Simulate**: Test in Wokwi or Tinkercad
3. **Prototype**: Build on breadboard
4. **Code**: Write and test incrementally
5. **Debug**: Use serial output and tools
6. **Optimize**: Improve performance and reliability
7. **Document**: Write clear documentation
8. **Deploy**: Flash to final hardware

Choose tools that match your experience level and project requirements. Start simple and gradually adopt more advanced tools as your skills develop!