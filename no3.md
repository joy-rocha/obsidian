
---

#### **Taxa de quadros fluida e envio seletivo de dados**: 
A chave para a fluidez do display é não reescrever a tela inteira pixel por pixel a todo momento. O projeto adota a técnica de **desenho em memória RAM (Framebuffer)** e **atualização diferencial (_Dirty Checking_)**. O sistema renderiza o quadro completo na memória RAM e só envia para o display físico os bytes correspondentes às áreas que sofreram alteração. Isso reduz drasticamente o tráfego no barramento de GPIO e economiza tempo de processamento do Raspberry Pi 5.

#### **Envio de 8 bits por vez com pino WR**:
O display ILI9341 opera via barramento paralelo de 8 bits (pinos `D0` a `D7`). A cada transferência, o código coloca 1 byte nos 8 pinos de dados (`BspGpio_WriteDataBus`) e gera um pulso de clock no pino de escrita `LCD_WR` (transicionando para nível baixo `0` e depois alto `1`) para sinalizar ao registrador do display que capture aquele dado.


---

### Diagrama do Fluxo de Execução

$\text{Eventos de Botão (10ms) / Telemetria MQTT} \longrightarrow \text{Renderização Cairo (RAM 320x240)} \longrightarrow \text{Flush Seletivo (ILI9341 via GPIO)} + \text{Janela GTK4}$

---
Framebuffer é o espaço na memória RAM que guarda a imagem da tela (criar a imagem direto teria uns pixels piscando outros borrados, sem sincronia. Mas dessa forma, a tela é produzida e enviada toda de uma vez )

A Cairo é uma biblioteca de software open-source escrita em C para renderização de gráficos vetoriais 2D, independente de dispositivo. Ela é responsável por fazer os desenhos na tela. (desenha caixas de dados, retângulos arredondados, botões e textos alinhados)

**Chegada dos Dados MQTT (Assíncrono / Baseado em Eventos)**: Quando o Nó 2 envia uma mensagem JSON com os dados dos sensores, a biblioteca `libmosquitto` aciona uma função de callback assíncrona (`Mqtt_Wrapper_OnMessage`). Essa função faz o parse do JSON via `cJSON` e atualiza a memória compartilhada do sistema imediatamente.

Atualização: 
a tela é atualizada a uma frequência de 5HZ, para a efetiva atualização da tela do display a cada 200 ms há uma comparação da tela anterior com a atual, em casos de alteração, é identificado os bit que mudaram por meio da varredura da matriz de pixels (320x240 em RGB565), comparando cada pixel com o quadro anterior guardado em memória (`bspScreen.previousFrame[y][x]`) e atualizado na tela de fato apenas os bits que mudaram.

A cada 200 ms (`BspScreen_OnRefreshTick`), o sistema **força a recriação do desenho na memória RAM** (para atualizar contadores, relógios ou checar se chegaram novos dados dos sensores). No entanto, **se nada tiver mudado no resultado final da imagem** (`hasChange == false`), o código **não envia nada para a tela física**. Ele simplesmente encerra a função sem mexer nos pinos de hardware, garantindo o menor uso de processamento e mantendo o barramento totalmente livre.
Leitura dos botões: a um polling que a cada 10 ms verifica se houve disparo de algum botão para efetuar a troca de telas por meio de redesenho

1. A função obtém o ponteiro para os bytes brutos da superfície de imagem atualizada pelo Cairo.
2. O código percorre a matriz de pixels (320x240 em RGB565) e compara cada pixel com o quadro anterior guardado em memória (`bspScreen.previousFrame[y][x]`).
3. **Se nada mudou** (`hasChange == false`), a função encerra imediatamente sem realizar nenhuma operação de I/O no GPIO.
4. **Se houve alteração**, o código calcula a área limite (_bounding box_ `minX`, `minY`, `maxX`, `maxY`) que envolve apenas as regiões modificadas.
5. O driver configura a janela de memória do chip ILI9341 (`BspScreen_PanelSetWindow`) para focar **apenas nessa área**.
6. Por fim, transmite byte a byte (`BspGpio_WriteDataBus` + pulso no pino `LCD_WR`) via barramento paralelo de 8 bits somente para os pixels alterados e atualiza o histórico `previousFrame`.

---
Um **payload JSON** ==é a informação principal ("carga útil") enviada ou recebida no corpo de uma mensagem entre sistemas, formatada em **JSON** (pares de chave e valor em texto simples)==.
**JSON parse** (ou `JSON.parse()` no JavaScript) ==é o processo de converter um texto em formato JSON (uma _string_) em uma estrutura de dados manipulável no código, como um objeto, array, número ou booleano==

---

Os dados são enviados via MQTT pelo nó 2 no tópico 'fusion/bmp_mpu' , quando o broker recebe um payload, já chama a def ´Fusion_OnMessage()´ que faz o parser (pega o json codificado e transforma num array manipulável)

Após isso é feita uma verificação pra saber se os dados extraídos estão em uma fiaxa normal, chamando as defs ´Fusion_EvaluateBmp() e Fusion_EvaluateMpu()´

#### **Sincronização do sistema:**

Em nosso projeto há duas Theads funcionando paralelamente, uma Thread de Rede (MQTT) que recebe os pacotes da rede assincronamente a qualquer momento e tenta salvar os dados na memória. E uma Thread Gráfica (GTK/Cairo) que lê a memória periodicamente para desenhar os números na tela.

Em casos da tela tentar atualizar no mesmo instante que o MQTT atualiza os valores os dados seriam corrompidos e isso ia gerar uma condição de corrida.

Por isso temos que utilizar o mecanismo de sincronização MUTEX , protege dados compartilhados permitindo que apenas uma thread ou processo acesse aquele recurso por vez, garantindo a exclusão mútua.

---