**1.** Um microcontrolador possui um conversor digital-analógico (DAC) de **10 bits**, cuja saída opera entre **0 e 5V**.

- **a)** Qual é a resolução, em volts, deste DAC?
    
- **b)** Se o registrador de dados do DAC for carregado com o valor **0xA25**, qual será a tensão de saída?
    

**2.** Sabendo que para uma tensão de entrada de **2,0V** a saída de um ADC de **12 bits** é **0b011100110011**, qual a maior tensão que podemos aplicar na sua entrada sem que haja saturação?

**3.** Um conversor ADC DE **8 bits** é usado para fazer a leitura de um sensor de temperatura que fornece uma tensão de **0 a 3,3V** para uma faixa de temperatura de **25°C a 500°C**. Em um determinado instante, o valor de saída do conversor é **0x89**. Qual a temperatura medida pelo sistema?

**4.** O trecho de código mostrado abaixo é a ISR do Timer 5 do STM32. O timer opera com um clock de **84MHz** e o prescaler foi configurado para divisão por **1200**. O registrador ARR está carregado com o valor **34**. O código é executado a cada estouro do timer e é usado para armazenar amostras do sinal de um sensor conectado a um canal do ADC1 no array `leitura[ ]<!--TgQPHd||||[]-->`. Considerando que as amostras do sinal serão armazenadas durante um intervalo de **15 segundos**, quantos bytes, no mínimo, deve ter o array para armazenar as diferentes amostras digitalizadas pelo ADC?

c

```
TIM5_IRQHandler
{
    uint16_t leitura[pointer] = ADC_GetSingleConversion(ADC1); //lê o valor convertido
    ++pointer;                                               //incrementa o ponteiro do array
    TIM5->SR &= ~TIM_SR_UIF;                                 //limpa a flag de pendência
}
```

Use o código com cuidado.

**5.** Um microcontrolador STM32 está configurado para usar o **TIM2** (timer de 32 bits) em modo de contagem crescente para gerar uma interrupção periódica por estouro. O clock de entrada do módulo do timer está configurado para **42 MHz**, e o prescaler (PSC) do timer foi ajustado para **2999**. O registrador ARR (Auto-Reload Register) foi configurado para **49**.

- **a)** Quantas interrupções serão geradas por segundo?
    
- **b)** Se quisermos gerar uma interrupção a cada **30 ms**, qual o valor do ARR devemos usar, mantendo o clock de entrada do timer e o valor do PSC inalterados?
    

——  

**1.** Qual a maior tensão de saída de um conversor DAC de 12 bits que fornece 3,5V para uma entrada digital de 0xC37?

**2.** O trecho de código mostrado abaixo é utilizado para armazenar as amostras de um sinal de áudio de um canal do ADC do STM32F407 na variável "leitura". Considerando que será feita uma gravação com duração de **2,5 minutos**, responda às seguintes questões:

c

```
while(1)
{
    ADC1->CR2 |= ADC_CR2_SWSTART;        //inicia a conversão
    while(!(ADC1->SR & ADC_SR_EOC));     //aguarda o fim da conversão
    uint16_t leitura[cont] = ADC1->DR;   //faz a leitura do valor convertido
    ++cont;                              //incrementa o ponteiro
    Delay_us(25);                        //aguarda para converter a próxima amostra
}
```

Use o código com cuidado.

- **a)** Qual a taxa de amostragem do sinal de áudio?
    
- **b)** Qual quantidade de memória (em MB) é necessária para armazenar as amostras dessa gravação?
    

**3.** Um conversor ADC deve ser usado para fazer a leitura de um joystick analógico que fornece tensões de 0 a 3.3V. A leitura do joystick deve ser utilizada para controlar, por meio de um sinal PWM, a posição do eixo de um servomotor que pode variar de 0 a 180°.

- **a)** Quantos bits, no mínimo, o conversor ADC deve possuir para permitir variações de posição a cada 0,4°?
    
- **b)** Considerando a resposta do item (a) e sabendo que o eixo do servomotor se encontra na posição 72°, qual o valor de saída do conversor ADC?
    

**4.** Um conversor ADC DE **6 bits** é usado para fazer a leitura de um sensor de temperatura que fornece uma tensão de 0 a 3.3V para uma faixa de temperatura de 20°C a 150°C. Sabendo que em um determinado instante, a temperatura medida pelo sistema é de **80°C** e considerando o erro inerente ao processo de conversão, determine a faixa de temperatura dentro da qual a temperatura real do processo se encontra.

**5.** No esquema da figura abaixo, o **TIMER** é utilizado para gerar um sinal PWM no pino de saída a partir da comparação do seu conteúdo com o do registrador **A**. Quando o **TIMER** é zerado, o pino de saída é levado para o nível lógico alto e permanece assim até que o conteúdo do **TIMER** seja igual ao conteúdo do registrador **A**, quando então o pino é levado para o nível lógico baixo, permanecendo assim até que o **TIMER** atinja o valor máximo de contagem, estourando a contagem e reiniciando o processo. Considere que o valor máximo de contagem é configurado por meio do registrador **MAX_REG**.

- **a)** Quantos bits, no mínimo, deve ter o TIMER para garantir uma frequência de sinal PWM de 40 kHz?
    
- **b)** Qual o valor deve ser gravado no registrador MAX_REG para que a frequência do sinal PWM seja de 40kHz?
    
- **c)** Qual o valor do registrador A para que o _duty cycle_ do sinal PWM seja de 74%?
    

_(Nota visual: Abaixo da questão 5, há um diagrama de blocos mostrando um bloco "Clock 84 MHz" ligado a um bloco "Prescaler ÷3", que por sua vez entra no bloco "TIMER". O bloco "MAX_REG" aponta para o topo do "TIMER". Os blocos "TIMER" e "A" entram em um bloco "COMPARADOR", que tem uma saída identificada como "Pino de saída".)_

---

**1.** Um microcontrolador possui um conversor digital-analógico (DAC) de **10 bits**, cuja saída opera entre **0 e 3,3V**.

- **a)** Qual é a resolução, em volts, deste DAC?
    
- **b)** Se o registrador de dados do DAC for carregado com o valor **0x2FF** (em hexadecimal), qual será a tensão de saída?
    

**2.** Sabendo que para uma tensão de entrada de **5,8V** a saída de um ADC de **12 bits** é **0b100111101011**, qual a maior tensão que podemos aplicar na sua entrada sem que haja saturação?

**3.** Um conversor ADC DE **6 bits** é usado para fazer a leitura de um sensor de temperatura que fornece uma tensão de **0 a 3.3V** para uma faixa de temperatura de **15°C a 200°C**. Em um determinado instante, o valor de saída do conversor é **0x2D**. Qual a temperatura medida pelo sistema?

**4.** O trecho de código mostrado abaixo é a ISR do Timer 5 do STM32. O timer opera com um clock de **84MHz** e o prescaler foi configurado para divisão por **420**. O registrador ARR está carregado com o valor **39**. O código é executado a cada estouro do timer e é usado para armazenar amostras de **12 bits** do sinal de um sensor conectado a um canal do ADC1 no array `leitura[ ]<!--TgQPHd||||[]-->`. Considerando que as amostras do sinal serão armazenadas durante um intervalo de **5 segundos**, quantos bytes, no mínimo, deve ter o array para armazenar as diferentes amostras digitalizadas pelo ADC?

c

```
TIM5_IRQHandler
{
    leitura[pointer] = ADC_GetSingleConversion(ADC1); //lê o valor convertido
    ++pointer;                                        //incrementa o ponteiro do array
    TIM5->SR &= ~TIM_SR_UIF;                          //limpa a flag de pendência
}
```

Use o código com cuidado.

**5.** Um microcontrolador STM32 está configurado para usar o **TIM2** (timer de 32 bits) em modo de contagem crescente para gerar uma interrupção periódica por estouro. O clock de entrada do módulo do timer está configurado para **42 MHz**, e o prescaler (PSC) do timer foi ajustado para **6999**. O registrador ARR (Auto-Reload Register) foi configurado para **49**.

- **a)** Quantas interrupções serão geradas por segundo?
    
- **b)** Se quisermos gerar uma interrupção a cada **50 ms**, qual o valor do ARR devemos usar, mantendo o clock de entrada do timer e o valor do PSC inalterados?
    

---

**1.** Um microcontrolador possui um conversor digital-analógico (DAC) de **16 bits**, cuja saída opera entre **0 e 3,3V**.

- **a)** Qual é a resolução, em volts, deste DAC?
    
- **b)** Se o registrador de dados do DAC for carregado com o valor **0x33FF** (em hexadecimal), qual será a tensão de saída?
    

**2.** O trecho de código mostrado abaixo é utilizado para armazenar as amostras do sinal de um sensor conectado a um canal do ADC do STM32F407 no array `leitura[ ]<!--TgQPHd||||[]-->`. Considerando que o sinal será amostrado durante um intervalo de **2 minutos**, qual o tamanho mínimo, em MB, necessário para armazenar as amostras digitalizadas pelo ADC?

c

```
while(1)
{
    ADC1->CR2 |= ADC_CR2_SWSTART;        //inicia a conversão
    while(!(ADC1->SR & ADC_SR_EOC));     //aguarda o fim da conversão
    uint16_t leitura[cont] = ADC1->DR;   //faz a leitura do valor convertido
    ++cont;                              //incrementa o ponteiro
    Delay_us(50);                        //aguarda para converter a próxima amostra
}
```

Use o código com cuidado.

**3.** Um conversor ADC DE **6 bits** é usado para fazer a leitura de um sensor de temperatura que fornece uma tensão de **0 a 3.3V** para uma faixa de temperatura de **20°C a 180°C**. Em um determinado instante, o valor de saída do conversor é **0x3C**. Qual a temperatura medida pelo sistema?

**4.** Um microcontrolador STM32 está configurado para usar o **TIM2** (timer de 32 bits) em modo de contagem crescente para gerar uma interrupção periódica por estouro. O clock de entrada do módulo do timer está configurado para **42 MHz**, e o prescaler (PSC) do timer foi ajustado para **41999**. O registrador ARR (Auto-Reload Register) foi configurado para **999**.

- **a)** Qual será a frequência da interrupção gerada?
    
- **b)** Se quisermos gerar uma interrupção a cada **50 ms**, quais valores de PSC e ARR poderíamos usar, mantendo PSC e ARR como números inteiros positivos e o clock de entrada do timer inalterado?
    

**5.** Um microcontrolador STM32 está configurado com três fontes de interrupção:

NaN. Timer TIM3 (_Overflow_) — prioridade NVIC = 8;
    
NaN. ADC (_End of Conversion_) — prioridade NVIC = 6;
    
NaN. EXTI0 (botão no pino PA0) — prioridade NVIC = 3.
    

Durante a execução do programa principal, ocorre a seguinte sequência de eventos, com um intervalo de **3 µs** entre eles:

NaN. O botão em PA0 é pressionado, gerando a interrupção EXTI0;
    
NaN. O Timer TIM3 atinge o valor de _overflow_, gerando sua interrupção;
    
NaN. O ADC conclui uma conversão e aciona sua interrupção.
    

- **a)** Considerando que cada ISR dura **5 µs**, explique como ocorrerá o atendimento dessas interrupções, considerando os aspectos de preempção e prioridade.
    
- **b)** Em quanto tempo, após a ocorrência da primeira interrupção, o processador estará livre para executar o programa principal (desconsidere o tempo entre trocas de contexto do processador)?
    

**1.** Um microcontrolador possui um conversor digital-analógico (DAC) de **10 bits**, cuja saída opera entre **0 e 5V**.

- **a)** Qual é a resolução, em volts, deste DAC?
    
- **b)** Se o registrador de dados do DAC for carregado com o valor **0xA25**, qual será a tensão de saída?
    

**2.** Sabendo que para uma tensão de entrada de **2,0V** a saída de um ADC de **12 bits** é **0b011100110011**, qual a maior tensão que podemos aplicar na sua entrada sem que haja saturação?

**3.** Um conversor ADC DE **8 bits** é usado para fazer a leitura de um sensor de temperatura que fornece uma tensão de **0 a 3,3V** para uma faixa de temperatura de **25°C a 500°C**. Em um determinado instante, o valor de saída do conversor é **0x89**. Qual a temperatura medida pelo sistema?

**4.** O trecho de código mostrado abaixo é a ISR do Timer 5 do STM32. O timer opera com um clock de **84MHz** e o prescaler foi configurado para divisão por **1200**. O registrador ARR está carregado com o valor **34**. O código é executado a cada estouro do timer e é usado para armazenar amostras do sinal de um sensor conectado a um canal do ADC1 no array `leitura<!--TgQPHd||||[]-->`. Considerando que as amostras do sinal serão armazenadas durante um intervalo de **15 segundos**, quantos bytes, no mínimo, deve ter o array para armazenar as diferentes amostras digitalizadas pelo ADC?

c

```
TIM5_IRQHandler
{
    uint16_t leitura[pointer] = ADC_GetSingleConversion(ADC1); //lê o valor convertido
    ++pointer;                                               //incrementa o ponteiro do array
    TIM5->SR &= ~TIM_SR_UIF;                                 //limpa a flag de pendência
}
```

Use o código com cuidado.

**5.** Um microcontrolador STM32 está configurado para usar o **TIM2** (timer de 32 bits) em modo de contagem crescente para gerar uma interrupção periódica por estouro. O clock de entrada do módulo do timer está configurado para **42 MHz**, e o prescaler (PSC) do timer foi ajustado para **2999**. O registrador ARR (Auto-Reload Register) foi configurado para **49**.

- **a)** Quantas interrupções serão geradas por segundo?
    
- **b)** Se quisermos gerar uma interrupção a cada **30 ms**, qual o valor do ARR devemos usar, mantendo o clock de entrada do timer e o valor do PSC inalterados?
    

---