# LEDs e Controle de LED com ESP32

LEDs (Diodos Emissores de Luz) são componentes fundamentais para feedback visual, indicação de status e efeitos de iluminação em projetos de computação física. Este guia abrangente cobre controle básico de LED até técnicas avançadas com ESP32 e MicroPython.

## Básicos do LED

LEDs são dispositivos semicondutores que emitem luz quando corrente flui através deles na direção direta. Entender as características do LED é crucial para implementação adequada.

### Especificações do LED

| Parâmetro | Valores Típicos |
|-----------|------------------|
| Tensão Direta | Vermelho: 1.8-2.2V, Azul/Verde/Branco: 3.0-3.4V |
| Corrente Direta | 20mA (máximo), 10-15mA (recomendado) |
| Vida Útil | 50.000+ horas |
| Eficiência | Alta (maior parte da energia convertida em luz) |
| Tempo de Resposta | Nanossegundos (liga/desliga instantâneo) |

```mermaid
graph TB
    LED[LED Circuit] --> CURRENT[Current Limiting]
    LED --> POLARITY[Polarity Important]
    LED --> VOLTAGE[Voltage Drop]
    
    CURRENT --> RESISTOR[Resistor Required<br/>R = (Vcc - Vf) / If]
    POLARITY --> ANODE[Long leg = Anode (+)]
    POLARITY --> CATHODE[Short leg = Cathode (-)]
    VOLTAGE --> FORWARD[Forward Voltage Drop<br/>Must be overcome]
