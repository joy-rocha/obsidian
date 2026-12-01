
#  Conversor Analógico-Digital (ADC)

O **ADC** faz o caminho inverso do DAC: mede uma tensão analógica contínua e a transforma em um código digital binário.

- **No STM32F407**:
    - Possui **3 conversores de aproximação sucessiva** (**ADC1**, **ADC2** e **ADC3**) de **12 bits**.
    - Conectados ao barramento **APB2**.
    - **19 canais multiplexados**: 16 entradas externas nos pinos GPIO, 2 canais internos (sensor de temperatura no canal 16 e tensão de referência \(V_{REFINT}\) no canal 17) e o canal \(V_{BAT}\).
    - Resolução selecionável: **12, 10, 8 ou 6 bits**.
- **Resolução e Cálculo de Conversão**:
    - **Resolução básica (para 12 bits e faixa \(0-3,3\text{ V}\))**: $$\text{Resolução} = \frac{3,3\text{ V}}{2^{12} - 1} = \frac{3,3\text{ V}}{4095} \approx 0,805\text{ mV}$$
    - **Código de Saída Digital**: $$\text{ADC}_{\text{output}} = \text{round}\left[ \frac{V_{in}}{V_{ref}} \times (2^N - 1) \right]$$
- **Modos de Conversão**:
    - **Canal Único ou Varredura (_Scan_)**: Converte apenas um pino ou uma sequência de até 16 canais (configurada nos registradores `SQR1-SQR3`).
    - **Modo Simples (_Single_) ou Contínuo (_Continuous_)**: Faz a leitura uma única vez ou repete em loop automaticamente.
    - **Sinais de Disparo**: A conversão pode ser iniciada por software ou por disparos externos (como o estouro de um Timer via sinal `TRGO`).
    - **Tempo de Conversão (\(T_{conv}\))**: Depende do tempo de amostragem configurado (`SMPR`) mais 12 ciclos de clock do \(ADCCLK\): $$T_{conv} = \text{tempo de amostragem} + 12\text{ ciclos}$$

---
