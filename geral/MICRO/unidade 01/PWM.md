
### 1. Os valores são universais? Podem mudar?

**A resposta é: Depende!**

- **Na maioria das questões de prova (e em servos analógicos reais como o SG90)**: A frequência padrão de controle é **50 Hz** (período de 20 ms), com pulsos em nível alto variando de **500 µs (0°)** a **2500 µs (180°)**.
- **E se o professor mudar os valores na prova?** Por isso **você não deve apenas memorizar os números, mas sim o método da Regra de Três**! O raciocínio é uma interpolação linear simples que funciona para qualquer especificação.

---

### 🧠 O Método Universal em 4 Passos (Macetão para Servomotores)

Dada qualquer questão de servomotor com leitura por microcontrolador, siga esta receita infalível:

#### **Passo 1: Descobrir o Período Total da Onda (\(T\))**

A frequência fornecida nos diz quantos ciclos acontecem em 1 segundo. \[\text{Período } T = \frac{1}{f}\]

- Se \(f = 50\text{ Hz}\): \[T = \frac{1}{50\text{ s}} = 0,02\text{ s} = 20\text{ ms} = \mathbf{20.000\ \mu\text{s}}\]

---

#### **Passo 2: Calcular o Tempo em Nível Alto (\(t_{high}\)) para o Ângulo Desejado (\(\theta\))**

O tempo em nível alto varia proporcionalmente ao ângulo do eixo. A fórmula geral da reta (regra de três) é:

\[t_{high} = t_{min} + \left( \frac{t_{max} - t_{min}}{\theta_{max} - \theta_{min}} \right) \times (\theta - \theta_{min})\]

- **Com os dados padrão da prova** (\(t_{min} = 500\ \mu\text{s}\) em \(0^\circ\) e \(t_{max} = 2500\ \mu\text{s}\) em \(180^\circ\)):
    - A variação total de tempo é \(2500 - 500 = 2000\ \mu\text{s}\).
    - A variação de ângulo é \(180^\circ - 0^\circ = 180^\circ\).
    - Variação por grau: \(\frac{2000}{180} = 11,111\ \mu\text{s/degree}\).

\[\mathbf{t_{high} = 500 + \left( \frac{2000}{180} \right) \times \theta}\]

---

#### **Passo 3: Calcular o Tempo em Nível Baixo (\(t_{low}\))**

Como a onda completa dura o período total \(T = 20.000\ \mu\text{s}\), a parte desativada (0V) é o que sobra:

\[\mathbf{t_{low} = T - t_{high} = 20.000 - t_{high}}\]

---

#### **Passo 4: A Pegadinha do Código de Leitura (Os Valores de \(Y\))**

Na prova, o programa do microcontrolador B lê a linha do servomotor com este trecho de código:

```
while(1)
{
    int X = 0;
    while(!GPIO_Read_Pin(GPIOC, PIN_2)) // enquanto a leitura for 0V (Nível Baixo)
    {
        Delay_us(1);
        ++X;
    }
    int Y = X;
}
```

- **A Pegadinha do Negação (`!`)**: O operador `!` inverte o nível lógico do pino. Quando o pino está em **0V (Nível Baixo)**, `!0 == 1` (Verdadeiro), fazendo o laço `while` rodar e incrementar `X` a cada 1 µs. O laço mede a **duração do Nível Baixo (\(t_{low}\))**!
- **Por que a questão pede DOIS valores possíveis para a variável \(Y\)?**
    1. **Se a medição começar durante o Nível Baixo (0V)**: O código conta toda a duração da fase desativada da onda. Portanto, **\(Y = t_{low}\)**.
    2. **Se a medição testar a condição enquanto o sinal já estiver em Nível Alto (3,3V)**: A condição `!1 == 0` dá FALSO logo de início. O laço `while` não roda nenhuma vez, `X` permanece `0`, e a atribuição `Y = X` armazena **\(Y = 0\)**.

> 💡 **Gabarito Universal de Prova**: Os dois possíveis valores da variável \(Y\) serão sempre **\(0\)** e **\(t_{low}\)**!

---

### 📝 Aplicando no Exemplo Prático da Prova 1 (\(\theta = 130^\circ\))

1. **Passo 1**: \(T = 20.000\ \mu\text{s}\) (pois \(f = 50\text{ Hz}\)).
2. **Passo 2**: \(t_{high} = 500 + \left( \frac{2000}{180} \right) \times 130 = 500 + 1444,44 = \mathbf{1944,44\ \mu\text{s}}\).
3. **Passo 3**: \(t_{low} = 20.000 - 1944,44 = \mathbf{18.055,56\ \mu\text{s}}\) (ou \(\approx 18.056\ \mu\text{s}\)).
4. **Passo 4**: Os dois possíveis valores da variável \(Y\) são **\(0\)** e **\(18.056\)** (ou \(18.055\)).

---

# 📑 SIMULADO DE MICROCONTROLADORES (STM32F407)

---

### 🟢 MÓDULO 1: Boot, Reset e Clock

#### **Questão 1 (Sequência de Boot e Inicialização)**

Sobre a sequência de inicialização e a configuração de _boot_ do STM32F407:

1. Quais devem ser os níveis lógicos nos pinos **`BOOT0`** e **`BOOT1`** para que o microcontrolador execute o código gravado na **Memória Flash** interna após um _reset_?
2. Descreva os 2 passos executados **automaticamente pelo hardware** no momento em que a CPU lê os endereços `0x0000 0000` e `0x0000 0004` da memória Flash antes de chamar a função `main()`.

#### **Questão 2 (Cálculo da Árvore de Clock e PLL)**

Um projetista precisa configurar o sistema de clock do STM32F407 para gerar um sinal **`SYSCLK` de exatamente 168 MHz** e um clock **`S2` de 48 MHz** para a interface USB, utilizando um cristal externo **`HSE` de 12 MHz**. Sabendo que a fórmula do multiplicador PLL é: \[SYSCLK = \left(\frac{f_{HSE}}{PLL_M}\right) \times \frac{PLL_N}{PLL_P}\] \[S2 = \left(\frac{f_{HSE}}{PLL_M}\right) \times \frac{PLL_N}{PLL_Q}\]

Sabendo que a frequência na entrada do bloco PLL (após a divisão por `PLL_M`) deve ser configurada em **2 MHz**, determine os valores inteiros dos parâmetros: a) **`PLL_M`** b) **`PLL_N`** c) **`PLL_P`** d) **`PLL_Q`**

---

### 🟡 MÓDULO 2: GPIOs e Escovação de Bits em C

#### **Questão 3 (Configuração por Registradores e Mascaramento)**

Escreva o trecho de código em C (utilizando ponteiros diretos de estrutura `GPIOD->...`) para configurar o pino **PD11** como **Saída Digital Push-Pull**, com velocidade **High Speed**, utilizando resistor de **Pull-Up interno**. _Atenção: Seu código deve utilizar a técnica de mascaramento seguro (`&= ~` e `|=`) para não alterar a configuração de nenhum outro pino da porta D._

#### **Questão 4 (Manipulação Atômica de Bits via `BSRR`)**

Um circuito possui um botão conectado ao pino **PE4** (com resistor de Pull-up ativo) e um LED conectado ao pino **PE12** (ligado em lógica direta ao terra). Escreva a função `main()` em C contendo um laço infinito `while(1)` que lê o estado do botão no registrador **`IDR`** e:

- Liga o LED em **PE12** via registrador **`BSRR`** quando o botão for pressionado (0V).
- Desliga o LED em **PE12** via registrador **`BSRR`** quando o botão estiver solto (3,3V). _(Proibido utilizar o registrador `ODR` para modificar o LED)._

---

### 🔴 MÓDULO 3: Interrupções, NVIC e EXTI

#### **Questão 5 (Mapeamento de Interrupção Externa EXTI)**

Deseja-se configurar o pino **PD9** para gerar uma interrupção externa sempre que houver uma transição de **borda de descida** (botão pressionado).

1. Qual registrador do módulo **`SYSCFG`** e quais bits específicos devem ser modificados para selecionar a porta **GPIOD** na linha **EXTI9**?
2. Qual é o **nome exato da função ISR** que deverá ser declarada no código C para atender a essa interrupção na Tabela de Vetores?
3. Qual instrução em C é **obrigatória** de ser executada dentro da ISR para evitar que o microcontrolador entre em _loop_ infinito de interrupção?

#### **Questão 6 (Arquitetura e Salvamento de Contexto no Cortex-M4)**

No atendimento a uma interrupção (_Hardware Stacking_):

1. Em qual estrutura de memória e sob indicação de qual registrador o valor antigo do **`PC` (Program Counter)** é armazenado?
2. O que acontece com o registrador **`LR` (Link Register)** no exato instante em que a interrupção é aceita pela CPU?
3. Como a CPU sabe que deve desempilhar os registradores da RAM de volta para o núcleo ao chegar ao final da função ISR?

---

### 🔵 MÓDULO 4: PWM, Timers e Servomotores

#### **Questão 7 (Modelo A — Sincronismo de Brilho dos LEDs)**

Dois microcontroladores STM32 geram sinais PWM para controlar o brilho de dois LEDs independentes através dos laços de código abaixo:

```
// Programa 1 (STM32 #1) - LED 1
while(1) {
    GPIOA->ODR |= (1 << 2);
    Delay_us(t1);
    GPIOA->ODR &= ~(1 << 2);
    Delay_us(2000 - t1);
    t1 += 50;
    if(t1 > 2000) t1 = 0;
}

// Programa 2 (STM32 #2) - LED 2
while(1) {
    GPIOB->ODR |= (1 << 5);
    Delay_us(t2);
    GPIOB->ODR &= ~(1 << 5);
    Delay_us(5000 - t2);
    t2 += 25;
    if(t2 > 5000) t2 = 0;
}
```

Nessas condições, responda: a) Qual é a frequência (em Hz) do sinal PWM do **Programa 1** e do **Programa 2**? b) Quanto tempo dura o ciclo completo de rampa (do brilho 0% até atingir o 1º pico de 100%) de cada LED? c) Em quanto tempo (em segundos ou milissegundos), após a partida simultânea dos programas, os dois LEDs atingirão o **brilho máximo (100%) juntos pela primeira vez**?

---

#### **Questão 8 (Modelo B — Leitura de Ângulo do Servomotor)**

Um servomotor opera na frequência de **50 Hz** (período de 20 ms). Sabendo que um pulso de **500 µs** posiciona o eixo em **0°** e um pulso de **2500 µs** posiciona o eixo em **180°**. O eixo do servomotor é travado na posição de **72°** pelo STM32 A. O pino de sinal é conectado simultaneamente ao pino **PC2** do STM32 B, que executa o seguinte programa de medição:

```
while(1) {
    int X = 0;
    while(!GPIO_Read_Pin(GPIOC, PIN_2)) {
        Delay_us(1);
        ++X;
    }
    int Y = X;
}
```

Calcule: a) O tempo em nível alto (\(t_{high}\)) do pulso gerado para o ângulo de **72°**. b) O tempo em nível baixo (\(t_{low}\)) do sinal. c) Quais os **dois possíveis valores da variável `Y`** lidos pelo STM32 B após mais de 1 segundo de execução?

---

#### **Questão 9 (Modelo C — Análise de Onda PWM por Instruções de Código)**

Considere que um microcontrolador STM32 opera com um clock interno de **16 MHz** (1 ciclo de instrução = 0,0625 µs). Um pino digital executa continuamente o trecho de código abaixo:

```
while(1) {
    GPIOC->ODR |= (1 << 3);   // Liga
    GPIOC->ODR |= (1 << 3);   // Mantém ligado
    GPIOC->ODR &= ~(1 << 3);  // Desliga
    GPIOC->ODR &= ~(1 << 3);  // Mantém desligado
    GPIOC->ODR &= ~(1 << 3);  // Mantém desligado
}
```

Desprezando o atraso de salto do laço `while`, responda: a) Qual o pino de I/O utilizado? b) Qual é a duração do tempo em nível alto (\(t_1\)) e do tempo em nível baixo (\(t_2\)) em microssegundos? c) Qual a frequência (em kHz) e o _Duty Cycle_ (%) do sinal PWM resultante?

---

Pode resolver no seu tempo! Quando quiser conferir ou tirar dúvidas de alguma questão específica, é só mandar a sua resposta aqui que fazemos a correção detalhada.

🧠 Se quiser, posso gerar um gabarito comentado passo a passo para você conferir depois que terminar de resolver.