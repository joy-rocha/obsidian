
---
1)
a)
resolução = range / 2^n  - 1
resolução = 3.3 - 0 / 2^16 - 1
resolução =  3.3 / 65535
resolução = 0,000050355 V
resolução = 50,355 $\mu V$

b) 
0x33ff -> 33ff
0011 0011 1111 1111 = 0011001111111111 = 0d13183

![[Pasted image 20261201083034.png|298]]

saída = (entrada/2^n -1) * vf
saída = (13183 / 65535 )* 3.3
saída = 0,663826963V
saída = 663,8269 mV

---
2)
amostras * delay  = tempo
(tempo =periodo)
2min = 120.000.000 $\mu S$ 

$$\frac{120.000.000\text{ }\mu\text{s}}{50\text{ }\mu\text{s}} = \mathbf{2.400.000\text{ amostras}}$$

uint16_t leitura[cont] = ADC1->DR;
**uint16** significa _unsigned integer de_ **16 bits** = 2 bytes

$$2.400.000\text{ amostras} \times 2\text{ Bytes} = 4.800.000\text{ Bytes} = \mathbf{4,8\text{ MB}}$$


---
3)
0x3C -> 0b111100 ->0d60
C = 60

$V = \frac{c \times (v_2 - v_1)}{2^N - 1} + v_1$

$T = \frac{60 \times (180 - 20)}{63} + 20$

$T \approx 152,38 + 20 = \mathbf{172,38^\circ\text{C}}$

---
4)
a)
$F_\text{out} = F_\text{in}/PSC$
$F_\text{out} = 42*10⁶/42000$
$F_\text{out} = 42*10⁶/42000$
$F_\text{out} = 1000Hz$
$F_\text{out} =  1KHz$

b)
 Para as contagens crescente e decrescente, o período de contagem nos modos
crescente ou decrescente é:
$𝑃𝑒𝑟í𝑜𝑑𝑜 = (1 + 𝐴𝑅𝑅) ∗ \frac{1}{𝐶𝐾_𝐶𝑁𝑇}$

$F_\text{out} = F_\text{in}/PSC$
$\frac{1}{50 \cdot10^{-3}} = 42 \cdot {10⁶}/PSC$
$0,00002 = 42/PSC$
$0,00002 \cdot PSC = 42$
$PSC = \frac{42}{0,00002}$
$PSC = 2100000$
incompleta 

outro jeito bem mais fácil:

$F_\text{in}/PSC = F_\text{out}$
$F_\text{out}= \frac{42000000}{42000}$
$F_\text{out}= 1000$
$Período = \frac{1}{F_\text{out}}$
$Período = \frac{1}{1000}$
$Período = 1 ms$

Se com um $PSC =  42000$ o contador incrementa um valora cada 1ms, com um $ARR = 50$ teríamos uma interrupção quando o contador estourar, logo, uma interrupção a cada 50ms 

---

$5)$ Quanto MENOR o número, MAIOR é a prioridade

a)  e b)
![[Pasted image 20261201124309.png]]

---

# PROVA 2 - DRIVE

1)
0xC37 -> 0b110000110111 -> 0d3127
$DAC = \frac{C}{2^n -1} \cdot V_\text{ref}$
$DAC = \frac{3127}{4095} \cdot 3,5$
$DAC = \frac{3127}{4095} \cdot 3,5$
$DAC = 2,67V$

---

2)
a) $$f = 1/0,000025 =  40000Hz = 40KHz$$
 
b) $$\begin{align}
(25\cdot10^{-6})\cdot amostras=P\\[1em]
P = 150s\\[1em]
2,5min=150s = \mu s \\[1em]
amostras = \frac{150000000}{25\cdot10^{-6}} =  
\end{align} \\[1em]
amostras = 6000000 \cdot 2\ bytes = 12MB$$

---
3)
a) Numero de passos = 180/0.4 = 450, ai chuta um valor para o N ($2^N$)  seja >= 450
Para **9 bits**: $2^9 - 1 = 511$ passos (suficiente, pois $511 \ge 450$)

b)
ADC = C*(v2-v1)/2^n-1+v1 
72 = C*(180-0)/511+ 0
72 = C*(180)/511
C = 72/ 0,352250489
C = 204,400000137
$C \approx 204$

---

4)
$2 ^n = 2⁶ = 64$

$ADC = \frac{C  \cdot (V2 - V1)}{2^N - 1} + V1$


**SIM! A fórmula de escalonamento serve exatamente para isso.**

É a partir da fórmula de escalonamento que descobrimos o valor de **1 LSB** (_Least Significant Bit_), ou seja, a resolução/degrau de variação de temperatura correspondente a 1 unidade no código do ADC.

---

### O Conceito Teórico: O Erro Inerente

O "erro inerente ao processo de conversão" a que a questão se refere é o **Erro de Quantização** (\(E_{quant}\)).

Como o conversor precisa arredondar um sinal analógico contínuo para o código digital inteiro mais próximo, o erro inerente de um ADC ideal é de **\(\pm 0,5\text{ LSB}\)** (ou seja, metade da resolução de um degrau).

---

### Resolução Passo a Passo da Questão 4

#### 1. Calcular a variação total de temperatura (\(\Delta T\))

- $\(T_1 = 20^\circ\text{C}\)$
- $\(T_2 = 150^\circ\text{C}\)$
- $\(\Delta T = T_2 - T_1 = 150 - 20 = \mathbf{130^\circ\text{C}}\)$

#### 2. Calcular a resolução em temperatura (1 LSB)

Usando a variação da escala para \(N = 6\text{ bits}\) (onde \(2^6 - 1 = 63\) níveis):

$\[1\text{ LSB} = \frac{T_2 - T_1}{2^N - 1} = \frac{130}{63} \approx \mathbf{2,0635^\circ\text{C}}\]$

_(Significa que cada mudança de 1 unidade no código do ADC representa uma variação de \(2,0635^\circ\text{C}\))._

#### 3. Calcular o Erro de Quantização Inerente (\(\pm 0,5\text{ LSB}\))

$\[\text{Erro} = \pm 0,5 \times 1\text{ LSB} = \pm \frac{2,0635}{2} \approx \mathbf{\pm 1,03^\circ\text{C}}\]$

#### 4. Determinar a faixa de temperatura real do processo

Se a leitura medida pelo sistema é de **\(80^\circ\text{C}\)**, a temperatura real pode estar até \(1,03^\circ\text{C}\) para mais ou para menos:

- **Limite inferior**: \(80 - 1,03 = \mathbf{78,97^\circ\text{C}}\)
- **Limite superior**: \(80 + 1,03 = \mathbf{81,03^\circ\text{C}}\)

---

### Resumo para a Resposta da Prova:

> **Resposta**: Considerando o erro de quantização de \(\pm 0,5\text{ LSB}\) (que equivale a \(\pm 1,03^\circ\text{C}\)), a temperatura real do processo encontra-se na faixa de **78,97 °C a 81,03 °C** (ou aproximadamente 79 °C ; 81 °C)

_(Nota: Caso seu professor considere o erro inerente máximo como \(\pm 1\text{ LSB}\) em vez de \(\pm 0,5\text{ LSB}\), o erro seria de \(\pm 2,06^\circ\text{C}\), resultando na faixa de **77,94 °C a 82,06 °C**)._

---
5)

a)
**Relação inversa entre frequência e contagem:** Quanto **maior** a frequência do PWM desejada, **menor** é o tempo de um período e, portanto, **menos ciclos** o TIMER precisa contar antes de zerar:  

$\text{Ciclos\ necessários}=\frac{\text{Clock\ do\ TIMER}}{\text{Frequência PWM}}=\frac{28.000.000\text{\ Hz}}{40.000\text{\ Hz}}=\mathbf{700}\text{\ ciclos}$

==🟢**Cálculo correto dos bits (\(n\)):** Como o contador só precisa contar de **0 até 699** (700 passos no total) para gerar os 40 kHz, a desigualdade correta é:  

$2^{n}\ge 700\implies \mathbf{n=10}\text{\ bits}\quad (2^{10}=1024)$

b)
$F_\text{out} = (84 \cdot 10^6 )/ 3$
$F_\text{out} = 28000000$
$F_\text{out} = 28MHz$

$Período = \frac{1}{28000000} = 0,035714286$
$Período  = 0,036 \mu s$

o contador sera incrementado a cada $0,036 \mu s$

$P = \frac{(1+ARR)}{CLK_{CNT}}$

$25\mu s = \frac{(1+ARR)}{28MHz}$
$25\cdot28 = 1+ARR$
$700-1=ARR$
$ARR = 699$

c)
$\text{Duty Cycle} = \frac{\text{Registrador A}}{N_{\text{ciclos}}} = 74\% = 0,74$









