
gpios tem 4 **MODOS DE OPERAÇÃO**:

- entrada digital: lê o nível de tensão externo.
- saida, digital: controla diretamente a tensão que sai pelo pino
- função analógica: desliga todo o sistema digital para que o pino seja obrigado a trabalhar com sinais analógicos
- função alternativa: a CPU deixa de ser o responsável do pino e ele passa a ser controlado por algum periférico interno do micro (tipo USART, SPI, I2C ou um Timer)

código função 0b00 entrada (padrão) ob01 saída ob10 função alternativa ob11 modo analógico

---

**CARACTERÍSTICAS:**

• o micro tem seus pinos agrupado em portas 5 no total nomeadas por letras (GPIOA, GPIOB, ..., GPIOE), cada porta é composta por 16 pinos que podem ser configurados e controlados simultaneamente os pinos de uma mesma porta

• Modos de entrada: flutuante ou com resistores de pull-up/down;
	- **entrada flutuante**: o pino não é conectado a nada e quando ta solto lê ruidos, quando é usado capta tensão externa com precisão
    - **puul-up / pull-down**: up mantém o nível padrão do pino em alto (3.3v) e o down mantém o padrão do pino em nível baixo (0v, muito usado em botões)

• Modos de saída: push-pull ou dreno aberto, com ou sem resistores de pull-up/down;
	- push - pull: dois transistores que  trabalham juntos um joga a tensão ao máximo e outro pra zero

• Seleção de velocidade para cada pino para minimizar a geração de ruídos e emissões eletromagnéticas. Ou seja, controle de borda, evita ruídos e interferência controlando quão rápido a tensão sobe de 0V para 3.3V (ou desce).

• Funções analógicas (entrada e saída); e funções alternativas

---
**REGISTRADORES DE CONFIGURAÇÃO DE UM PORTA GPIO**

_ESTADO PADRÃO DE UM PINO: entrada 

**MODER**: registrador de modo define o modo de operação de um pino (Entrada, Saída, Alternativo, Analógico)

**OTYPER**: registrador que escolhe o tipo de saída (temos 2 tipos de saída: Push-Pull ou Open-Drain)

**OSPEEDR**: registrador que controla a velocidade que a saída vai usar (Velocidade da borda: Low a Very High)

**PUPDR**: resistores internos (Nenhum, Pull-up ou Pull-down. Todos estes registradores são de 32 bits)

---

ATENÇÃO: Para não apagar configurações anteriores ao definir o modo de um pino utilize o '|=' em vez de apenas '=' para ele considerar as configurações anteriores.

GPIOB -> MODER = ob01<< 8

```
isto diz que no registrador de modo vamos configurar como saída a partir do bit 8 (inclui o 8), que seria o pino pB4 (B pq estamos usando o GPIOB)
estes sinais de menos diz que ele vai deslocar o bit e escrever no registrador o código indicado para configurar o modo do pino

```

```c
// 1. Limpa (zera) apenas os bits 8 e 9 do PB4, mantendo todos os outros pinos intactos
GPIOB->MODER &= ~(0b11 << 8);

// 2. Escreve o código 01 (Saída) nos bits 8 e 9
GPIOB->MODER |= (0b01 << 8);

```

---

