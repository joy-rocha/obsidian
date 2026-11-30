Questão 36. Uma falta de página é, no fundo, uma operação de E/S. Descreva o caminho completo desde a exceção gerada pela MMU até a instrução ser reexecutada, indicando em que momento o driver de disco, o DMA e a interrupção de fim de transferência entram em ação. O que o escalonador faz com o processo enquanto a página é lida? Se a página escolhida para sair estiver suja (M = 1), quantas operações de disco são necessária?
==🟠solicitação, mmu traduz e procurana ram, não encontra (page fault) ==

==🟠no acesso direto a memoria a cpu faz a transferencia e recebe uma inerrupçãoao final da transferencia ==

---

Questão 37. Na E/S mapeada na memória, os registradores de um dispositivo ocupam
endereços físicos. Explique como a paginação é usada para (a) impedir que um processo comum acesse esses registradores e (b) permitir, se o SO quiser, que um driver em espaço de usuário acesse apenas os registradores do seu dispositivo. Qual bit da entrada da tabela de páginas é indispensável nessas páginas e por quê?
 ==🟠Para o usuário comum, o registrador nem existe na tabela (isolamento). Para o driver, ele existe na tabela como uma página especial sem cache==

---

Questão 38. Um processo pede a leitura de 16 KB do disco para um buffer em seu espaço virtual, e a transferência é feita por DMA. O controlador de DMA trabalha com endereços físicos e as páginas têm 4 KB.
1. Por que o buffer, contíguo no espaço virtual, pode não ser contíguo na memória física?
==🟠a paginação não trabalha de forma contígua, pois as páginas podem ser alocadas em qualquer moldura livre na RAM

2. Como o driver deve programar o DMA nesse caso?
==🟠o dma so trabalha com endereços fisicos, então a configuração do dma deve ser usando a tabela de páginas 

3. O que aconteceria se o algoritmo de substituição escolhesse uma dessas páginas
para sair no meio da transferência? Que medida o SO deve tomar para evitar isso?
==🟠aconteceria uma corrupção de memória e a medida necessária contra isso seria o page pinnig (travar a página durante a transferencia) assim evitariaque ela fosse trocada enquanto ta sendo trasnferida==
