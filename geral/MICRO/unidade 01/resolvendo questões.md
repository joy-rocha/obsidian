
### 📝 Questão 1: Boot e Cálculo Completo de PLL

#### **Parte A — Boot & Inicialização (Teoria Direta de Prova)**

Um engenheiro de sistemas embarcados precisa gravar um novo firmware em uma placa STM32F407 através de uma interface serial (USART1), sem utilizar um gravador externo de hardware (como ST-Link ou JTAG).

1. Quais devem ser os níveis lógicos aplicados nos pinos **`BOOT0`** e **`BOOT1`** na 4ª borda de clock após o reset para que o microcontrolador entre no modo _bootloader_?
2. Em qual região de memória o fabricante grava previamente esse código de _bootloader_?
3. O que acontece com o pino **`BOOT1` (PB2)** após a amostragem da inicialização?

---

#### **Parte B — Cálculo da Árvore de Clock (Cálculo Clássico)**

No mesmo projeto, a placa possui um cristal oscilador externo (**HSE**) de **8 MHz**. Deseja-se configurar o bloco **PLL** principal para fornecer:

- **SYSCLK** (Clock do Sistema / Saída \(S_1\)) = **168 MHz** (frequência máxima do barramento AHB).
- **Saída \(S_2\)** (para periféricos USB/RNG/SDIO) = **48 MHz**.

O projetista já definiu o divisor de entrada como **\(M = 4\)**.

Sabe-se que as fórmulas do PLL são: \[\text{Frequência de entrada no VCO} = \frac{f_{HSE}}{M}\]

\[SYSCLK (S_1) = \left(\frac{f_{HSE}}{M}\right) \times \frac{N}{P}\]

\[\text{Clock USB } (S_2) = \left(\frac{f_{HSE}}{M}\right) \times \frac{N}{Q}\]

**Determine:**

1. O valor do multiplicador **\(N\)** (sendo \(P\) escolhido entre 2, 4, 6 ou 8).
2. O valor do divisor **\(P\)**.
3. O valor do divisor **\(Q\)**.

---

Tente responder à **Parte A** e fazer os cálculos da **Parte B**! Se travar em qualquer passo, me avise que te dou uma dica ou resolvemos juntos.

Como você resolveria essa primeira questão?