Questão 37. Na E/S mapeada na memória, os registradores de um dispositivo ocupam
endereços físicos. Explique como a paginação é usada para (a) impedir que um processo comum acesse esses registradores e (b) permitir, se o SO quiser, que um driver em espaço de usuário acesse apenas os registradores do seu dispositivo. Qual bit da entrada da tabela de páginas é indispensável nessas páginas e por quê?
 ==🟠==

Questão 38. Um processo pede a leitura de 16 KB do disco para um buffer em seu espaço virtual, e a transferência é feita por DMA. O controlador de DMA trabalha com endereços físicos e as páginas têm 4 KB.
1. Por que o buffer, contíguo no espaço virtual, pode não ser contíguo na memória física?
==🟠a paginação não trabalha de forma contígua, pois as páginas podem ser alocadas em qualquer moldura livre na RAM

2. Como o driver deve programar o DMA nesse caso?
==🟠o dma so trabalha com endereços fisicos, então a configuração do dma deve ser usando a tabela de páginas 

3. O que aconteceria se o algoritmo de substituição escolhesse uma dessas páginas
para sair no meio da transferência? Que medida o SO deve tomar para evitar isso?
==🟠aconteceria uma corrupção de memória e a medida necessária contra isso seria o page pinnig (travar a página durante a transferencia) assim evitariaque ela fosse trocada enquanto ta sendo trasnferida==