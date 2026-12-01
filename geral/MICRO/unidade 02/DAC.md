
# Conversor Digital-Analógico (DAC)

O **DAC** (_Digital-to-Analog Converter_) é um periférico interno do microcontrolador que pega um código numérico digital e o converte em um nível de tensão analógica contínua e proporcional1.

- **Canais e Pinos**: O STM32F407 possui **dois canais independentes**2:
    - **Canal 1 (****DAC_CHANNEL1****)**: Saída no pino **PA4**
    - **Canal 2 (****DAC_CHANNEL2****)**: Saída no pino **PA5**

- **Faixa de Operação**: A tensão analógica gerada na saída varia linearmente entre $0\text{ V}$ e a tensão de referência $V_{REF+} = 3,3\text{ V}$
- Resolução configurável de **8 ou 12 bits**.
- Conectado ao barramento **APB1**.
-  Alinhamento de dados, no registrador de saída de dados, à esquerda ou à direita no modo de 12 bits
- Geração automática de formas de ondas triangulares e de ruído
- Disparos internos e externos para conversão

==🟢(Pegadinha comum: o ADC fica no APB2, mas o DAC fica no APB1)==

---

### **Equação Fundamental da Tensão de Saída (12 bits)**: 
$$\text{DAC}_{\text{output}} = 3,3 \times \frac{\text{DOR}}{4095}$$

Cada termo dessa fórmula representa o seguinte:

- $\text{DAC}_{\text{output}}$: É a **tensão analógica resultante (em Volts)** que estará presente no pino de saída (**PA4** ou **PA5**)34.
- $3,3$: É a **tensão de referência máxima (**$V_{REF+}$**)** fornecida ao periférico analógico24.
- $\text{DOR}$ **(****Data Output Register****)**: É o registrador de saída de dados** interno do DAC67. O valor armazenado nele é o código binário que o circuito conversor está convertendo no momento67. Esse registrador é alimentado automaticamente pelo registrador de retenção $\text{DHR}$ (_Data Holding Register_) quando ocorre a atualização78.
- $4095$: É o **valor digital máximo** para uma resolução de 12 bits ($2^{12} - 1 = 4095$, equivalente ao código em hexadecimal `0xFFF`)4more_horiz. Ele representa o divisor de escala total da conversão.

#### Se eu quisesse com uma resolução de 8 bits:

basta dividir por 2⁸ - 1, pq na verdade a formula seria:
$$\text{DAC}_{\text{output}} = 3,3 \times \frac{\text{DOR}}{(2^N - 1)}$$

**onde N = resolução desejada**
**e $2^N$ = número total de possíveis níveis de saída**

**-> Mas o que é resolução?**
_É a **precisão ou o nível de detalhamento** com que o sinal é dividido_

**nesse caso em bits pode ser definida como:**
_Valor que indica quantos **bits** são usados para representar a faixa total de tensão (de $0$ a $3,3\text{ V}$)_

**Resolução em Volts (Tamanho do menor degrau):**
_Técnicamente, a resolução é a **menor variação de tensão** que o conversor consegue gerar na saída (DAC) ou detectar na entrada (ADC) quando o bit menos significativo altera de `0` para `1`._
$$\text{Resolução (Volts)} = \frac{\text{Tensão Máxima}}{2^N - 1}$$


==🟢Quanto **mais bits** de resolução, **menor é o degrau de tensão**, tornando a conversão muito mais precisa e fiel==

# Resolução

$$\text{resolução} = \frac{\text{range de saída}}{2^N -1} \approx X \mu V $$

---
# Formas de ondas com DAC
**Geração Automática de Sinais**

O próprio hardware do DAC consegue gerar dois tipos de sinais sem precisar que a CPU calcule ponto a ponto:

1. **Onda Triangular** (`AUTO_TRIANGLE` / bits `WAVE = 0b10`).
2. **Ruído Pseudoaleatório** (`AUTO_NOISE` / bits `WAVE = 0b01`).

---
## Fluxo dos Registradores: DHR vs. DOR (Pegadinha de Prova!)

No STM32, você **nunca escreve diretamente no pino de saída** Existe um fluxo em duas etapas:

1. **DHR** **(** **Data Holding Register** **)**: É o registrador de "espera". É nele que o seu código grava o número digital.
2. **DOR** **(** **Data Output Register** **)**: É o registrador que realmente alimenta o conversor analógico e altera a tensão no pino.

**Como a transferência acontece?**
- **Sem disparo (** **Trigger** **desabilitado)**: O valor gravado em `DHR` vai automaticamente para `DOR` no ciclo de clock seguinte.
- **Com disparo (** **Trigger** **habilitado via bit** **TEN** **)**: O dado fica guardado em `DHR` e só passa para `DOR` quando ocorre um evento de disparo (ex: estouro de um Timer ou comando por software)
Aqui está a **desconstrução direta** dessa parte do texto, filtrando exatamente o que você precisa entender para a prova e como isso é aplicado em código e teoria:

---
## Alinhamento de Dados

Como os registradores do STM32 têm 16 ou 32 bits, o valor de 12 bits do DAC precisa ser posicionado dentro do registrador:

- **Alinhamento à Direita (12 bits - `DHR12Rx`)**: O dado ocupa os bits `[11:0]`. _(É o padrão mais comum e fácil de usar em cálculos)_.
- **Alinhamento à Esquerda (12 bits - `DHR12Lx`)**: O dado ocupa os bits `[15:4]`. _(Usado quando se deseja fazer operações matemáticas rápidas de ponto fixo)_.
- **Modo 8 bits (`DHR8Rx`)**: Usa os bits `[7:0]`.

---

## Modo Duplo, DMA e Disparos (_Triggers_)

- **Modo Duplo**: Permite atualizar as saídas **PA4** e **PA5** exatamente no mesmo instante (de forma síncrona), usando um registrador duplo (`DHR12RD`).

- **DMA (_Direct Memory Access_)**: Envia uma tabela de valores (ex: uma tabela de pontos de uma onda senoidal) da memória RAM direto para o DAC, sem passar pelo processador. Isso libera a CPU para executar outras tarefas enquanto o DAC gera um sinal analógico continuamente.

- **Disparos Internos/Externos**: O DAC pode ser sincronizado com um temporizador interno (como **TIM6**, **TIM7**, etc.) para atualizar a tensão a cada intervalo fixo de tempo, criando formas de onda periódicas precisas.

$CPU \rightarrow DHR \rightarrow (Disparo/Timer) \rightarrow DOR \rightarrow Pino PA4/PA5$

---

### **Registradores Importantes**:

- **`DHRx` (Data Holding Register)**: Registrador onde você grava o valor digital desejado.

- **`DORx` (Data Output Register)**: Registrador que alimenta diretamente o conversor analógico. A transferência de `DHRx` para `DORx` pode ser imediata ou disparada por eventos externos/timers.

- **Buffer de Saída**: Cada canal tem um _buffer_ analógico interno (configurável via bit `BOFF` no registrador `CR`) para reduzir a impedância e alimentar cargas diretamente.

---

### Parâmetros e Funções do DAC na `Utility`

#### 1. `DAC_Init(channel)` ou `DAC_Init1(channel)`

- **Propósito**: Inicialização simples do canal selecionado.
- **Parâmetro**:
    - **`channel`**: Identifica o canal do DAC. Pode assumir os valores **`DAC_CHANNEL1`** (conectado ao pino **PA4**) ou **`DAC_CHANNEL2`** (conectado ao pino **PA5**).
- **O que faz**: Configura o pino correspondente no modo analógico, habilita a interface digital do DAC e ativa o canal.

#### 2. `DAC_Init(channel, waveform, amplitude)` ou `DAC_Init3(channel, waveform, amplitude)`

- **Propósito**: Inicialização com geração automática de formas de onda e disparo por software habilitado.
- **Parâmetros**:
    - **`channel`**: **`DAC_CHANNEL1`** ou **`DAC_CHANNEL2`**.
    - **`waveform`**: Tipo da onda gerada automaticamente. Aceita os enums **`AUTO_TRIANGLE`** (onda triangular) ou **`AUTO_NOISE`** (geração de ruído).
    - **`amplitude`**: Define a amplitude máxima do sinal gerado, variando de **`AMP_1BIT`** até **`AMP_12BITS`**.

#### 3. `DAC_SetValue(channel, value, resolution)`

- **Propósito**: Escreve o código digital desejado para que seja convertido em tensão física na saída.
- **Parâmetros**:
    - **`channel`**: **`DAC_CHANNEL1`** ou **`DAC_CHANNEL2`**.
    - **`value`**: O número inteiro digital a ser convertido. Se a resolução for de 12 bits, varia de `0` a `4095`; se for de 8 bits, varia de `0` a `255`.
    - **`resolution`**: A resolução da escrita. Aceita **`DAC_RES_12BITS`** ou **`DAC_RES_8BITS`**.
- **O que faz**: Armazena o valor no registrador de retenção de dados (DHR) correspondente ao canal e à resolução escolhida (como `DHR12R1` ou `DHR8R1`).

#### 4. `DAC_SWTrigger(channel)`

- **Propósito**: Realiza o disparo por software (_Software Trigger_).
- **Parâmetro**:
    - **`channel`**: **`DAC_CHANNEL1`** ou **`DAC_CHANNEL2`**.
- **O que faz**: Força a transferência imediata do dado contido no registrador DHR para a saída física do conversor (registrador DOR).

---

### Exemplo Prático de Aplicação na Prova

```
#include "Utility.h"

int main(void)
{
    Utility_Init(); // Inicializa os clocks do sistema

    // 1. Inicializa o Canal 1 do DAC (Pino PA4)
    DAC_Init(DAC_CHANNEL1);

    // 2. Define a saída para 1,65 V (metade da escala de 12 bits: 2047)
    DAC_SetValue(DAC_CHANNEL1, 2047, DAC_RES_12BITS);

    while(1)
    {
        // O valor de 1,65 V permanecerá fixo no pino PA4
    }
}
```

---