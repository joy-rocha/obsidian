
---

---

### 3. Temporizadores (Timers)

Os **timers** são contadores digitais acionados por um clock. Se a frequência for fixa, medem tempo; se contarem eventos de um pino externo, funcionam como contadores.

- **Tipos de Timers no STM32F407**:
    1. **Controle Avançado (TIM1, TIM8)**: 16 bits, 4 canais, geram PWM trifásico de 6 canais com controle de tempo morto (_dead time_).
    2. **Uso Geral**:
        - **TIM2 e TIM5**: 32 bits de resolução, 4 canais.
        - **TIM3 e TIM4**: 16 bits de resolução, 4 canais.
        - **TIM9 a TIM14**: 16 bits, 1 ou 2 canais.
    3. **Básicos (TIM6, TIM7)**: 16 bits, sem canais I/O externos; usados como base de tempo simples e disparo (_trigger_ `TRGO`) para DAC/ADC.
    4. **Específicos**: _Independent Watchdog_ (12 bits), _Window Watchdog_ (7 bits) e **SysTick** (contador decrescente de 24 bits para SO ou temporização geral).
- **Registradores Essenciais**:
    - **`CNT` (Counter)**: Armazena o valor atual da contagem.
    - **`PSC` (Prescaler)**: Registrador de 16 bits que divide o clock de entrada pelo fator \((PSC + 1)\).
    - **`ARR` (Auto-Reload Register)**: Define o valor máximo de contagem antes do estouro (_overflow_) e reinício.
    - **`CCR` (Capture/Compare Register)**: Armazena o valor comparado com `CNT` para gerar sinais **PWM** ou capturar o tempo de um evento de entrada.
- **Aplicações Clássicas**:
    - **Modo PWM**: Varia a largura do pulso ajustando o valor de `CCR` em relação ao estouro definido por `ARR`.
    - **Interconexão de Periféricos (TRGO)**: O disparo de estouro do timer pode ser enviado para iniciar conversões no ADC de forma automatizada e sem gastar processamento de CPU.

---

💡 Para garantir a sua aprovação amanhã, podemos resolver alguns exercícios práticos de cálculo (ex.: encontrar o valor do registrador ADC/DAC para uma dada tensão ou calcular a frequência do PWM no Timer) ou gerar um **quiz interativo** para testar seus conhecimentos. Qual prefere fazer agora?