
# Gerenciador de memória
- **Alocação e desalocação**: reserva ou libera memória na RAM
- **Controle e mapeamento**: registra em tempo real quais partes da memória estão ocupadas ou livres
- **Proteção e isolamento**: garante que um processo não invada o espaço de memória reservado de outro ou do próprio kernel
- **Gerenciamento de troca**: controla a movimentação de dados entre a RAM e a memória seundária (HS/SSD)

**-> Por que alocar o S.O no começo ou no final da memória interfere no desempenho do sistema**
Porquê se o programa for ler em sequência ele vai ter que percorrer menos ou mais pra acessar e isso varia o tempo e esforço 

---
# Monoprogramação

>**um único programa é executado por vez na máquina, tendo todos os recursos exclusivos e livres para o processo da vez durante seu uso**

*VANTAGEM*: simplicidade, segurança
*DESVANTAGEM:* espera ociosa da CPU, gargalo da E/S, lentidão

==🟢Esse sistema é bem simples de ser implementado e não precisa de mecanismos complexos de sincronização ou proteção de memória já que um processo roda por vez. Mas devido a isso a CPU costuma ficar ociosa quando o processo ta usando outro recurso pois ela fica parada, também temos o gargalo da E/S que 'trava' o sistema durante uma leitura já que cada coisa 'feita por vez, gerando lentidão.

---

# Multiprogramação

> Tipo de sistema onde vários processos estão em estado de execução ao mesmo tempo, a ideia central é manter a CPU e os periféricos ocupados todo o tempo por meio de compartilhamento de recursos a fim de gerar a impressão de simultaniedade no sistema.

*VANTAGEM:* velocidade, alta utilização da CPU, compartilhamento eficiente de recursos

*DESVANTAGEM:* complexidade alta do sistema, necessita de proteção de memória, fragmentação, problemas de concorrência

---

### 1. Organização do Mapa de Memória do Processo

- **Estrutura em Segmentos:** Observar a memória real de um processo mostra a divisão em código (_text_), dados (_data/bss_), _heap_ e pilha (_stack_).
- **Crescimento Concorrente:** A pilha cresce para baixo e o _heap_ cresce para cima, um em direção ao outro. Essa disposição maximiza o aproveitamento da memória sem a necessidade de fixar limites rígidos para cada região separadamente.

---

### 2. Multiprogramação e o Modelo Probabilístico (\(1 - p^n\))

- **Conceito:** O grau de multiprogramação (\(n\)) é a quantidade de processos mantidos simultaneamente na RAM. Se cada processo passa uma fração de tempo \(p\) aguardando operações de Entrada/Saída (E/S), a probabilidade de todos esperarem por E/S juntos é \(p^n\).
- **Utilização da CPU:** É dada por \(1 - p^n\).
- **Conclusão Prática:** Quanto mais memória RAM estiver disponível para comportar mais processos (\(n\)), maior será a utilização da CPU. Adicionar memória evita que a CPU fique ociosa esperando por dispositivos de disco lentos.

---

### 3. Partições Fixas e Filas de Entrada

- **Fragmentação Interna:** Ocorre em partições de tamanho fixo quando um processo recebe um bloco maior do que a sua necessidade real; o espaço restante fica preso dentro da vaga.
- **Múltiplas Filas vs. Fila Única:**
    - Em **múltiplas filas** (uma fila por partição), processos pequenos podem ficar presos esperando enquanto partições maiores permanecem ociosas sem nenhum processo grande.
    - Em **fila única**, o SO encaminha o próximo processo assim que qualquer partição vaga, reduzindo drasticamente a ociosidade da CPU.

==🟢- **Em Múltiplas Filas:** O custo de gerenciamento é extremamente baixo. No instante da chegada, o SO faz apenas uma checagem simples de tamanho e insere o processo no final da fila daquela partição (atendimento FIFO direto por partição).

==🟢- **Em Fila Única:** A cada partição liberada, o SO precisa executar algoritmos de busca mais complexos na fila central. Se ele optar por escolher o maior processo que caiba na partição para conter o desperdício, precisará **varrer e inspecionar a fila inteira**, o que consome mais ciclos de processamento e exige mecanismos adicionais para evitar a "fome" (_starvation_) dos processos menores que ficarem esquecidos no fundo da fila==

---

### 4. Relocação e Proteção por Hardware (Base e Limite)

- **Relocação Dinâmica:** Quando um programa é carregado ou retorna do disco, ele pode ser alocado em um endereço físico diferente. O **registrador base** armazena o endereço inicial real do processo na RAM, sendo somado a cada instrução gerada pela CPU. Isso viabiliza o funcionamento de técnicas de segurança como o **ASLR** (_Address Space Layout Randomization_).
- **Proteção por Hardware:** O **registrador limite** estabelece o tamanho máximo do processo. A MMU bloqueia qualquer tentativa de acesso a endereços fora desse intervalo, impedindo que um programa corrompa outros processos ou o _kernel_.

==🟢nenhum processo possui uma partição própria que só ele pode acessar, mas sim um intervalo disponível onde ele pode ser alocado dentro de qualquer partição dele. Quando o processo é carregado ou volta de um _swap_, o Sistema Operacional pode alocá-lo em qualquer partição ou lacuna livre da memória física, bastando atualizar o **registrador base** com o novo endereço inicial==
 ==$$\text{Endereço Lógico } (x) < \text{Registrador Limite}$$
 ==== ==🟢o registrador base armazena o ENDEREÇO e o registrador limite armazena o tamanho (comprimento) do processo==

---
### 5. Swapping e Inviabilidade da Compactação Constante

- **Troca de Processos (_Swapping_):** Move processos inteiros entre a RAM e o disco (área de _swap_) para liberar memória para novos programas.
- **Fragmentação Externa:** A entrada e saída de processos deixam buracos livres picotados por toda a RAM.
- **Custo da Compactação:** Empurrar todos os processos para um canto da RAM para consolidar as lacunas livres no outro tem um custo de E/S gigantesco (copiar gigabytes de dados leva vários milissegundos). **Conclusão:** compactar a memória a cada término de processo é inviável na prática.

==🟢- Se a memória tinha uma vaga fixa de `16` e você alocou o processo de `10` **dentro dela**, a sobra de `6` que fica presa dentro dessa vaga é chamada de **Fragmentação Interna**.

==🟢- A **Fragmentação Externa** ocorre em sistemas de alocação variável (dinâmica). O Sistema Operacional entrega o tamanho exato que o processo pede (sem sobras internas). Porém, conforme vários programas entram e saem da RAM em momentos diferentes, a memória fica cheia de **buracos livres espalhados FORA dos processos alocados**==

==🟢Já a compactação busca unir todos esses mini pedaços de memoria em um grandão pra caber algum processo, só que pra isso ele tem que realocar todos os ocupados pra um lado da RAM pra dividir ocupados e livres e isso é justamente o que torna custoso e inviável==

---

### 6. Gerenciamento de Espaço Livre: Bitmaps vs. Listas Encadeadas

- **Mapa de Bits (_Bitmaps_):** A memória é fatiada em unidades fixas; cada bit indica se o bloco está livre (0) ou ocupado (1). O tamanho do bitmap é diretamente proporcional ao tamanho da memória alocada.

==🟢o problema dos mapas é que como ele é proporcional ao tamanho da memoria locada se ela for muito grande o mapa tbm fica gigante ocupando muito espaço pra ser armazenado gastando da propria memoria==

- **Listas Encadeadas:** Nós encadeados e ordenados por endereço indicam se o segmento é Processo (`P`) ou Lacuna (`L`), o endereço inicial e o tamanho.

==🟢seria a ocupação. Na representação por lista encadeada `[P · início · tamanho]`, o nó `[P · 0 · 5]` indica um processo `P` que começa na unidade `0` e possui tamanho==

- **Fusão de Lacunas (_Coalescing_):** Ao liberar um processo (`mem_libera`), a nova lacuna criada deve ser fundida obrigatoriamente com vizinhos livres imediatos (à esquerda, à direita ou ambos) para evitar que a lista fique repleta de nós fragmentados.
==🟢lacuninhas  adjacentes viram uma lacunona==

# mapa de bit
==🟢pra termos o resultado certo termos que converter em BYTES, ou seja tem que dividir por 8==
 $$N = \text{Memória Total} / \text{Unidade}$$
 
 resulta no **número de BITS**12. Para responder o espaço gasto em Bytes na RAM, é **obrigatório dividir** $N$ **por 8** ($\text{Bytes} = N / 8$)

### PARA CONVERTER
==🟢basta dividir por 100 para aumentar a unidade, ou multiplicar por 100 pra diminuir==
- **Byte** (unidade base)
- **Kilo (k)** — 10³ (1.000)
- **Mega (M)** — 10⁶ (1 milhão)
- **Giga (G)** — 10⁹ (1 bilhão)
- **Tera (T)** — 10¹² (1 trilhão)

---

### 7. Comparativo dos Algoritmos de Alocação

|Algoritmo|Regra de Alocação|Velocidade de Busca|Impacto e Desvantagem Principal|
|:--|:--|:--|:--|
|**First Fit**|Usa a 1ª lacuna suficiente que encontra a partir do início.|Rápida.|Acumula pequenos fragmentos inúteis no início da memória.|
|**Next Fit**|Usa a 1ª lacuna a partir de onde parou na última alocação (cursor).|Rápida.|Espalha a fragmentação e quebra grandes blocos no final da memória.|
|**Best Fit**|Varre a lista toda e escolhe a menor lacuna suficiente.|Lenta.|Gera "microburacos" inutilizáveis (fragmentação externa extrema).|
|**Worst Fit**|Varre a lista toda e escolhe a maior lacuna disponível.|Lenta.|Destrói rapidamente os grandes blocos necessários para programas maiores.|
|**Quick Fit**|Mantém listas encadeadas separadas por tamanhos comuns de lacunas.|Ultra-rápida na alocação.|Desalocar e fundir lacunas vizinhas exige mover nós entre listas, tornando a manutenção cara.|
**Fui Na Brinquedoteca ruim(Wost) Quick(ar)**

---

### 8. A Evolução para Memória Virtual e Paginação

Todas as limitações observadas na alocação contígua (fragmentação externa e alto custo da compactação) explicam a migração para a **Paginação**:

1. **Alocação Não Contígua:** O espaço de endereçamento do processo é dividido em **Páginas** e a RAM em **Molduras/Quadros** (_Page Frames_) de mesmo tamanho fixo (potências de 2, como 4 KB).
2. **Fim da Fragmentação Externa:** Qualquer página cabe em qualquer moldura livre na RAM, dispensando a compactação.

==🟢a memoria é dividida em pedaços de tamanho fixo e os processos em páginas bolcos de tamanho fixo. As molduras de paginas possuem exatamente sempre o mesmo tamanho, então qualquer pagina cabe em qualquer tamanho livre na RAM, não há desperdício nem fragmentação ==

1. **Tradução via MMU:** O endereço virtual \[$P \mid D$\] é traduzido consultando a Tabela de Páginas; o **deslocamento (\(d\)) não muda**, apenas a página (\(p\)) é trocada pela moldura física (\(f\)).
2. **Tratamento de _Page Fault_:** Quando a página não está na RAM (\(P/A = 0\)), a MMU dispara uma interrupção (_trap_) para o SO buscar a página no disco e carregá-la em uma moldura.
3. **TLB:** Funciona como um cache de traduções rápidas dentro da MMU para evitar o duplo acesso à RAM a cada instrução.

==🟢-> A estrutura principal que guarda todo o mapeamento entre páginas virtuais e molduras físicas é a **Tabela de Páginas** (_Page Table_), mantida na memória pelo Sistema Operacional.
-> A **TLB (_Translation Lookaside Buffer_)** **não é a tabela principal**, mas sim um **cache de hardware ultrarrápido** localizado dentro da MMU. Como consultar a Tabela de Páginas na RAM a cada instrução seria muito lento, a TLB guarda apenas as **traduções usadas recentemente** para que o acesso ocorra de forma imediata.
-> As **Páginas** dividem o **espaço de endereçamento virtual** gerado pela CPU.
-> As **Molduras de Página** (_Page Frames_) dividem a **memória RAM física**.
-> A **MMU (_Memory Management Unit_)** pega o endereço virtual \((p \mid d)\), consulta a Tabela de Páginas, substitui o número da página virtual \(p\) pela moldura física \(f\) e **mantém o deslocamento \(d\) intacto** para formar o endereço físico final na RAM
-> A movimentação de páginas individuais entre a RAM e o disco é chamada de **Paginação (_Paging_)**, enquanto o termo _**Swapping**_ tradicional refere-se à troca de **processos inteiros** entre a memória principal e o disco.==

# MMU 
é um hardware que faz a conversão entre endereços lógicos e físicos. A CPU fornece uma solicitação com endereço Lógico o MMU traduz e pega na memória com endereço físico, dps a cpu recebe o dado. A MMU só traduz na **ida** (de Lógico para Físico). Na **volta**, o que chega para a CPU é o próprio **conteúdo do dado** (byte/palavra) que o programa pediu para ler.

---
#### 9. Algoritmos de Substituição de Páginas (Simulação Prática)

Você já entende o que é um _Page Fault_, mas ainda precisa praticar como o Sistema Operacional escolhe a "página vítima" quando a RAM está cheia:

- **NUR / NRU (Não Usada Recentemente):** Classificação das páginas em 4 categorias com base nos bits \(R\) e \(M\).
- **FIFO, Segunda Chance e Relógio (_Clock_):** Uso do bit \(R\) em lista circular para dar uma "segunda chance" antes da remoção.
- **LRU (_Least Recently Used_):** Implementações por hardware usando **contador de 64 bits** ou **matriz \(n \times n\)**.
- **NFU e Envelhecimento (_Aging_):** Uso de contadores em software com deslocamento de bits à direita para priorizar acessos recentes.
- **WSClock e Conjunto de Trabalho (_Working Set_):** Conceito de _Thrashing_ (hiperpaginação) e pré-paginação.

---
### algoritmos de substituição de página
==🟢servem para poder identificar melhor qual página vai ser trocada da memória para que o swapping seja feito.

- ​Substituição de página (paginação sob demanda): escolhe uma página específica para sair da RAM e abrir espaço para outra página.
- ​Swapping (troca de processos): tradicionalmente tira um processo inteiro da memória para o disco e traz outro.

#### Algoritmos no geral 
- tem o FIFO que descarta a página mais antiga na memória, sem considerar o uso. 
- O LRU remove a que não é acessada há mais tempo. 
- Já o Segundas Chances e o Relógio dão uma sobrevida às páginas usando bits de referência antes de substituí-las.

#### Algoritmo Ótimo:
>Ele funciona olhando para o futuro: quando precisa escolher uma vítima, ele descarta a página que vai demorar mais tempo para ser acessada novamente. Como o sistema não consegue prever o futuro, ele é impossível de implementar na prática, servindo apenas como um referencial teórico para medir a eficiência dos outros algoritmos.
#### FIFO
>Substitui a primeira a entrar sem considerar usabilidade ou etc.
>
No algoritmo FIFO, aumentar o número de molduras de página na RAM pode, surpreendentemente, **aumentar o número de faltas de página** para certas sequências de acesso. Essa anomalia **não ocorre** no LRU nem no Algoritmo Ótimo.
---
#### LRU
> Ele pega a que não foi acessada a mais tempo e retira, podendo operar em 2 modos.
> É necessário o apoio de hardware dedicado pois se não tivesse a cpu iria passar mais tempo atualizando os estados de **instrução/acesso à memória** que a CPU faz do que executando programas de fato 

  - Por **contador**: o hardware dedicado possui um registrador contador de 64 bits é incrementado a cada transferência e  o valor atual de $C$ é copiado para a entrada da tabela de páginas (PTE) na pagina transferida, a página com o menor valor é a mais antiga. Na falta de página, remove-se a que possui o menor valor de $C$

-  Por **matriz**: o hardware armazena uma matriz quadrada zerada e a cada **instrução/acesso à memória** que a CPU faz , quando a pagina k é acessada a linha k correspondente na matriz é preenchida com 1 e depois toda a coluna k correspondente é zerada. A linha com o menor valor binário é a mais antiga.

- Por **lista/pilha**: é um conceito teórico que seria colocar cada **instrução/acesso à memória** que a CPU faz, no topo de uma lista, assim a sua ultima posição seria a menos usada, porém trabalhar com lista é extremamente lento e manter a lista ordenada demanda reorganização dos ponteiros a cada instrução, tornando inviável esta aplicação
####  NFU (_Not Frequently Used_) e o Algoritmo do Envelhecimento (_Aging_)
Quando não há hardware para o LRU, usam-se aproximações por software:

==🟢o NFU tínhamos um contador em software para cada página que pega o valor do bit R e pro contador (contador = contador+R). Mas o NFU nunca esquece o passado um programa que uma vez foi muito usado e já não é mais continua com o valor alto

==🟢no Envelhecimento tbm temos um contador binário que quando uma pagina é acessada entra um bit setado 1 na esquerda. E independente o acesso a cada tique do relógio se desloca todos os bits uma casa pra direita, isso em TODAS as páginas. Reduzindo o peso de acessos antigos.

---
#### Algoritmo de Segunda chance : (fifo + bit de referência)
>funciona como um fifo mas antes de retirar a pagina é feita uma verificação no bit R (bit de referência). Se R=0 ele substitui, se R=1 ele é zerado e o algoritmo continua
#### Algoritmo do relógio: (lista circular)
- ponteiro e bit de referência 
- R=0 substitui, R=1 o relógio muda o ponteiro pro próximo

---
#### 1. NUR / NRU (Não Usada Recentemente)

O algoritmo NUR divide as páginas presentes na memória em **4 classes** combinando os bits de Referência (\(R\)) e Modificação (\(M\)):

- **Classe 0 (\(R=0, M=0\)):** Não referenciada, não modificada _(Melhor vítima para remover)_.
- **Classe 1 (\(R=0, M=1\)):** Não referenciada, mas modificada _(Ocorre porque o bit \(R\) é zerado periodicamente pelo relógio do sistema)_.
- **Classe 2 (\(R=1, M=0\)):** Referenciada, mas não modificada.
- **Classe 3 (\(R=1, M=1\)):** Referenciada e modificada _(Pior vítima)_.

> **Regra do NUR:** Na falta de página, o SO remove uma página qualquer da menor classe não vazia.


---
==🔴VER TESSE ASSUNTO ABAIXO AUQII==
#### 4. Conjunto de Trabalho (_Working Set_) e WSClock

Baseiam-se no princípio da **localidade de referência** (processos acessam um conjunto restrito de páginas em cada fase):

- **Conjunto de Trabalho:** O conjunto de páginas que o processo efetivamente utilizou na sua janela de tempo recente \(\tau\).
- **WSClock:** Organiza as páginas em anel circular igual ao Relógio, mas inspeciona também o tempo do último uso e o bit de modificação (\(M\)):
    - **Se \(R=1\):** Zera \(R\), atualiza o instante do último uso e avança o ponteiro.
    - **Se \(R=0\) e a idade for maior que \(\tau\):** Se a página estiver **limpa (\(M=0\))**, ela é **substituída imediatamente**. Se estiver **suja (\(M=1\))**, o SO agenda a gravação no disco e avança o ponteiro.


---

#### 10. Segmentação e Paginação + Segmentação

- **Segmentação Pura:** Divisão da memória em espaços de endereçamento independentes baseados na visão do programador (código, dados, pilha, tabela de símbolos).
- **Tradução:** Uso de pares `(número do segmento, deslocamento)` e checagem na Tabela de Segmentos (base e limite por segmento).
- **Comparativo Paginação \(\times\) Segmentação:** Diferenças de transparência, tipos de fragmentação e tabelas.
- **Paginação + Segmentação:** Combinação das duas técnicas (como no MULTICS e arquiteturas x86) para alinhar a modularidade da segmentação com o gerenciamento uniforme da paginação.

==🟢paginação partições de tamanhos fixos, uso geral. Já a segmentação possui partições de tamanhos variáveis, uso específico==

---
# Técnica de gerenciamento de memória
- segmentação e paginação

## Tamanho de páginas
$$n*p/2$$
n = segmentos na memória, p páginas de bytes. O resultado desperdício de fragmentação interna

---
#### 11. Cálculo do Tamanho Ótimo de Página

- **Fórmula de Minimização de Desperdício:** Dedução por derivada do tamanho ótimo da página:  $p = \sqrt{2 \cdot s \cdot e}$  (onde \(s\) é o tamanho médio do processo e \(e\) o tamanho de uma entrada da tabela de páginas)_.


---

### 12. As 3 Formas de Realizar Entrada e Saída (E/S)

- **E/S Programada (_Polling_ / Espera Ociosa):** A CPU executa toda a transferência diretamente e permanece em um laço contínuo checando o registrador de estado do dispositivo. A principal desvantagem é o desperdício de tempo da CPU em espera ocupada.
  
  ==🔴custoso pois a cada tranferência é feita uma checagem no loop, ocupando tempo de CPU==

- **E/S Orientada à Interrupção:** A CPU envia o comando ao dispositivo e coloca o processo em estado bloqueado. Quando o hardware conclui a operação de 1 byte ou caractere, ele emite uma interrupção para que o SO execute a rotina de atendimento e envie o próximo dado. O problema é que, em transferências grandes, a ocorrência de uma interrupção a cada caractere gera um alto custo de processamento.


- **E/S utilizando DMA (_Direct Memory Access_):** Um controlador de hardware dedicado realiza a cópia direta de blocos inteiros de dados entre o periférico e a RAM sem a intervenção da CPU. A CPU é notificada por **uma única interrupção** apenas ao final da transferência completa do bloco. A desvantagem é a necessidade de um componente de hardware adicional no sistema.

---

### 13. Detalhamento do DMA (_Direct Memory Access_)

- **Definição e Funcionamento:** O controlador de DMA assume o barramento do sistema e realiza a transferência diretamente entre o dispositivo e a memória principal. A CPU intervém apenas no início para programar o controlador informando o **endereço de memória**, a **quantidade de bytes** (contador) e a **direção da transferência**.
- **Arquiteturas:** O sistema pode possuir um controlador DMA específico por dispositivo ou um único controlador DMA genérico compartilhado entre múltiplos periféricos (forma mais comum).
- **Modos de Transferência:**
    - **Modo Rajada (_Burst Mode_):** O controlador transfere o bloco inteiro de dados de uma só vez. É mais eficiente, porém retém o barramento por mais tempo.
    - **Modo Roubo de Ciclo (_Cycle Stealing_):** O DMA transfere uma palavra por vez nos intervalos do barramento.
- **Restrições e Casos-Limite:** O DMA trabalha com endereços físicos de memória, o que exige que as páginas de memória do _buffer_ fiquem fixadas na RAM durante a transferência. Além disso, para volumes minúsculos (como 1 byte), o custo de programar o DMA não compensa em relação à cópia direta pela CPU.

---

### 14. Comunicação Hardware: Portas vs. E/S Mapeada na Memória

O Sistema Operacional comunica-se com a **placa controladora do dispositivo** (componente eletrônico) e não diretamente com a parte mecânica do periférico. A comunicação da CPU com os registradores do controlador é dividida em três esquemas:

1. **Portas de E/S:** Utiliza um espaço de endereçamento numérico separado da RAM, acessado exclusivamente por instruções privilegiadas em Assembly (`IN` e `OUT` na arquitetura x86).
2. **E/S Mapeada na Memória (_Memory-Mapped I/O_):** Os registradores do controlador aparecem mapeados diretamente em faixas de endereços da memória física. Permite escrever drivers inteiramente em C/C++ e reaproveitar a proteção da paginação, mas exige que a memória cache seja desabilitada para essas páginas específicas.
3. **Esquema Híbrido:** Os _buffers_ de dados pesados são mapeados na memória RAM, enquanto os registradores de controle permanecem em portas de E/S.

==🟡formas de o processador acessar os registradores: mapeamento por portas (separa um espaço de endereço exclusivo pra ram e outro so pra E/S usando comandos assembly pra acessar), mapeamento na memoria (ecrita e leitura trata os e/s como disositivos comum no sistema), esquema hibrido(usa instruções pra  pouscos dados, e trata como memoria normal pra grandes dados)==

---

### 15. Camadas do Software de E/S

A arquitetura de software de E/S é estruturada em camadas em que a solicitação do usuário desce até o hardware e os erros ou respostas sobem:

```
┌──────────────────────────────────────────────┐
│            Processo do Usuário               │ (Faz chamada read/write, spooling)
├──────────────────────────────────────────────┤
│ Software Independente de Dispositivo (SO)    │ (Nomeação uniforme, proteção, buffering)
├──────────────────────────────────────────────┤
│            Drivers de Dispositivo            │ (Programa registradores do controlador)
├──────────────────────────────────────────────┤
│          Tratadores de Interrupção           │ (Acorda o driver ao terminar)
├──────────────────────────────────────────────┤
│                   Hardware                   │ (Controlador e dispositivo físico)
└──────────────────────────────────────────────┘
```

- **Processos do Usuário:** Executam chamadas de sistema ou utilizam bibliotecas como `printf` e `fopen`. Também tratam do _spooling_ (como a fila de impressão, que impede que múltiplos usuários acessem um dispositivo dedicado ao mesmo tempo).
- **Software Independente de Dispositivo:** Proporciona **independência de dispositivo** (permitindo acessar arquivos em HD, SSD ou pendrive com os mesmos comandos `open`, `read`, `write`) e **nomeação uniforme** (tratar dispositivos na mesma estrutura de diretórios), além de tratar erros e gerenciar _buffers_.
- **Drivers de Dispositivo (_Device Drivers_):** Código específico gravado para cada modelo de controlador (rodando no núcleo) que traduz operações genéricas em comandos nos registradores do hardware.
- **Tratadores de Interrupção (_Interrupt Handlers_):** Rotinas curtas acionadas pelo hardware que salvam o estado dos registradores, confirmam o recebimento ao controlador e desbloqueiam o driver ou processo que aguardava o dado.
- **Hardware:** O controlador eletrônico e o dispositivo periférico propriamente dito.

==🟡vantagem da hierarquia é modularização facilitando a manutenção==

---

Com base em todo o material do seu caderno, realizei um mapeamento completo de **todos os pontos complexos, detalhes técnicos avançados e pegadinhas clássicas de prova** que o professor pode cobrar. 

Também incluí detalhadamente **os tópicos que faltavam fechar no seu estudo** (como os Algoritmos de Substituição avançados, a Segmentação e os cálculos de otimização) para que você vá 100% preparada!

---

### 🚨 1. As Grandes Pegadinhas de Gerência de Memória & MMU

#### Pegadinha 1: O Registrador Limite guarda o TAMANHO, não o Endereço Final
* **O Erro Comum:** Achar que o registrador limite guarda o endereço físico final da partição.
* **A Regra de Prova:** O registrador limite guarda o **tamanho (comprimento)** do processo. 
  * A verificação de proteção da MMU é: **\\(\text{Endereço Lógico } (x) < \text{Limite}\\)**.
  * A tradução do endereço físico é: **\\(\text{Endereço Físico} = \text{Base} + x\\)**.
  * *Se \\(x \ge \text{Limite}\\), ocorre um Trap/Segmentation Fault imediato.*

#### Pegadinha 2: First Fit em Lista Ordenada por Tamanho
* **A Pegadinha:** O professor pergunta como o algoritmo *First Fit* se comporta se a lista encadeada de lacunas estiver ordenada por tamanho (do menor para o maior).
* **A Resposta:** Se a lista estiver ordenada por tamanho, o **First Fit passa a agir de forma idêntica ao Best Fit**, pois a primeira lacuna suficiente que ele encontrar no início da lista será, por definição, a menor lacuna possível!

#### Pegadinha 3: Unidades do Mapa de Bits (Bits vs. Bytes)
* **O Erro Comum:** Fazer o cálculo do tamanho do bitmap \\(\text{Bitmap} = N / \text{unidade}\\) e esquecer de converter bits em Bytes.
* **A Regra de Prova:** A fórmula \\(N = \text{Memória Total} / \text{Unidade}\\) resulta no **número de BITS**. Para responder o espaço gasto em Bytes na RAM, é **obrigatório dividir \\(N\\) por 8** (\\(\text{Bytes} = N / 8\\)).

#### Pegadinha 4: O Deslocamento (*Offset*) NUNCA Muda
* **A Regra de Ouro:** Na tradução de endereços virtuais para físicos via MMU, o **deslocamento (\\(d\\)) permanece exatamente idêntico**. Apenas o número da página virtual (\\(p\\)) é trocado pelo número da moldura física (\\(f\\)).

---

### 🧩 2. O que FALTAVA no seu Estudo (Detalhamento Completo)

#### A. Algoritmos de Substituição de Páginas (Questões 15 a 20 da `Lista.pdf`)

Quando ocorre um *Page Fault* e a RAM está cheia, o SO precisa escolher uma "página vítima" para sair. Veja como cada algoritmo funciona na prática e os detalhes de prova:

1. **Anomalia de Belady (Pegadinha clássica do FIFO):**
   * **O Fenômeno:** No algoritmo FIFO, aumentar o número de molduras de página na RAM pode **AUMENTAR** o número de *Page Faults* para a mesma sequência de acessos.
   * **No LRU e no Ótimo:** A Anomalia de Belady **NUNCA ocorre** no LRU ou no Ótimo, pois eles pertencem à classe dos chamados *algoritmos de pilha*.

2. **NUR / NRU (Não Usada Recentemente) — O mistério da Classe 1:**
   * O NUR divide as páginas em 4 classes usando os bits de Referência (\\(R\\)) e Modificação (\\(M\\)):
     * **Classe 0:** \\(R=0, M=0\\) *(Melhor vítima para sair)*
     * **Classe 1:** \\(R=0, M=1\\) *(Não referenciada, mas modificada)*
     * **Classe 2:** \\(R=1, M=0\\)
     * **Classe 3:** \\(R=1, M=1\\) *(Pior vítima)*
   * **A Pegadinha de Prova (Questão 17 da Lista):** *"Como uma página pode estar na Classe 1 (\\(R=0, M=1\\)), se toda escrita (\\(M=1\\)) obrigatoriamente também é um acesso (\\(R=1\\))?"*
   * **Resposta de Prova:** O bit de referência (\\(R\\)) é **zerado periodicamente** pelas interrupções do relógio do sistema. Se a página foi modificada no passado (\\(M=1\\)), mas não foi acessada no último intervalo de tempo, o relógio zera seu bit \\(R\\) (\\(R=0\\)), jogando-a para a Classe 1.

3. **LRU com Matriz \\(n \times n\\) em Hardware (Questão de Prova):**
   * Para \\(n\\) molduras, mantém-se uma matriz \\(n \times n\\) inicializada em 0.
   * **Regra:** Quando a página \\(K\\) é acessada, toda a **linha \\(K\\) vira 1** e depois toda a **coluna \\(K\\) vira 0**.
   * **Como escolher a vítima?** A página cuja linha tiver o **menor valor binário** (ou mais zeros) é a menos recentemente usada.

4. **NFU vs. Envelhecimento (*Aging*):**
   * **NFU (Não Frequentemente Usada):** Usa um contador de software que apenas soma acessos. *Problema:* nunca esquece o passado. Páginas muito usadas no início do programa ficam presas na RAM para sempre.
   * **Envelhecimento (*Aging*):** Corrige o NFU. A cada tique de relógio, o contador é **deslocado 1 bit para a direita** e o bit \\(R\\) entra pelo bit mais significativo (esquerda - MSB).
   * **Limitação do Aging (Questão 19 da Lista):** Se os contadores tiverem tamanho fixo (ex: 8 bits), após 8 tiques sem acesso, páginas com passados diferentes ficam com o contador igual a `00000000`. Além disso, o *aging* não consegue distinguir a ordem dos acessos dentro de um mesmo tique de relógio.

5. **WSClock (Clock baseado no Conjunto de Trabalho):**
   * Avalia as páginas em um anel circular com limite de tempo virtual \\(\tau\\).
   * Se \\(R=1\\): zera \\(R\\), atualiza o instante do último uso e avança o ponteiro.
   * Se \\(R=0\\) e \\(\text{Idade} > \tau\\): se a página estiver **limpa (\\(M=0\\))**, ela é **substituída imediatamente**. Se estiver **suja (\\(M=1\\))**, o SO agenda a gravação no disco e continua girando o ponteiro para encontrar uma limpa.

---

#### B. Segmentação Pura vs. Paginação (Questão 23 e 24 da `Lista.pdf`)

| Critério | Paginação | Segmentação |
| :--- | :--- | :--- |
| **Visão do Programador** | Transparente (o programador não sabe que existe). | Consciente (o programa é dividido em código, dados, pilha, etc.). |
| **Espaços de Endereçamento** | Único e linear. | Múltiplos espaços independentes. |
| **Tamanho dos Blocos** | Fixo (potências de 2, como 4 KB). | Variável (cresce e encolhe dinamicamente). |
| **Fragmentação** | Apenas **Interna** (na última página). | Apenas **Externa** (buracos livres entre segmentos). |
| **Formato do Endereço** | \\((p, d)\\) — Deslocamento fixo pelo hardware. | \\((s, d)\\) — Par `(Número do Segmento, Deslocamento)`. |

* **Tradução em Segmentação Pura (Questão 23 da Lista):**
  * A Tabela de Segmentos possui **Base** e **Limite** para cada segmento.
  * **Passo 1 (Proteção):** Checa se \\(\text{Deslocamento } d < \text{Limite do Segmento}\\). Se \\(d \ge \text{Limite}\\), gera **Erro de Segmentação (*Segmentation Fault*)**.
  * **Passo 2 (Endereço Físico):** \\(\text{Endereço Físico} = \text{Base do Segmento} + d\\).

---
#### C. Dedução do Tamanho Ótimo de Página (Questão 22 da `Lista.pdf`)

O professor cobra a dedução do tamanho ótimo de página ($p$) ponderando a **tabela de páginas** e a **fragmentação interna**39more_horiz:

- **Custo Ocupado pela Tabela:** $(s \cdot e) / p$ _(onde_ $s$ _é o tamanho do processo e_ $e$ _o tamanho de uma entrada PTE)_39more_horiz.
- **Custo por Fragmentação Interna:** $p / 2$ _(em média metade da última página fica vazia)_35more_horiz.
- **Equação de Custo Total:** $C(p) = \frac{s \cdot e}{p} + \frac{p}{2}$39.
- **Dedução via Derivada:** Derivando em relação a $p$ e igualando a zero40: $$\frac{dC}{dp} = -\frac{s \cdot e}{p^2} + \frac{1}{2} = 0 \implies \frac{s \cdot e}{p^2} = \frac{1}{2} \implies p^2 = 2 \cdot s \cdot e$$ $$\mathbf{p = \sqrt{2 \cdot s \cdot e}}$$
---

### ⚡ 3. Pegadinhas Clássicas de Entrada/Saída (E/S) e DMA

1. **E/S Mapeada na Memória necessita Desabilitar Cache:**
   * Ao usar *Memory-Mapped I/O*, a leitura deve vir do registrador em tempo real do hardware, e não da memória Cache da CPU. Por isso, o **bit PCD (Cache Disable)** da PTE deve ser marcado como 1!
2. **Transferir 1 Byte via DMA NÃO compensa:**
   * O custo da CPU para programar os registradores do controlador DMA (endereço, contador e comando) consome mais tempo do que a CPU simplesmente copiar esse único byte diretamente.
3. **Páginas do Buffer de DMA precisam ser FIXADAS (*Pinned*) na RAM:**
   * Como o controlador DMA transfere usando **endereços físicos**, o Sistema Operacional deve "travar" as páginas do *buffer* na RAM. Se ocorresse um *Page Fault* ou *swapping* durante a transferência, o DMA escreveria dados do periférico em cima da memória de outro processo!

---

# Matemática dos SO

### 1. Modelo Probabilístico de Multiprogramação (Utilização da CPU)

- **Fórmula:** $$\text{Utilização da CPU} = 1 - p^n$$
- **Significado das Variáveis:**
    - \(p\): fração de tempo que um processo passa esperando por operações de Entrada/Saída (E/S).
    - \(n\): grau de multiprogramação (quantidade de processos mantidos simultaneamente na RAM).
    - \(p^n\): probabilidade de **todos** os \(n\) processos estarem bloqueados em E/S ao mesmo tempo.
- **Para que serve:** Calcular a porcentagem do tempo em que a CPU está trabalhando de fato, em função do número de processos na memória.
- **Quando usar:**
    - Quando a questão perguntar a **ocupação/utilização da CPU** dado um número \(n\) de processos e a taxa de E/S \(p\).
    - Quando perguntar **quantos processos (n) são necessários** para atingir uma meta de utilização da CPU (ex: 95%).
    - _Dica de Prova:_ Para isolar \(n\), aplique logaritmo nos dois lados: 
     $$(p^n \le 1 - \text{Utilização} \implies n \ge \frac{\log(1 - \text{Utilização})}{\log(p)}$$

---

### 2. Relocação Dinâmica e Proteção (MMU com Registradores Base e Limite)

- **Passo 1 — Checagem de Proteção (Hardware):** $$\text{Endereço Lógico } (x) < \text{Registrador Limite}$$ (Se $(x \ge \text{Limite}$), a MMU bloqueia o acesso e dispara um **Trap / Segmentation Fault**)

- **Passo 2 — Tradução do Endereço Físico:**
$$\text{Endereço Físico} = \text{Registrador Base} + \text{Endereço Lógico } (x)$$

- **Significado das Variáveis:**
    - Base: endereço físico inicial da partição na RAM.
    - Limite: **tamanho total** reservado para o processo na memória.
- **Para que serve:** Mapear os endereços virtuais (que começam em \(0\)) nos endereços físicos reais da RAM e evitar que um processo invada a área de outro.
- **Quando usar:**
    - Em exercícios que dão um par Base, Limite e uma lista de endereços gerados pela CPU, pedindo para identificar quais passam e quais causam violação de memória (_Trap_).

---

### 3. Gerência de Espaço Livre — Tamanho do Mapa de Bits (_Bitmap_)

- **Fórmula 1 (Número de Bits do Mapa):** $$N = \frac{\text{Tamanho Total da Memória}}{\text{Tamanho da Unidade de Alocação}} = bits$$
- **Fórmula 2 (Tamanho do Bitmap em Bytes):** $$\text{Tamanho em Bytes} = \frac{N}{8}$$
- **Para que serve:** Calcular o _overhead_ (desperdício) de memória gasto para armazenar a estrutura do mapa de bits.
- **Quando usar:**
    - Questões que dão a capacidade total da RAM (ex: (64MB) e o tamanho do bloco/unidade de alocação (ex: (4KB}) ou (64bytes) e pedem o espaço que o mapa ocupará na RAM.
    - _⚠️ Pegadinha de Prova:_ O resultado de \(N\) é em **bits**; nunca esqueça de **dividir por 8** para responder em **Bytes**!

---

### 4. Tradução de Endereço em Paginação (MMU)

O endereço virtual é dividido em $$\text{Número da Página Virtual } (p) \mid \text{Deslocamento / Offset } (d)$$
#### A. Método Decimal (Divisão Inteira e Resto):

- **Página Virtual (p):** $p = \lfloor \text{Endereço Virtual} / \text{Tamanho da Página} \rfloor$
- **Deslocamento (d):** $$d = \text{Endereço Virtual} \pmod{\text{Tamanho da Página}}$$
- **Endereço Físico Final:** $$\text{Endereço Físico} = (f \times \text{Tamanho da Página}) + d$$ 
- (onde \(f\) é a moldura física encontrada na Tabela de Páginas para a página \(p\))_.

#### B. Método Binário (Substituição de Bits):

- **Bits do Offset (\(d\)):** $$k = \log_2(\text{Tamanho da Página em Bytes})$$
    
- **Regra:** Os \(k\) bits mais à direita são o deslocamento \(d\) e **permanecem inalterados**. Substitui-se apenas os bits da página \(p\) pelos bits da moldura \(f\).
    
- **Para que serve:** Mapear onde cada página do processo está alocada na memória RAM física.
    
- **Quando usar:** Exercícios numéricos de tradução de endereços virtuais para físicos em sistemas paginados.
    

---

### 5. Tempo Efetivo de Acesso à Memória com TLB

- **Fórmula:** $$\text{Tempo Efetivo} = h \cdot (t_{\text{TLB}} + t_{\text{RAM}}) + (1 - h) \cdot (t_{\text{TLB}} + 2 \cdot t_{\text{RAM}})$$
- **Significado das Variáveis:**
    - (h): taxa de acerto da TLB (_hit rate_, ex: (90% = 0,90).
    - (t_TLB): tempo de consulta à TLB (ex: (10ns).
    - (t_RAM): tempo de acesso à memória RAM (ex: 100ns)
- **Para que serve:** Avaliar o ganho de desempenho obtido ao usar o cache da TLB em relação aos acessos diretos à Tabela de Páginas na RAM.
- **Quando usar:** Questões que pedem o **tempo médio efetivo de acesso** ou a **taxa de acerto \(h\) mínima** necessária para manter o sistema dentro de um limite de tempo.

---

### 6. Fragmentação Interna e Tamanho Ótimo de Página

- **Cálculo da Fragmentação Interna:** 
  $$\text{Páginas Usadas} = \lceil \text{Tamanho do Processo} / \text{Tamanho da Página} \rceil$$
$$\text{Fragmentação Interna} = (\text{Páginas Usadas} \times \text{Tamanho da Página}) - \text{Tamanho do Processo}$$(Em média, a fragmentação interna na última página de cada processo é igual a (p/2)
    
- **Fórmula do Tamanho Ótimo de Página:** $$p = \sqrt{2 \cdot s \cdot e}$$
    
- **Significado das Variáveis:**
    
    - \(s\): tamanho médio dos processos no sistema.
    - \(e\): tamanho de uma entrada da Tabela de Páginas (PTE).
    - \(p\): tamanho ótimo da página obtido ao igualar a derivada da função de custo total $(\frac{s \cdot e}{p} + \frac{p}{2})$ a zero.
- **Para que serve:** Encontrar o ponto de equilíbrio que minimiza a soma do espaço gasto pela Tabela de Páginas e a perda por Fragmentação Interna.
    
- **Quando usar:** Questões teóricas ou numéricas pedindo para calcular ou demonstrar o tamanho ideal de página em um sistema.
    

---

### 7. Cálculos de Entrada e Saída (E/S e DMA)

- **Razão de Velocidade de Transmissão:** 
  $$\text{Fator} = \frac{\text{Taxa do Barramento/RAM}}{\text{Taxa do Dispositivo}}$$
- **Tempo de Espera Ociosa (E/S Programada):** 
$$\text{Tempo Ocioso} = \frac{\text{Tamanho dos Dados}}{\text{Velocidade do Dispositivo}}$$

- **Custo do Processador com Interrupções:** 
$$\text{Tempo Gastos em Interrupções} = \text{Número de Interrupções} \times \text{Tempo por Rotina}$$

- **Para que serve:** Comparar a perda de ciclos de CPU entre a E/S Programada (_polling_), E/S com Interrupção e transferência direta via DMA.

- **Quando usar:** Questões numéricas de E/S que pedem o tempo de CPU desperdiçado ou a quantidade de interrupções geradas.

---
