
### 📝 **Simulado de Prova Final — Unidade 2 (STM32F407)**

#### **Questão 1 — DAC: Alinhamento de Dados e Faixa de Tensão**

Um conversor Digital-Analógico (DAC) de 12 bits do STM32F407 opera com tensão de referência de \(0\text{ a }3,3\text{ V}\) no pino PA4.

- **a)** O programador deseja carregar o registrador com o código correspondente a uma saída de \(2,948\text{ V}\). Sabendo que a aplicação utiliza **alinhamento à esquerda de 12 bits** no registrador de 16 bits `DHR12L1`, qual é o valor em hexadecimal que deve ser escrito diretamente nessa variável de 16 bits pelo software?
- **b)** Um sistema de controle precisa que a tensão analógica na saída do DAC varie continuamente na faixa de \(0,5\text{ V}\) até \(2,8\text{ V}\). Qual é a variação no número de contagens (diferença entre o código digital máximo e mínimo) no registrador `DOR1` correspondente a essa faixa de tensão?

---

#### **Questão 2 — Timer + ADC + Consumo de Memória RAM**

Um microcontrolador STM32F407 utiliza o **TIM3** (alimentado por um clock de **84 MHz**) para disparar periodicamente o **ADC1** no modo de conversão simples de 12 bits. O registrador prescaler do timer foi configurado com **`PSC = 4199`** e o registrador auto-reload foi carregado com **`ARR = 99`**. A rotina de interrupção armazena cada amostra convertida em um array de dados declarado no C como `uint16_t buffer[ ]`.

- **a)** Qual é a taxa de amostragem do sistema (frequência de conversões do ADC em Hz)?
- **b)** Considerando que o sistema fará uma aquisição contínua durante **3,5 minutos**, quantos **kB** de memória RAM (considerando \(1\text{ kB} = 1024\text{ Bytes}\)), no mínimo, devem ser reservados para o array de armazenamento sem que haja estouro de memória?

---

#### **Questão 3 — ADC: Escalonamento de Sensor com Offset e Saturação**

Um conversor ADC de **10 bits** (faixa de entrada de \(0\text{ a }3,3\text{ V}\)) é utilizado para ler a saída de um sensor industrial de pressão. O sensor possui uma resposta linear que fornece **0,3 V para -50 kPa** e **3,0 V para +250 kPa**.

- **a)** Se o registrador de dados do ADC (`ADC1->DR`) retornar o valor em hexadecimal **`0x280`**, qual é a pressão real medida pelo sistema em kPa?
- **b)** Qual é a resolução do sistema em **kPa por LSB** (ou seja, qual a variação de pressão correspondente ao incremento de 1 unidade digital no ADC)?
- **c)** Se a tubulação sofrer um pico de pressão de **+300 kPa**, qual valor numérico estará gravado no registrador do ADC? Explique o comportamento físico do conversor nessa condição.

---

#### **Questão 4 — Projeto de Timer (16 bits vs 32 bits)**

Um engenheiro precisa projetar uma base de tempo periódica de exatamente **400 ms** em um STM32F407 operando com clock de **84 MHz**.

- **a)** Se o projeto utilizar o **TIM4** (timer de 16 bits), explique por que é impossível obter essa temporização mantendo `PSC = 0` (prescaler sem divisão).
- **b)** Mantendo o **TIM4** (16 bits) a 84 MHz, determine um valor inteiro válido para o registrador **`PSC`** e o respectivo valor para o registrador **`ARR`** que garantam a interrupção a cada 400 ms exatamente, sem estourar o limite de 16 bits (\(ARR \le 65535\)).
- **c)** Se o projeto for alterado para utilizar o **TIM2** (timer de 32 bits) com clock de 84 MHz e o registrador **`PSC`** for gravado com o valor **4199**, qual valor deve ser carregado no registrador **`ARR`** para gerar a interrupção a cada 400 ms?

---

#### **Questão 5 — Timer em Modo PWM: Frequência, Resolução e Duty Cycle**

O módulo **TIM5** de um STM32F407 (clock de **84 MHz**) está configurado no modo PWM 1 com contagem crescente para controlar a intensidade de uma carga. Deseja-se obter uma frequência de sinal PWM de exatamente **4 kHz** e permitir o ajuste de _duty cycle_ com uma resolução de **0,1%** (ou seja, 1000 passos discretos de ajuste entre 0,0% e 100,0%).

- **a)** Qual valor deve ser gravado no registrador **`ARR`** para garantir a resolução de 1000 passos de _duty cycle_?
- **b)** Mantendo o valor de `ARR` do item (a), qual valor deve ser gravado no registrador **`PSC`** para que a frequência do PWM seja de exatamente 4 kHz?
- **c)** Se o sistema precisar definir o _duty cycle_ da saída em **38,4%**, qual valor inteiro deve ser gravado no registrador de captura/comparação **`CCR3`**?

---
