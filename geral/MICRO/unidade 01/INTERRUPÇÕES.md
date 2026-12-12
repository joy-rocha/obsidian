
como é gerada:
É gerado um sinal e enviado ao processador, há uma modificação no conteúdo do contador de programa (PC) para realizar o desvio. E é necessário armazenar os dados atuais em um registrador para não perder o estado atual para depois do desvio eu ter os mesmo dados.

---
### interrupção VS polling VS evento

na **interrupção**: quando um evento é disparado a cpu é interrompida por um hardware específico, e  seu fluxo de execução mudado para priorizar determinada função, após isso segue seu funcionamento

no **polling**: a cpu usa sua energia para fazer verificações continuas de determinadas flags nos entre seus trabalhos, ulitizado muito da cpu deixando-a ociaosa quando não há nada a ser feito

no evento: um sinal que habilita uma flag avisando um hardware de determinada situação é gerado quando uma linha EXTI detecta certa alteração programada,tudo isso sem interromper a CPU

---
### Conceitos importantes
##### Fonte de interrupção:
- É um elemento de hardware que, após um determinado evento, envia um pedido de interrupção ao processador
##### Pedido de interrupção (IRQ - Interrupt Request):
- É a sinalização do hardware ao processador que o evento ocorreu
##### Rotina de serviço de interrupção (ISR - Interrupt Service Routine):
- É a função a ser executada quando o evento ocorrer
##### Vetor de interrupção (Interrupt Vector):
- É o endereço de memória da função de tratamento da interrupção (Interrupt Vector Table)

---
### Registradores
São ao todo 16 registradores onde 3 são os gerentes do processo de interrupção e os demais armazenam dados:

**Stack Pointer (SP - R13):** 
Ele aponta para o topo de uma área especial da memória RAM chamada Pilha (Stack), onde o processador guarda dados temporários, variáveis locais e marcadores antigos quando uma função chama outra função.

**Link Register (LR - R14):** 
Guarda o endereço de memória de onde o programa deve voltar depois de terminar uma função.

**Program Counter (PC - R15):** 
Guarda o endereço de memória da instrução exata que a CPU está executando neste momento.

---
### Fluxo de execução de uma interrupção:

Ocorre a fonte de interrupção (IRQ)_ $\rightarrow$ _A CPU é interrompida_ $\rightarrow$ _Ocorre o_ **hardware stacking**_: o_ **PC** **antigo**_, registradores de trabalho e o_ _LR_ _antigo são salvos na_ **PILHA (RAM)** _pelo_ **SP** $\rightarrow$ _O registrador_ **LR** **recebe o código** **EXC_RETURN** $\rightarrow$ _A Tabela de Vetores é consultada e o_ **PC** **recebe o endereço da ISR** $\rightarrow$ _Ao finalizar a ISR, a CPU lê o_ _EXC_RETURN_ _no_ _LR__, que aciona o_ **desempilhamento da PILHA**_, restaurando o_ **PC** **original** _e retoma a_ _main()

---
## Interrupções - Tipos

> **Preemptivas:** Atendimento imediato, opera com níveis de prioridade e tem maior complexidade para a implementação no hardware. -> É atendida imediatamente

> **Não-Preemptivas:** Atendimento postergado, não há níveis de prioridade e é mais simples de ser implementada no hardware. -> só é atendida quando o processador terminar a tarefa atual

**Uma interrupção de maior prioridade pode interromper uma interrupção de menor prioridade**

---
### NVIC - Hardware controlador de interrupções

>  É o **controlador de interrupções embutido diretamente no núcleo do processador ARM Cortex-M**. Ele checa as prioridades e decide se uma interrupção pode de fato interromper ou será colocada numa fila de espera pra quando o processo atual acabar, também pode habilitar e desabilitar canais para evitar que certos periféricos se comuniquem e incomodem a CPU

**PRIORIDADE: quanto menor o número, maior a prioridade**

**EXCEÇÕES:**
- **Reset e Falhas Críticas (HardFault):** Ocorrem quando o código tenta acessar uma memória inválida ou dividir por zero.
- **SysTick:** O temporizador interno do núcleo usado como base de tempo do sistema.
- **NMI (Non-Maskable Interrupt):** Uma interrupção especial de emergência máxima que **não pode ser desabilitada** pelo NVIC.

---

### Interrupção Externa

>  É um evento de hardware disparado por um sinal elétrico aplicado a um pino físico de entrada e saída (GPIO) do microcontrolador — como o acionamento de um botão, uma chave mecânica ou um sensor digital

$\rightarrow$ todos os pinos de uma porta GPIO podem ser fontes de requisição de interrupção externa, só precisamos configurá-lo no modo de entrada digital

---

### EXTI (External Interrupt/Event Controller)

> É o periférico de hardware do STM32 responsável por **vigiar os pinos externos** e avisar ao processador quando acontece alguma mudança de tensão neles.

$\rightarrow$  ele detecta variaçõesnas bordas de subida Rising Edge e de descida Falling Edge, levanta uma flag de pendência o PR (Pending Register) que avisa ao NVIC que um evento ocorreu e ma ISR quer rodar

- **Compartilhamento por número:** O EXTI possui 16 linhas principais para pinos (`EXTI0` até `EXTI15`), e cada linha atende a todos os pinos com aquele mesmo número.

- **Um por vez:** A linha `EXTI4`, por exemplo, está ligada fisicamente aos pinos **PA4, PB4, PC4, PD4 e PE4**, mas você só pode escolher **um único pino** desse grupo por vez para gerar interrupção naquela linha.

- **Regra dos números iguais:** Você não pode usar dois pinos com o **mesmo número** para gerar interrupção ao mesmo tempo (por exemplo, **PA0** e **PB0** juntos não funcionam, porque eles dividem o mesmo fio interno `EXTI0`).

##### Registradores importantes 
- **RTSR:** Escreve `1` para disparar na **subida** do sinal (`0V -> 3.3V`).
- **FTSR:** Escreve `1` para disparar na **descida** do sinal (`3.3V -> 0V`).
- **IMR:** Escreve `1` para **habilitar** (desmascarar) o aviso daquela linha.
- **PR:** O hardware coloca `1` quando o evento ocorre. No fim da ISR, você escreve `1` nele para **limpar** o aviso e evitar que a interrupção rode em loop infinito.

---
# Tabela de vetores de interrupção

É o vetor onde são armazenados os endereços iniciais de cada rotina, e está localizado na memória de programa toda vez que é gravado um novo programa o compilador gera uma nova tabela que é atualizada na memória existe uma ISR associada a cada interrupção cada linha representa um endereço na memória onde a função de atendimento a aquela interrupção

**A TABELA FUNCIONA DA SEGUINTE FORMA:** o NVIC vai até o numero indicado pelo IRQ vê o endereço associado e armazena ele no PC pra o processador desviar o fluxo do programa para executa a ISR.

---
