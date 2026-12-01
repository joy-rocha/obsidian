
Os **timers** são contadores digitais acionados por um clock18. Se a frequência for fixa, medem tempo; se contarem eventos de um pino externo, funcionam como contadores18.

- **Tipos de Timers no STM32F407**1920:
    1. **Controle Avançado (TIM1, TIM8)**: 16 bits, 4 canais, geram PWM trifásico de 6 canais com controle de tempo morto (_dead time_)20.
    2. **Uso Geral**:
        - **TIM2 e TIM5**: 32 bits de resolução, 4 canais2021.
        - **TIM3 e TIM4**: 16 bits de resolução, 4 canais2021.
        - **TIM9 a TIM14**: 16 bits, 1 ou 2 canais2022.
    3. **Básicos (TIM6, TIM7)**: 16 bits, sem canais I/O externos; usados como base de tempo simples e disparo (_trigger_ `TRGO`) para DAC/ADC2023.
    4. **Específicos**: _Independent Watchdog_ (12 bits), _Window Watchdog_ (7 bits) e **SysTick** (contador decrescente de 24 bits para SO ou temporização geral)2324.
- **Registradores Essenciais**:
    - **CNT** **(Counter)**: Armazena o valor atual da contagem25.
    - **PSC** **(Prescaler)**: Registrador de 16 bits que divide o clock de entrada pelo fator $(PSC + 1)$25more_horiz.
    - **ARR** **(Auto-Reload Register)**: Define o valor máximo de contagem antes do estouro (_overflow_) e reinício2528.
    - **CCR** **(Capture/Compare Register)**: Armazena o valor comparado com `CNT` para gerar sinais **PWM** ou capturar o tempo de um evento de entrada29.
- **Aplicações Clássicas**:
    - **Modo PWM**: Varia a largura do pulso ajustando o valor de `CCR` em relação ao estouro definido por `ARR`29more_horiz.
    - **Interconexão de Periféricos (TRGO)**: O disparo de estouro do timer pode ser enviado para iniciar conversões no ADC de forma automatizada e sem gastar processamento de CPU3233.