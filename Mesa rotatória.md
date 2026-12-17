
![[Pasted image 20261210103615.png|420]]



# sensores para telemetria
- sensor de corrente
- sensor de temperatura
- sensor de inclinação
- sensor de efeito hall
- sensor de fim de curso

---

![[Pasted image 20261211073207.png|569]]

a ordem é o seguinte entt...
_fonte entrada dos fios vem de fora, saída da fonte, disjuntor,  alimentação do driver... ai saindo do driver tem os fios pro micro, e entrando nele temos os fios do motor e o micro tem alimentação de uma fonte propria. A questão dos sensores seria posicionados conectados e alimentados no micro._

---

# Conexão do motor com o driver
### Conexão das bobinas do motor (NEMA 23)

A maioria dos NEMA 23 tem 4 fios (2 fases):
- **Fase A:** ligue uma bobina em **A+** e **A-**.
- **Fase B:** ligue a outra bobina em **B+** e **B-**.

- **Como identificar os pares:** se os fios não tiverem identificação no datasheet, use um multímetro em continuidade/resistência para achar quais dois fios formam uma bobina (ou encoste dois fios e tente girar o eixo com a mão; se sentir resistência extra, eles são da mesma fase).

- **Sentido de giro:** se o motor girar ao contrário do esperado, inverta os fios de uma das bobinas (por exemplo, troque **A+** com **A-**).

- **Atenção:** nunca ligue ou desconecte os fios do motor com o driver energizado.

### Fonte de alimentação (VDC)

- Conecte o positivo da fonte DC em **VCC** ou **V+** e o negativo em **GND** (respeitando a faixa do seu modelo, tipicamente entre **24V e 50V DC**)

- Use uma fonte DC compatível com a soma das correntes e picos do sistema, sem inverter a polaridade.

### Sinais da controladora (PUL / DIR / ENA)

- **PUL+ / PUL-:** recebe os pulsos de passo.
- **DIR+ / DIR-:** define o sentido de rotação.
- **ENA+ / ENA- (Enable):** habilita ou libera o motor (muitas vezes pode ficar desconectado se o driver habilitar por padrão, conforme o manual do seu modelo).

- A forma exata de ligar os `+` e `-` depende da sua controladora (ex.: Arduino, PLC ou placa CNC) e da tensão lógica de saída dela (5V ou 24V, com resistor se necessário conforme o manual do driver). 

### Ajuste das chaves (DIP switches)

Antes de ligar, confira a serigrafia na lateral/tampa do DM556 para ajustar: 
- **Corrente:** ajuste conforme a corrente nominal do seu NEMA 23 (muitos DM556 trabalham até cerca de 4,0 A RMS / 5,6 A de pico, mas você deve respeitar o limite do seu motor para não superaquecer).

- **Micropassos:** define quantos pulsos por volta o motor exigirá (ex.: 400, 800, 1600 etc.), equilibrando suavidade e velocidade máxima. 

---

# Esquema de ligação dos sinais (ESP32 -> DM556)

A maioria das breakout boards com ESP32 (como placas rodando FluidNC ou Grbl_ESP32) trabalha com lógica de **3,3V ou 5V** (via buffers/shifters na placa). Os optoacopladores do DM556 aceitam sinais de 5V diretamente (e normalmente funcionam bem com 3,3V dependendo da placa, mas confira se sua placa tem saída 5V nos terminais).

Faça a ligação em **Catodo Comum**:

- **Pino PULL do eixo na placa ESP32** → **PUL+** do DM556
- **Pino DIR do eixo na placa ESP32** → **DIR+** do DM556
- **GND da placa ESP32** → **PUL-** e **DIR-** do DM556 (faça um _jumper_ interligando PUL- e DIR- ao GND)
- **ENA+ e ENA-:** deixe **desconectados** inicialmente (o DM556 já vem habilitado por padrão quando não recebe sinal no Enable; se precisar usar o Enable da placa, ligue o pino EN da placa em **ENA+** e o GND em **ENA-**, ajustando a inversão no firmware se necessário).

### Atenção à tensão lógica (3,3V vs 5V)

- **Se a saída da sua breakout board for 5V:** ligue direto, sem resistores.
- **Se a saída for direto dos pinos do ESP32 (3,3V):** a maioria dos DM556 dispara normalmente em 3,3V, mas se notar perda de passos ou que o motor não gira, verifique se sua placa possui jumpers para selecionar **5V** nas saídas de sinal ou se usa CI buffer (como 74HC245 / 74AHCT125).
- **Nunca ligue** se sua placa enviar 12V ou 24V nos sinais sem usar resistores limitadores (geralmente 1 kΩ a 2 kΩ em série), senão queimará os optoacopladores do driver.

| Conexão        | Origem                    | Destino no DM556    | Observação                              |
| -------------- | ------------------------- | ------------------- | --------------------------------------- |
| **Pulso**      | Pino STEP do eixo (ESP32) | **PUL+**            | Sinal de passo                          |
| **Direção**    | Pino DIR do eixo (ESP32)  | **DIR+**            | Sentido de giro                         |
| **Referência** | **GND** da placa ESP32    | **PUL-** e **DIR-** | Interligar os dois negativos ao GND     |
| **Motor**      | Bobinas do NEMA 23        | **A+, A-, B+, B-**  | Fase A e Fase B                         |
| **Potência**   | Fonte DC (24V a 50V)      | **V+ (VCC) e GND**  | Não misturar com a fonte da placa ESP32 |
|                |                           |                     |                                         |
