sobre clk boot e reset, anotei que:

3 tipos de boot: bt1 x, bt0 0 - memŕia flash (modo padrão) bt1 0, bt0 1 - boot loader (código de fábrica, da pra gravar sem stlink) bt1 1, bt0 1 - Sram (usado em depuração pra nn desgastar a flash)

!fahs não é volátil mas a ram é sim!

3 tipos de reset: power on reset: reseta tudo (liga/desliga) system on reset: reseta o o processador e os periféricos , matém so o depurador (botão de reset) processor reset: reseta so o processador (via código)

3 fontes de clock primária: HSE (clk extermo ou cristal), HSI (16MHz): são ociladores externo e interno, geradores de clk PLL multiplicador de frquência

2 secundárias: LSI E LSE, ociladores de baixa velocidade interno e externo (usados para gera o clk dorelogio do micro)

termos importantes: RCC - periférico que controla todo o sistema de clok e reset IWDG/IDWT - é um contador que detecta falas de software e é alimentado pelo LSI