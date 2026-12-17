
---

# Framebuffer

``` C
BspScreen_Run()
//reserva a memória na RAM pra funcionar como FrameBuffer onde o motor gráfico Cairo irá desenhar
bspScreen.surface = cairo_image_surface_create(CAIRO_FORMAT_RGB16_565, dSCREEN_WIDTH, dSCREEN_HEIGHT);

BspScreen_Render() //redesenha a tela a 200ms
//abre um contexo cairo com o frame buffer e chama os métodos de desenho
cairo_t *cr = cairo_create(bspScreen.surface);
-> BspScreen_DrawMenu(), BspScreen_DrawMpu(), BspScreen_DrawBmp()// métodos de desenho

// estrutura que guarda todos os dados d tela, incluindo o frame anterior usado para comparação
static struct {
cairo_surface_t *surface;
uint16_t previousFrame[dSCREEN_HEIGHT][dSCREEN_WIDTH];
...
} bspScreen;

  
BspScreen_PanelFlush()
cairo_surface_flush(bspScreen.surface); // garante que o Cairo terminou de desenhar na superficie
data = cairo_image_surface_get_data(bspScreen.surface); // ponteiro para o inicio do frame buffer
stride = cairo_image_surface_get_stride(bspScreen.surface); // numero de bytes entre o inicio de uma linha e o inicio da proxima


// comparação pixel a pixel entre o frame anterior (o armazenado na struct) e o atual
for(y = 0; y < dSCREEN_HEIGHT; y++) { ... }

//ver o que isso faz e como ele esreve na tela
BspScreen_PanelSetWindow(...)
BspGpio_Write(eBSP_GPIO_LCD_RS, true)
BspGpio_Write(eBSP_GPIO_LCD_CS, false)
```


---
# cairo

``` C
cairo_create(bspScreen.surface) //Conecta o motor vetorial ao buffer RGB565 de 320×240 na RAM
cairo_arc(), cairo_stroke(), cairo_fill() //Desenha os círculos dos LEDs de status e os contornos arredondados das caixas e botões
cairo_select_font_face(), cairo_show_text() //Renderiza os textos e valores dos sensores com fontes limpas em qualquer tamanho desejado
cairo_destroy(cr) //Finaliza a pintura na memória RAM`
BspScreen_PanelFlush() //transmite a tela
```

## Comparação pixel a pixel
``` C

for(y = 0; y < dSCREEN_HEIGHT; y++)
{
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

## Transmissão dos pixel alterados
```C
for(y = minY; y <= maxY; y++)
{ 
	row = (const uint16_t *)(data + ((size_t)y * (size_t)stride)); 
	for(x = minX; x <= maxX; x++)
	{ 
		BspScreen_PanelWriteByte((uint8_t)(row[x] >> dBYTE_SHIFT));
		BspScreen_PanelWriteByte((uint8_t)(row[x] & dBYTE_MASK)); 
		// Grava a cor nova no buffer antigo para a próxima comparação bspScreen.previousFrame[y][x] = row[x]; 
	}
}
```

---
### SLIDE DO BSP SCREEN EXPICAÇÃO DE CADA PONTO

- **Inicialização e Controle:** Configuração inicial, reset e escrita no display.
- **Renderização na RAM (Cairo):** Alocação de memória (320x240) e desenho prévio do fundo.
- **Navegação entre Telas:** Troca de interfaces via enumeração e leitura de botões.
- **Simulação Virtual (GTK4):** Exibição em janela para testes sem display físico.
- **Atualização Dinâmica:** Monitoramento contínuo de valores para atualizar a tela.

---
# Cuidados com os botões

O **Pull-Up** elimina o ruído de ponto flutuante enquanto o botão está parado, e o **Debounce de 3 amostras** elimina o ruído mecânico do momento do clique.
```c
void BspButton_Poll(void) {
    for(index = 0; index &lt; dBUTTON_COUNT; index++) {
        if(BspGpio_Read(buttonConfig[index].pin, &amp;level) == true) {
            BspButton_Process(index, level); // Amostra o botão a cada 10 ms
        }
    }
}
```

**A solução**: Com a variável `dBUTTON_DEBOUNCE_SAMPLES = 3`, a função de _polling_ (que roda a cada 10 ms) só aceita a mudança de estado se o pino mantiver o novo valor **estável por 3 leituras consecutivas**

**Buffer FIFO e Navegação Visual (** **BspButton.c** **+** **BspScreen.c** **)**

- **Fila Circular de 8 Posições**: Armazena até 8 cliques em memória. Se o processador estiver ocupado desenhando a tela ou transmitindo dados na rede, o clique do usuário não é perdido.
- **Consumo e Redesenho**: A rotina `BspScreen_HandleEvent()` retira o evento da fila, altera a variável da tela/botão ativo (`screen`/`selected`) e dispara o redesenho pelo **Cairo** através da função `BspScreen_Update()`.

---
# mudança de estado da tela e atualização
![[Pasted image 20261217073443.png]]

---


# BSPBUTTON.C
O sistema dos botões foi desenvolvido com O Pull-Up habilitado, dessa forma o ruído de ponto flutuante é eliminado enquanto o botão está parado, e o Debounce de 3 amostras elimina o ruído mecânico do momento do clique.


O sistema realiza polling a cada 10 ms (100 Hz) nos botões com filtro de 3 amostras contra cliques falsos, armazenando até 8 eventos em um buffer FIFO para que nenhum comando seja perdido.

- **Configuração Inicial**: **Correto!** (`BspButton_Init()` reseta a fila e estados; `BspGpio_Init()` abre o chip RP1 `/dev/gpiochip0`).
- **Polling a 100 Hz**: **Correto!** (`BspButton_Poll()` executa a amostragem a cada 10 ms).
- **Buffer FIFO**: **Correto!** (Fila circular `dBUTTON_QUEUE_SIZE = 8` para não perder cliques enquanto a CPU processa).
- **Pull-Up**: **Correto!** (Configurado via `libgpiod v2` para evitar o estado flutuante do pino quando solto).
- **Debounce de 3 Amostras**: **Correto!** (Exige 3 leituras idênticas seguidas = 20 a 30 ms de sinal estável contra ruído mecânico).
- **Mudança no Estado da Tela**: **Correto como consequência!**


### **📌 Como deve ficar a lista do `BspButton.c`:**

```
# BspButton.c (Lógica dos Botões)

• Inicialização de Software: Reseta a fila FIFO e prepara os estados iniciais dos botões
• Polling (100 Hz): Função BspButton_Poll() executada a cada 10 ms para ler a GPIO
• Debounce (3 Amostras): Exige 3 leituras idênticas seguidas (20-30 ms) para ignorar ruído
• Detecção de Borda de Descida: Gera o clique apenas no momento exato de Solto -&gt; Pressionado
• Fila FIFO (Buffer de 8 Posições): Armazena os eventos para que nenhum clique seja perdido

```
---

### 📌 Resumo de Funcionamento do `BspScreen.c`

* **Driver do Display (ILI9341)**: É responsável pela inicialização de baixo nível, pulso de reset físico (`LCD_RST`) e escrita de dados/comandos através do barramento paralelo de 8 bits.
* **Renderização em RAM (Cairo 320×240)**: Aloca a memória para uma superfície de 320×240 pixels (RGB565) na RAM e usa a biblioteca **Cairo** para desenhar os fundos, caixas de dados, botões e textos.
* **Navegação por Máquina de Estados**: Alterna a exibição entre as telas (`MENU`, `MPU`, `BMP`) mapeadas por enums (`screen` e `selected`), identificando qual botão foi pressionado para trocar o estado.
* **Display Virtual (Janela GTK4)**: Gera uma janela de simulação no computador que espelha a imagem da RAM, permitindo testar o visual do Cairo e a navegação pelo teclado sem necessitar do display físico.
* **Atualização Diferencial e Periódica (5 Hz)**: Faz verificações periódicas a cada 200 ms e compara a imagem nova com a anterior, transmitindo ao display apenas o retângulo de pixels que sofreu alteração.

---

O **Main.c** é o orquestrador que liga os botões, o display e o módulo de dados, abre o canal MQTT seguro com TLS/certificados, mantêm uma thread **Watchdog** vigiando a saúde da conexão e garante que, ao desligar, o sistema avise a rede e libere os pinos da GPIO de forma segura.

---
# BspGpio.C

lgpiod inicializa o acesso aos GPIO da RPI5
Funções de Escrita e Leitura de Baixo Nível
Configuração de Sentido e Resistores Internos
**Mapeamento dos Pinos Físicos**


_A_ _libgpiod_ _é a camada que faz a ponte entre o nosso código C e o hardware da Raspberry Pi 5, permitindo ler os botões e controlar o barramento do display diretamente pelo sistema operacional_

---

O `BspButton` funciona como o **produtor** que coloca os cliques na fila, e o `BspScreen` é o **consumidor** que tira os cliques da fila e atualiza a interface visual.

```c
// Dentro de BspScreen_OnPollTick() event = BspButton_GetEvent(); // Retira o primeiro item da fila FIFO 

	while(event != eBSP_BUTTON_EVENT_NONE) { BspScreen_HandleEvent(event); // Consome o evento e altera as variáveis da tela 
	changed = true; 
	event = BspButton_GetEvent(); // Pega o próximo item, se houver 
	} 
	if(changed == true)
	{ 
		BspScreen_Update(); // Redesenha a tela na RAM e envia ao display 
	}
```

---
# como a tela é trocada

```python

BspButton_Poll() ⮕ BspButton_Push() ⮕ BspButton_GetEvent() ⮕ 
BspScreen_HandleEvent() ⮕ BspScreen_Update()

```

- Poll verifica os cliques e se foram válidos
- Push coloca o evento na lista se for válido
- Get evento pega o evento mais antigo da lista
- Handle atualiza as variáveis de estado
- Update redesenha a nova tela no display


---
# FUSION.C

O Fusion é o responsável por toda a coleta e o tratamento dos dados, validando a coerência das informações recebidas para garantir a confiabilidade do sistema.

Fusion.c (Processamento de Dados e Regras de Negócio)
• Parser JSON (cJSON): Decodifica as mensagens recebidas no tópico fusion/bmp_mpu 
• Avaliação de Saúde: Classifica os dados em NORMAL ou ANORMAL com base em faixas aceitáveis 
• Controle de Staleness: Monitora timeouts para identificar dados obsoletos ou perda de sinal 
• Gerenciamento de Status: Controla o estado ONLINE/OFFLINE dos nós remotos (status/#) 
• Thread-Safety (Mutex): Garante acesso seguro aos dados compartilhados entre MQTT e Display



### Funções  de assinatura MQTT
Fusion_Init() 
Fusion_Subscribe()
Fusion_OnMessage()
**Fusion_GetBmp()** **/** **Fusion_GetMpu()**

- zera os estados temporizadores dos sensores
- assina tópicos
-  callback , identifica de qual tópico a mensagem veio
- chamada para ler dados coletados

### Funções de verificação de dados
 Fusion_HandleBmpMpu() / Fusion_ParseBmpObject() / Fusion_ParseMpuObject() 
**Fusion_EvaluateBmp()** **/** **Fusion_EvaluateMpu()**
**Fusion_IsStale()**:
**Fusion_HandleStatus()**

- decodifica o payload json
-  verifica normalidaade dos dados
- trata as mensagens de status dos 3 nós

---

# CUIDADOS DO SISTEMA

1. **Proteção contra Falso ONLINE**  
   *Descarta mensagens antigas salvas no broker nos primeiros 300 ms da conexão, confirmando o nó como ONLINE apenas quando os dados do sensor chegam ao vivo.*

2. **Proteção a queda Abrupta de Nós**  
   *Se um nó perder a alimentação ou o cabo de rede de repente, o próprio broker MQTT publica automaticamente a mensagem de OFFLINE em todos os nós e manda para a rede.*

3. **Desconexão Limpa (Shutdown Seguro)**  
   *Ao encerrar normalmente, o sistema envia o status OFFLINE e aguarda 300 ms para garantir a entrega da mensagem na rede antes de fechar.*

4. **Tratamento de Dados Obsoletos**
   *Se o sensor ficar mais de 3 segundos sem enviar atualizações, o sistema marca a leitura como ultrapassada (stale) sem travar a interface.*

5. **Watchdog de Conexão (Queda do Broker)**  
   *Uma thread monitora o broker a cada 200 ms e, se a conexão cair, força imediatamente o status de todos os nós remotos para OFFLINE.*

7. **Proteção por Mutex (Thread-Safety de Memória)**  
   *Usa travas de segurança (mutex) para evitar que a thread de rede e a thread da tela acessem as mesmas variáveis ao mesmo tempo, prevenindo corrupção de dados.*

