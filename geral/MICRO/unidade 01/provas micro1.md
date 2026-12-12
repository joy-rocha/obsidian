
Transcrição das Provas

Prova 1 (Primeira Imagem)

**Exercício avaliativo teórico 1 (Peso 50 pontos)**

**1. Leia as afirmações abaixo sobre o microcontrolador STM32:**  
I. O STM32 é uma família de microcontroladores baseada na arquitetura ARM Cortex-M.  
II. Os microcontroladores STM32 possuem suporte nativo para operações de ponto flutuante (FPU).  
III. O STM32 não pode ser programado utilizando a linguagem Assembly, apenas em linguagem de alto nível, devido à sua arquitetura avançada de 32 bits.  
IV. A ferramenta de desenvolvimento mais comum para programar o STM32 é o STM32CubeIDE.  
V. O STM32F407 usa o núcleo ARM Cortex-M7 e é capaz de operar a frequências de até 168 MHz.

É VERDADEIRO o que é afirmado:  
a) Apenas em II  
b) Apenas em I e IV  
c) Apenas em IV  
d) Apenas em III  
e) Apenas em IV e V

---

**2. Dois microcontroladores STM32 fornecem sinais PWM a dois LEDs por meio dos programas 1 e 2. Nessas condições, responda ao que se pede.**

c

```
// Programa 1 - executado no STM32 #1
while(1)
{
    GPIOA->ODR |= (1 << 5);   // Liga o LED
    Delay_us(t1);
    GPIOA->ODR &= ~(1 << 5);  // Desliga o LED
    Delay_us(4000 - t1);
    t1 += 100;
    if(t1 > 4000) t1 = 0;
}
```

Use o código com cuidado.

c

```
// Programa 2 - executado no STM32 #2
while(1)
{
    GPIOC->ODR |= (1 << 8);   // Liga o LED
    Delay_us(t2);
    GPIOC->ODR &= ~(1 << 8);  // Desliga o LED
    Delay_us(3000 - t2);
    t2 += 200;
    if(t2 > 3000) t2 = 0;
}
```

Use o código com cuidado.

a) Qual a frequência aproximada de cada sinal PWM?  
b) Sabendo que o brilho dos LEDs é controlado pelos sinais PWM, em quanto tempo, após o início da execução simultânea dos programas, os dois LEDs estarão simultaneamente com o brilho máximo pela primeira vez?

---

**3. Considere o circuito da figura abaixo. A posição do eixo do servomotor é fixa e está sendo controlada pelo microcontrolador STM32 A. Sabe-se que um pulso de controle de 500 µs movimenta o eixo do servomotor para a posição de 0 grau, enquanto um pulso de 2500 µs movimenta o eixo do servomotor para a posição de 180 graus. Para manter a posição do eixo do servomotor, os pulsos são enviados periodicamente com uma frequência de 50 Hz. O microcontrolador STM32 B foi configurado para ter o pino PC2 como entrada e executa o programa abaixo. Observada a variável Y após um tempo maior que um segundo de execução do programa, quais os dois possíveis valores da variável Y?**

_[Descrição da figura: Um diagrama com dois blocos representando "STM32 A" e "STM32 B". O STM32 A está conectado a um servomotor cujo eixo está posicionado em um ângulo de 130°. A mesma linha de sinal que sai do STM32 A para o servomotor também está conectada ao pino "PC2" do STM32 B.]_

c

```
//Programa B
while(1)
{
    int X = 0;
    while(!GPIO_Read_Pin(GPIOC, PIN_2))
    {
        Delay_us(1);
        ++X;
    }
    int Y = X;
}
```

Use o código com cuidado.

---

Continuação da Prova (Segunda Imagem)

**4. A figura abaixo mostra o esboço do gráfico de um sinal PWM em um pino de um microcontrolador STM32 que opera com um sinal de clock de 10 MHz. O sinal controla a velocidade e a potência de um motor DC de 400 W e 800 RPM.**

_[Descrição da figura: Gráfico de onda quadrada (PWM) mostrando pulsos estreitos em nível alto seguidos de um intervalo maior em nível baixo.]_

Considerando que o sinal observado é gerado ao executar o trecho de código abaixo e desprezando o atraso produzido pelo controle do laço _while_, responda às questões que seguem.

c

```
while(1)
{
    GPIOC->ODR &= ~(1 << 6);
    GPIOC->ODR &= ~(1 << 6);
    GPIOC->ODR |= (1 << 6);
    GPIOC->ODR &= ~(1 << 6);
    GPIOC->ODR &= ~(1 << 6);
}
```

Use o código com cuidado.

a) Qual o pino utilizado?  
b) Qual a frequência e o _duty cycle_ do sinal PWM?  
c) Qual a potência aplicada ao motor?  
d) Qual a velocidade de rotação do motor?

---

**5. Considere que o microcontrolador STM32 da figura abaixo executa o trecho de código apresentado. Todos os pinos já foram previamente configurados como saídas. Nesse contexto, quais os últimos dígitos hexadecimais exibidos nos displays de 7 segmentos de catodo comum após a execução do código?**

c

```
int d1 = 0x4C;
int d2 = 0x0A;

for(i = 0; i < 4; ++i)
{
    GPIO_Write_Port(GPIOA, d1);
    GPIO_Write_Port(GPIOB, 0b10);
    Delay_ms(1);
    GPIO_Write_Port(GPIOB, 0b00);

    GPIO_Write_Port(GPIOA, d2);
    GPIO_Write_Port(GPIOB, 0b01);
    Delay_ms(1);
    GPIO_Write_Port(GPIOB, 0b00);

    ++d1;
    --d2;
}
```

Use o código com cuidado.

_[Descrição da figura: Esquema elétrico de um microcontrolador (portas GPIOA e GPIOB) conectado a dois displays de 7 segmentos multiplexados. Os pinos 0 a 7 do GPIOA passam por um banco de resistores `8 x 330R` e vão para os segmentos `a, b, c, d, e, f, g, dp`. Os pinos 0 e 1 do GPIOB controlam respectivamente as bases dos transistores NPN `T4` e `T3`, que acionam os catodos comuns dos displays da esquerda e da direita.]_

---

Prova 2 — Outra Versão (Terceira Imagem)

**Exercício avaliativo teórico 1 (Peso 50 pontos)**

**1. Leia as afirmações abaixo sobre o microcontrolador STM32:**  
I. O STM32 é uma família de microcontroladores baseada na arquitetura ARM Cortex-M4.  
II. Os microcontroladores STM32 possuem suporte nativo para operações de ponto flutuante (FPU) em todas as versões da família.  
III. O STM32 não pode ser programado utilizando a linguagem Assembly, apenas em linguagem de alto nível, devido à sua arquitetura avançada de 32 bits.  
IV. A ferramenta de desenvolvimento mais comum para programar o STM32 é o STM32CubeIDE.  
V. O STM32F407 usa o núcleo ARM Cortex-M7 e é capaz de operar a frequências de até 168 MHz.

É VERDADEIRO o que é afirmado:  
a) Apenas em II  
b) Apenas em IV  
c) Apenas em V  
d) Apenas em IV e V  
e) Apenas em I e IV

---

**2. Na figura abaixo, é mostrado um diagrama com dois microcontroladores STM32 que fornecem sinais PWM a dois LEDs por meio dos programas 1 e 2 que executam simultaneamente em cada microcontrolador. Nessas condições, responda ao que se pede.**

_[Descrição da figura: Dois blocos "STM32". O superior tem o pino "PD4" ligado em série com um resistor "R" e um LED "D1" ao terra. O inferior tem o pino "PB9" ligado em série com um resistor "R" e um LED "D2" ao terra. Ao lado, um esboço manuscrito de um pulso PWM indicando tempo alto `t` e tempo baixo `1250 - t`.]_

c

```
//Programa 1
while(1)
{
    GPIOB->ODR |= (1 << 9);
    Delay_us(tempo);
    GPIOB->ODR &= ~(1 << 9);
    Delay_us(1250-tempo);
    tempo=tempo+50;
    if(tempo>1250) tempo=0;
}
```

Use o código com cuidado.

c

```
//Programa 2
while(1)
{
    GPIOD->ODR |= (1 << 4);
    Delay_us(tempo);
    GPIOD->ODR &= ~(1 << 4);
    Delay_us(4000-tempo);
    tempo = tempo+10;
    if(tempo>4000) tempo=0;
}
```

Use o código com cuidado.

a) Qual a frequência aproximada de cada sinal PWM?  
b) Sabendo que o brilho dos LEDs é controlado pelos sinais PWM, em quanto tempo, após o início da execução dos programas, os dois LEDs estarão simultaneamente com o brilho máximo pela primeira vez?

---

**3. Considere o circuito da figura abaixo. A posição do eixo do servomotor é fixa e está sendo controlada pelo microcontrolador STM32 A. Sabe-se que um pulso de controle de 500 µs movimenta o eixo do servomotor para a posição de 0 grau, enquanto um pulso de 2500 µs movimenta o eixo do servomotor para a posição de 180 graus. Para manter a posição do eixo do servomotor, os pulsos são enviados periodicamente com uma frequência de 50 Hz. O microcontrolador STM32 B foi configurado para ter o pino PC2 como entrada e executa o programa abaixo. Observada a variável Y após um tempo maior que um segundo de execução do programa, quais os dois possíveis valores da variável Y?**

_[Descrição da figura: Mesma topologia da questão 3 da Prova 1, porém com o eixo do servomotor posicionado em um ângulo de 108°.]_

c

```
//Programa B
while(1)
{
    int X = 0;
    while(!GPIO_Read_Pin(GPIOC, PIN_2))
    {
        Delay_us(1);
        ++X;
    }
    int Y = X;
}
```

Use o código com cuidado.

---
