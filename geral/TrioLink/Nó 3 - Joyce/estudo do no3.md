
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

==🟢A matriz que representa a imagem na tela é verificada a 5 Hz (a cada 200 ms), O código faz uma varredura da matriz 320x240 em RGB565 comparando cada pixel com o quadro anterior guardado em memória (bspScreen.previousFrame[y][x]) . Ao identificar as diferenças, ele calcula a região retangular alterada e envia **2 bytes de cor de cada pixel dessa área** alterado via barramento de 8 bits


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

# detalhes do FUSION.C

Queda do Broker: Se a conexão MQTT geral cair, a função Fusion_OnBrokerDisconnected() marca os nós imediatamente como OFFLINE

na questão do recebimento de dados via mqtt há um timout definido para 3000ms se caso o sistema não rebeber nehum dado dentre dessde intervalo os dados são categorizados como obsoletos e uma tag de obsoleto é mostrada no display


### checagem da veracidade do status de conexão dos nós:
==🟢em casos de queda de conexão do nó 1 ou 2 o sistema exibiria o ultimo dado enviado que poderia esta como "onine" mesmo desconectado. Por isso o código foi desenvolvido para que ao conecta com o broker o status de online viria com uma flag de retido até que fosse provado o contrário por meio de um contador que se um status "online" passar mais de 300ms sem ser recebido novamente ele fica como "online pendente" e só é exibido na tela se houver confirmação deste online dentro da faixa de tempo
`dFUSION_RETAINED_WINDOW_MS` 300ms e `pendingRetainedOnline = true`


No Fusion.c também é feita a verificação dos dados recebidos para os categorizar em uma faixa de normalidade ou não

---

###Notificação Instantânea de Desconexão do Broker

==🟢quando o broker cai, o `Main.c` aciona diretamente a função `Fusion_OnBrokerDisconnected()` que tranca o mutex e zera instantaneamente as flags de conexão de ambos os nós (`bmp.online = false` e `mpu.online = false`).Exibindo OFFLINE no display sem esperar nenhum tipo de contagem
  
quando um nó subcriber cai, afunção `Fusion_HandleStatus` é acionada e já tranca o mutex e marca aquele nó específico como `online = false`, exibindo OFFLINE na tela do display

---

# detalhes epapel da bspscreen.c

O módulo **`BspScreen`** (`BspScreen.c` e `BspScreen.h`) é o **subsistema gráfico e motor visual** do Nó 3. Sua função principal é criar toda a interface de usuário (menus, botões, gráficos e cartões de dados), gerenciar a navegação e controlar a transmissão para o display físico.

Ele funciona através de **5 pilares fundamentais**:

---

### 1. Motor Gráfico 2D em RAM com Cairo

O `BspScreen` aloca uma superfície de imagem na RAM com a resolução exata da tela (320×240 em orientação paisagem no formato **RGB565** / 16-bit).

- Usando a biblioteca **Cairo**, ele desenha elementos vetoriais em alta qualidade: retângulos com cantos arredondados (`BspScreen_RoundedRect`), caixas de valores e rótulos.
- Possui a função `BspScreen_DrawText()` com alinhamento vertical e suporte a UTF-8 para garantir que acentos e textos na mesma linha não "saltem" visualmente ao atualizar os valores dos sensores.


---

### 2. Máquina de Estados e Navegação de Telas

O módulo controla em qual tela o usuário está através da enumeração `screenId_t` (`eSCREEN_MENU`, `eSCREEN_MPU` e `eSCREEN_BMP`).

- **Tela Inicial (`eSCREEN_MENU`)**: Exibe as opções de botões **MPU** e **BMP**. O botão `SELECIONAR` altera o destaque entre eles e o botão `ENTER` entra na tela selecionada.
- **Telas dos Sensores (`eSCREEN_MPU` e `eSCREEN_BMP`)**: Exibem os dados numéricos lidos do módulo `Fusion` (aceleração/giroscópio ou temperatura/pressão/altitude) juntamente com a tag de estado (`ONLINE`/`OFFLINE`, `STALE` e `NORMAL`/`ANORMAL`) e um botão de retorno `"VOLTAR"`.
- Ao receber eventos de botões físicos via `BspScreen_HandleEvent()`, o sistema altera o estado da tela e dispara a releitura visual.

---

### 3. Driver de Hardware e Inicialização do Controlador ILI9341

O `BspScreen` também atua como o driver de baixo nível para a tela LCD de 2,4 polegadas acionada pelo chip **ILI9341**:

- **Sequência de Inicialização (`BspScreen_PanelInit`)**: Gera o pulso de reset no pino `LCD_RST` e envia a lista de comandos hexadecimais de configuração (incluindo o registrador `MADCTL 0x68` para orientação paisagem e formato de cor de 16 bits).
- **Sinais de Controle**: Alterna o pino `LCD_RS` (baixo para comandos, alto para dados) e o pino de seleção `LCD_CS`.

---

### 4. Transmissão Diferencial em Bloco (`BspScreen_PanelFlush`)

Como analisamos anteriormente, para manter a interface responsiva e economizar o barramento:

- A cada 200 ms (5 Hz), a função `BspScreen_PanelFlush()` varre os 320×240 pixels da RAM comparando com a imagem anterior (`bspScreen.previousFrame`).
- Se houver alteração, calcula a região delimitadora (_bounding box_ `minX`, `minY`, `maxX`, `maxY`).
- Define a janela de memória no ILI9341 (`BspScreen_PanelSetWindow`) e envia **apenas os 2 bytes por pixel dessa região** via barramento paralelo de 8 bits com os pulsos no pino `LCD_WR` (`BspScreen_PanelWriteByte`).
  
---

### 5. Suporte Dual (Display Físico + Janela GTK4)

Para facilitar o desenvolvimento e testes do sistema:

- Além de transmitir a imagem via barramento paralelo para a tela TFT física, o `BspScreen` pode desenhar a mesma superfície Cairo simultaneamente em uma janela de simulação no computador usando a biblioteca **GTK4** (`BspScreen_CreateWindow` e `BspScreen_GtkDraw`).
- Também permite testar a navegação usando a barra de espaço (para `SELECIONAR`) e Enter (para `ENTER`) no teclado do PC.
  
  além da imagem previa na RAM o sistema utiliza de uma janela GTK4 que gera um display virtual pra testar as imagens escritas e verificar o resultado impresso pelo caior mesmo quando não tiver um display físico

---
## funções do BspScrenn.c

- responsável por toda configuração de inicialização, reset e escrita no display
- Gera a imagem prévia alocando memória para uma tela de 320×240 na RAM e usa o Cairo para desenhar ests espécie de basckround
-   verificação constante de mudanças de valores para atualização da tela
- navegação entre as telas, que ocorre por meio da enumeração de cada tela, assim ao apertar determinado botão o código identifica a numeração resultante de determinada variável e exibe a tela correspondente
- além da imagem previa na RAM o sistema utiliza de uma janela GTK4 que gera um display virtual pra testar as imagens escritas e verificar o resultado impresso pelo caior mesmo quando não tiver um display físico

---

# BOTÃO

### 1. Camada de Hardware e Configuração Elétrica (`BspGpio.c`)

- **Abstração do Raspberry Pi 5**: A leitura dos pinos utiliza a biblioteca moderna **`libgpiod v2`**, acessando o chip controlador de GPIOs (RP1).
- **Modo Pull-Up Interno**: Os botões são configurados como entradas digitais com resistor de _pull-up_ ativado:
    - **Botão Solto**: Fica alimentado em **Nível Lógico ALTO** (`true` / `GPIOD_LINE_VALUE_ACTIVE`).
    - **Botão Pressionado**: Conecta o pino ao GND, fazendo a leitura ir para **Nível Lógico BAIXO** (`false` / 0). 
- **Mapeamento dos Pinos**:
    - **Botão SELECIONAR** (Preto): Conectado ao pino `eBSP_GPIO_BTN_SELECT` (GPIO 6).
    - **Botão ENTER** (Vermelho): Conectado ao pino `eBSP_GPIO_BTN_ENTER` (GPIO 4).

---

### 2. Algoritmo de Debounce e Varredura (`BspButton.c`)

Devido à mecânica interna dos botões físicos, ao serem pressionados eles geram pequenas oscilações elétricas rápidas (_chattering_ ou ruído mecânico). Para evitar que um único clique dispare dezenas de toques acidentais, o sistema aplica um filtro de **Debounce**:

- **Frequência de Varredura (_Polling_)**: O temporizador do sistema chama a função `BspButton_Poll()` a cada **10 ms** (100 Hz).
- **Validação por 3 Amostras Consecutivas**:
    - O código mantém um contador de amostras (`sampleCount`) e um nível candidato (`candidateLevel`).
    - Uma mudança de estado só é aceita se o botão mantiver o novo nível estável por **3 leituras seguidas** (`dBUTTON_DEBOUNCE_SAMPLES = 3`).
    - Como a amostragem roda a cada 10 ms, o filtro exige um tempo de estabilização de **20 a 30 ms**.
- **Detecção na Borda de Descida (_Falling Edge_)**:
    - O evento de clique só é gerado no instante exato em que o botão passa de solto para pressionado (`stableLevel == false`). Pressionar e segurar o botão não gera eventos repetidos infinitos.


---

### 3. Fila Circular de Eventos (FIFO)

Para garantir que nenhum clique do usuário seja perdido enquanto o processador está ocupado desenhando a tela ou processando pacotes de dados, o `BspButton.c` possui uma **fila de eventos em memória**:

- **Capacidade**: Guarda até **8 eventos** (`dBUTTON_QUEUE_SIZE = 8`).
- **Funcionamento de Fila Circular**:
    - Quando o debounce confirma um clique, a função `BspButton_Push()` insere o evento (`eBSP_BUTTON_EVENT_SELECT` ou `eBSP_BUTTON_EVENT_ENTER`) no final da fila.
    - A tarefa periódica da tela chama `BspButton_GetEvent()` para consumir os eventos em ordem de chegada e limpar a fila.

---

### 4. Navegação e Aplicação na Interface (`BspScreen.c`)

Os eventos da fila chegam à função `BspScreen_HandleEvent()` que aciona a navegação da máquina de estados:

- **Na Tela de Menu (`eSCREEN_MENU`)**:
    - **`SELECIONAR`**: Alterna o destaque azul entre as opções do menu (MPU ou BMP) alterando o índice `bspScreen.selected`.
    - **`ENTER`**: Confirma a opção destacada e altera a variável da tela atual para `eSCREEN_MPU` ou `eSCREEN_BMP`.
- **Nas Telas dos Sensores (`eSCREEN_MPU` e `eSCREEN_BMP`)**:
    - **`ENTER`**: Aciona o botão de retorno `"VOLTAR"`, fazendo o sistema regressar imediatamente para o menu principal.


`BspScreen_HandleEvent()`




---

# Funções e funcionamento do BUTÃO

configuração do hardware por meio da lib lgpiod e mapeamento dos pinos 
eBSP_GPIO_BTN_SELECT / eBSP_GPIO_BTN_ENTER e GPIOD_LINE_VALUE_ACTIVE


Polling, chamada da função `BspButton_Poll()` a cada **10 ms** (100 Hz)

na verificação de pressionamento dos botões temos uma variável dBUTTON_DEBOUNCE_SAMPLES = 3 que so aceita o pressionamento se a variável identificar 3 leituras seguidas, o que equivale a um tempo de estabilização de 20 a 30 ms 

o sistema  evita cliques repetidos ao pressionar e segurar o botão. O evento do clique so é inserido na fila no momento exato em que a transição passa de solto pra pressionado "stableLevel == false"


Buffer de cliques, o sistema conta com uma variável dBUTTON_QUEUE_SIZE = 8 que armazena cliques com capacidade de 8 para quando o sistema tiver ocupado escrevendo a tela não perder o evento

a fila que armazena os eventos captados é consumida periodicamente por meio da função `BspButton_GetEvent()`

temos variáveis para identificar qual item da tela é selecionado, qual foi confirmado e a tela atual. A função BspScreen_HandleEvent() verifica qual evento ocorreu e toma a medida. Em seguida a função `BspScreen_Update()` é acionada para atualização da tela no cairo

---

O **`Main.c`** é o **maestro e orquestrador central** do Nó 3. Ele não executa a lógica de desenho nem faz a interpretação matemática dos dados diretamente; o seu papel é **conectar, inicializar, monitorar e encerrar limpos todos os outros submódulos** (`BspGpio`, `BspButton`, `Fusion`, `BspScreen` e `MqttWrapper`).

O funcionamento dele está estruturado em **5 etapas fundamentais**:

---

### 1. Sequência de Inicialização (_Boot Sequence_)

Ao rodar o executável (ex: `./cascata [host] [porta]`), o `main()` executa uma sequência ordenada de setup:

1. **Leitura de Parâmetros**: Aceita IP/host e porta via linha de comando (padrão: `localhost` na porta TLS `8883`).
2. **Hardware (`BspGpio_Init` e `BspButton_Init`)**: Inicializa o chip de GPIO do Raspberry Pi 5 e os filtros de debounce dos botões físicos.
3. **Fusão de Dados (`Fusion_Init`)**: Prepara as estruturas na RAM e os mutexes do módulo de fusão.
4. **Comunicação MQTT (`Main_BrokerInit`)**: Configura o wrapper de rede.

---

### 2. Configuração de Rede e Segurança TLS (`Main_BrokerInit`)

Antes de se conectar ao broker Mosquitto, a função monta a estrutura de configuração:

- **Credenciais**: Define o Client ID (`no3_display`), o usuário (`no3`) e a senha (vinda da variável de ambiente `MQTT_PASSWORD` ou a padrão `"triolink"`).
- **Criptografia TLS (Porta 8883)**: Aponta para o certificado CA seguro em `/etc/mosquitto/certs/ca.crt`.
- **Mensagem de Testamento (_Last Will and Testament - LWT_)**: Deixa configurado no broker que, se o Nó 3 cair abruptamente sem avisar, o broker deve publicar automaticamente no tópico `status/rasp3` o JSON: `{"timestamp": ..., "Status": "OFFLINE"}` com flag retida.
- **Callback de Mensagens**: Associa o recebimento de mensagens à função `Fusion_OnMessage`.

---

### 3. Ações de Conexão e Reconexão (`Main_OnConnected`)

Assim que a conexão MQTT é confirmada pelo broker:

1. Chama `Fusion_Subscribe()`, assinando os tópicos de telemetria (`fusion/bmp_mpu`) e de status (`status/#`).
2. Publica no tópico `status/rasp3` a mensagem informando que o Nó 3 está ativo: `{"timestamp": ..., "Status": "ONLINE"}` (com flag _retained_ ativada).

---

### 4. Thread Auxiliar Watchdog (`Main_WatchdogThread`)

O `Main.c` cria uma thread dedicada que roda continuamente em segundo plano a cada **200 ms**:

- **Detecção de Reconexão**: Se a conexão MQTT caiu e voltou, a thread percebe essa transição e chama `Main_OnConnected()` para **refazer as assinaturas de tópicos** e republicar `"ONLINE"` automaticamente (essencial para sessões limpas).
- **Detecção de Queda Geral**: Se a conexão com o broker for perdida, ela chama `Fusion_OnBrokerDisconnected()`, travando o mutex do `Fusion` e zerando os status para **OFFLINE** no display na mesma hora.

---

### 5. Loop Principal e Encerramento Limpo (_Graceful Shutdown_)

- **Passagem de Controle**: Com as threads de rede e watchdog ativas, o `main()` entrega a execução principal para o loop da interface gráfica chamando `BspScreen_Run(argc, argv)`.
- **Desconexão Limpa (`Main_BrokerDeinit`)**: Quando o programa é encerrado (pelo fechamento da janela ou via `Ctrl+C` / `SIGINT`):
    1. Publica proativamente `{"Status": "OFFLINE"}` no tópico `status/rasp3`.
    2. Aguarda 300 ms (`usleep`) para garantir a transmissão do pacote na rede.
    3. Encerra a biblioteca MQTT (`Mqtt_Wrapper_Deinit`).
    4. Finaliza a thread watchdog (`pthread_join`).
    5. Desliga com segurança as linhas de hardware do Raspberry Pi (`BspGpio_Deinit`).

---

### 📌 Resumo em uma frase:

> O **`Main.c`** é o orquestrador que liga os botões, o display e o módulo de dados, abre o canal MQTT seguro com TLS/certificados, mantêm uma thread **Watchdog** vigiando a saúde da conexão e garante que, ao desligar, o sistema avise a rede e libere os pinos da GPIO de forma segura.

---
Resumindo o funcionamento do **Nó 3** em pequenas frases diretas divididas por cada módulo do projeto:

---

### 1. Orquestração e Ciclo de Vida (`Main.c`)

- **Inicialização em Sequência**: Inicializa a GPIO, os botões, as estruturas de fusão e a conexão MQTT segura.
- **Vigilância por Watchdog**: Mantém uma thread dedicada executando a cada 200 ms para monitorar a saúde da rede.
- **Reconexão Automática**: Refaz as assinaturas de tópicos e republica `"ONLINE"` em caso de restabelecimento da conexão.
- **Encerramento Seguro (_Graceful Shutdown_)**: Ao desligar, publica `"OFFLINE"` proativamente, encerra as threads e libera os pinos da GPIO com segurança.

---

### 2. Rede Criptografada e Segurança (`MqttWrapper.c`)

- **Comunicação TLS (Porta 8883)**: Conecta-se ao broker Mosquitto de forma criptografada usando o certificado `ca.crt` e autenticação por usuário/senha.
- **Loop Assíncrono de Rede**: Transmite e recebe pacotes MQTT em segundo plano sem travar a interface gráfica.
- **Testamento de Emergência (_Last Will_)**: Registra previamente no broker a mensagem `"OFFLINE"` retida para ser publicada caso o Nó 3 perca a alimentação de surpresa.

---

### 3. Inteligência e Processamento de Dados (`Fusion.c`)

- **Decodificação JSON**: Extrai via `cJSON` a telemetria dos sensores de temperatura, pressão e eixos inerciais.
- **Avaliação de Saúde Física**: Valida se as leituras estão em faixas ambientais realistas, classificando o estado em `NORMAL` ou `ANORMAL`.
- **Proteção Concorrente por Mutex**: Tranca a memória (`pthread_mutex_lock`) para evitar que a thread de rede e a gráfica leiam/escrevam os dados simultaneamente.
- **Escudo contra Retidos (300 ms)**: Ignora mensagens `"ONLINE"` recebidas nos primeiros 300 ms pós-conexão para evitar leituras falsas de nós desligados (`pendingRetainedOnline`).
- **Timeout de Dados Obsoletos (3000 ms)**: Marca o dado como `stale` se o pacote de telemetria atrasar mais de 3 segundos, exibindo alerta na tela sem travar a aplicação.

---

### 4. Motor Gráfico e Renderização em RAM (`BspScreen.c`)

- **Superfície 2D com Cairo**: Aloca um _framebuffer_ de 320×240 (RGB565) na RAM e desenha gráficos vetoriais, caixas e rótulos.
- **Atualização Diferencial (5 Hz)**: Varre o quadro a cada 200 ms e transmite pelo barramento paralelo de 8 bits (ILI9341) apenas os pixels alterados.
- **Display Virtual (GTK4)**: Abre uma janela de simulação no computador para testar a interface gráfica e a navegação pelo teclado sem necessitar do display físico.

---

### 5. Navegação e Máquina de Estados (`BspScreen.c`)

- **Controle por Estado**: Alterna a exibição entre o **Menu Principal**, a tela do **MPU6050** e a do **BMP280** ajustando variáveis de controle (`screen` e `selected`).
- **Destaque Visual**: Atualiza a borda azul e as informações numéricas em tempo real conforme o comando do usuário.

---

### 6. Leitura dos Botões e Debounce (`BspButton.c` / `BspGpio.c`)

- **Driver de Hardware RP1**: Acessa os pinos físicos do Raspberry Pi 5 via **`libgpiod v2`** com resistores de _pull-up_ internos.
- **Varredura e Filtro de Debounce**: Executa amostragem a 100 Hz (10 ms) e exige 3 leituras consecutivas idênticas (estabilização de 20 a 30 ms) para validar o toque.
- **Disparo sem Repetição**: Captura o evento apenas na borda de descida (quando passa de solto para pressionado), evitando cliques infinitos ao segurar o botão.
- **Fila Circular FIFO (8 Posições)**: Guarda até 8 eventos de clique em um buffer em memória para não perder comandos caso a CPU esteja ocupada desenhando a tela.

---

# BSP SCREEN - CÓDIGO FLUXO E FUNÇÕES

Toda a lógica e o gerenciamento do **framebuffer** do Nó 3 estão concentrados no arquivo **`BspScreen.c`**.

Como o gerenciamento do framebuffer envolve a alocação de memória na RAM, o redesenho vetorial e a transmissão dos pixels para a tela física, essa responsabilidade é dividida em **quatro pontos principais dentro do `BspScreen.c`**:

---

### 1. Alocação e Criação do Framebuffer na RAM (`BspScreen_Run`)
A alocação da superfície de memória de 320×240 pixels em formato RGB565 acontece na inicialização da aplicação:
* **Função**: `BspScreen_Run()`.
* **Trecho de código**: 
  ```c
  bspScreen.surface = cairo_image_surface_create(CAIRO_FORMAT_RGB16_565, 
                                                 dSCREEN_WIDTH, dSCREEN_HEIGHT);
  ```
* **O que faz**: Reserva a região da memória RAM que funciona como o *framebuffer* bruto onde o motor gráfico Cairo irá pintar os quadros.

---

### 2. Desenho / Pincelamento no Framebuffer (`BspScreen_Render`)
A escrita e o desenho dos elementos visuais (fundo, botões, textos e leituras telemétricas) sobre a superfície da RAM ocorrem no redesenho:
* **Função**: `BspScreen_Render()`.
* **Trecho de código**:
  ```c
  cairo_t *cr = cairo_create(bspScreen.surface);
  ```
* **O que faz**: Abre o contexto do Cairo apontado para a superfície em RAM e aciona os métodos de desenho (`BspScreen_DrawMenu`, `BspScreen_DrawMpu`, `BspScreen_DrawBmp`).

---

### 3. Leitura e Envio do Framebuffer ao Display (`BspScreen_PanelFlush`)
A função que lê a matriz do framebuffer e envia os bytes correspondentes para o display físico (aplicando o filtro de retângulo sujo/diferencial) é a:
* **Função**: `BspScreen_PanelFlush()`.
* **Trecho de código**:
  ```c
  cairo_surface_flush(bspScreen.surface);
  data = cairo_image_surface_get_data(bspScreen.surface);
  ```
* **O que faz**: Extrai o ponteiro de dados brutos (`data`) do framebuffer em RAM, compara pixel a pixel com a matriz do quadro anterior (`previousFrame`) e dispara via barramento paralelo apenas a região que sofreu alteração.

---

### 4. Estrutura de Armazenamento (`bspScreen`)

A variável que guarda os ponteiros da superfície e a cópia do quadro anterior fica no topo de **`BspScreen.c`**:
* **Estrutura estática**:
  ```c
  static struct {
      cairo_surface_t *surface;
      uint16_t previousFrame[dSCREEN_HEIGHT][dSCREEN_WIDTH];
      ...
  } bspScreen;
  ```

---

# FRAMEBUFFER - VEJA ISSO

A função **`BspScreen_PanelFlush()`** é o coração da otimização gráfica do Nó 3. O objetivo principal dela é **comparar a imagem nova pintada pelo Cairo na RAM com a imagem anterior** e transmitir via barramento paralelo **apenas o retângulo de pixels que sofreu alteração**.

Vamos analisar a função completa linha por linha, dividida em 4 etapas lógicas:

---

### 1. Declaração de Variáveis e Limites do Retângulo

```c
static void BspScreen_PanelFlush(void) { 
    const uint8_t *data; 
    const uint16_t *row; 
    int stride; 
    uint16_t x; 
    uint16_t y; 
    uint16_t minX = dSCREEN_WIDTH;   // Inicializa com o valor máximo (320)
    uint16_t minY = dSCREEN_HEIGHT;  // Inicializa com o valor máximo (240)
    uint16_t maxX = 0;               // Inicializa com o valor mínimo (0)
    uint16_t maxY = 0;               // Inicializa com o valor mínimo (0)
    bool hasChange = false;          // Flag para saber se houve alguma mudança
```

* **`data` e `row`**: Ponteiros para navegar na memória de imagem da RAM byte a byte e pixel a pixel (16 bits por pixel).
* **`stride`**: A largura em bytes de uma linha inteira na memória RAM.
* **`minX, minY, maxX, maxY`**: Variáveis que guardam as coordenadas da área alterada (*bounding box*). Inicializadas de forma invertida para ir encolhendo/expandindo conforme encontrarmos diferenças.
* **`hasChange`**: Flag booleana que começa como `false` e indica se a tela mudou.

---

### 2. Leitura da Superfície Cairo na RAM

```c
    cairo_surface_flush(bspScreen.surface); 
    data = cairo_image_surface_get_data(bspScreen.surface); 
    stride = cairo_image_surface_get_stride(bspScreen.surface);
```

* **`cairo_surface_flush(...)`**: Força o motor gráfico Cairo a finalizar todos os desenhos vetoriais pendentes e descarregar o resultado bruto na memória RAM.
* **`cairo_image_surface_get_data(...)`**: Pega o ponteiro de memória (`data`) para o início do buffer de pixels na RAM.
* **`cairo_image_surface_get_stride(...)`**: Pega o tamanho real em bytes por linha da imagem (necessário para calcular a posição exata de cada linha de pixels).

---

### 3. Comparação Pixel a Pixel (Varredura de Mudanças)

```c
    for(y = 0; y < dSCREEN_HEIGHT; y++) { 
        row = (const uint16_t *)(data + ((size_t)y * (size_t)stride));
        for(x = 0; x < dSCREEN_WIDTH; x++)
        {
            if((bspScreen.frameValid == false) || (row[x] != bspScreen.previousFrame[y][x]))
            {
                hasChange = true;
                minX = (x < minX) ? x : minX;
                maxX = (x > maxX) ? x : maxX;
                minY = (y < minY) ? y : minY;
                maxY = (y > maxY) ? y : maxY;
            }
        }
    }

    if(hasChange == false) { return; }
```

* **Loop `y` e `x`**: Varre os 320×240 pixels (todos os 76.800 pixels) da superfície.
* **`row = ...`**: Calcula o endereço inicial da linha `y` atual.
* **`if(...)`**: Testa duas coisas:
  1. `bspScreen.frameValid == false`: Se for o primeiro quadro após ligar, aceita tudo.
  2. `row[x] != bspScreen.previousFrame[y][x]`: Compara a cor do pixel novo (`row[x]`) com a cor que foi gravada no quadro anterior (`previousFrame[y][x]`).
* **Cálculo da *Bounding Box***: Se encontrou diferença, ajusta as coordenadas `minX`, `maxX`, `minY` e `maxY` para abranger aquele pixel alterado.
* **`if(hasChange == false) return;`**: **Atalho de Desempenho!** Se nenhum pixel mudou desde a última renderização (ex: menu parado), a função encerra aqui imediatamente, poupando o processador e o barramento.

---

### 4. Configuração da Janela e Transmissão dos Bytes para a Tela Física

```c
    BspScreen_PanelSetWindow(minX, minY, maxX, maxY);
    (void)BspGpio_Write(eBSP_GPIO_LCD_RS, true); 
    (void)BspGpio_Write(eBSP_GPIO_LCD_CS, false);
```

* **`BspScreen_PanelSetWindow(...)`**: Envia os comandos SPI/paralelo ao controlador ILI9341 dizendo: *"Prepare-se para receber dados apenas da coluna `minX` até `maxX` e da linha `minY` até `maxY`"*.
* **`BspGpio_Write(eBSP_GPIO_LCD_RS, true)`**: Seta o pino **RS/DC** em Nível Alto (`HIGH`), avisando o controlador da tela que os próximos bytes são **dados de cor** (e não comandos).
* **`BspGpio_Write(eBSP_GPIO_LCD_CS, false)`**: Baixa o pino **CS** (`Chip Select`), ativando a comunicação com o display.

```c
    for(y = minY; y <= maxY; y++) { 
        row = (const uint16_t *)(data + ((size_t)y * (size_t)stride));
        for(x = minX; x <= maxX; x++)
        {
            BspScreen_PanelWriteByte((uint8_t)(row[x] >> dBYTE_SHIFT));
            BspScreen_PanelWriteByte((uint8_t)(row[x] & dBYTE_MASK));
            bspScreen.previousFrame[y][x] = row[x];
        }
    }

    (void)BspGpio_Write(eBSP_GPIO_LCD_CS, true); 
    bspScreen.frameValid = true; 
}
```

* **Loop `y` (de `minY` a `maxY`) e `x` (de `minX` a `maxX`)**: Percorre **apenas** os pixels contidos dentro do retângulo que mudou.
* **`BspScreen_PanelWriteByte((uint8_t)(row[x] >> dBYTE_SHIFT))`**: Extrai e envia pelo barramento paralelo de 8 bits o **byte mais significativo (MSB)** da cor RGB565 (16 bits).
* **`BspScreen_PanelWriteByte((uint8_t)(row[x] & dBYTE_MASK))`**: Extrai e envia o **byte menos significativo (LSB)** da cor RGB565.
* **`bspScreen.previousFrame[y][x] = row[x]`**: Atualiza a matriz de histórico `previousFrame` com a nova cor para que ela esteja pronta para a próxima comparação.
* **`BspGpio_Write(eBSP_GPIO_LCD_CS, true)`**: Sobe o pino **CS** (`HIGH`), desativando o display.
* **`bspScreen.frameValid = true`**: Marca a flag da estrutura indicando que o quadro gravado na memória é válido.

---

💡 **Resumo do Fluxo:**
1. A função pega o ponteiro da RAM do Cairo.
2. Compara com a matriz do quadro anterior.
3. Se nada mudou, **sai na hora**.
4. Se mudou, descobre o retângulo mínimo afetado, configura o display ILI9341 para essa janela e envia os 2 bytes de cada pixel modificado, atualizando a cópia anterior na RAM.

---

