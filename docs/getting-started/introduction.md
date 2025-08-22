# Introdução à Computação Física

Computação física é a arte de criar sistemas interativos que podem sentir e responder ao mundo físico. Combinando microcontroladores, sensores e atuadores, podemos construir dispositivos que conectam os mundos digital e físico.

## O que é Computação Física?

Computação física envolve:

- **Sensoriamento**: Lendo dados do ambiente (temperatura, luz, movimento)
- **Processamento**: Tomando decisões baseadas nos dados dos sensores
- **Atuação**: Controlando saídas físicas (luzes, motores, displays)
- **Comunicação**: Compartilhando dados com outros dispositivos ou internet

```mermaid
graph LR
    A[Sensors] --> B[Microcontroller]
    B --> C[Actuators]
    B --> D[Communication]
    D --> E[Cloud/Internet]
