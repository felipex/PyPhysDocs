# Básicos do MicroPython para ESP32

O MicroPython traz a simplicidade e poder do Python para microcontroladores. Este guia cobre os fundamentos do MicroPython especificamente para desenvolvimento ESP32, incluindo sintaxe, módulos integrados e interação com hardware.

## O que é MicroPython?

MicroPython é uma implementação eficiente e enxuta do Python 3 projetada para microcontroladores e sistemas embarcados. Fornece a maioria dos recursos padrão do Python enquanto adiciona capacidades específicas de hardware.

### Recursos Principais

- **Compatibilidade Python 3**: Sintaxe e semântica familiar
- **REPL Interativo**: Execução e teste de código em tempo real
- **Abstração de Hardware**: APIs simples para GPIO, ADC, PWM, etc.
- **Módulos Integrados**: Network, time, math e muito mais
- **Eficiência de Memória**: Otimizado para ambientes restritos

## Começando com o REPL

O REPL (Read-Eval-Print Loop) é sua interface principal para desenvolvimento MicroPython:

### Conectando ao REPL

Usando seu terminal ou IDE favorito:

```bash
# Usando screen (Linux/macOS)
screen /dev/ttyUSB0 115200

# Usando PuTTY (Windows)
# Configure tipo de conexão para Serial, velocidade 115200
