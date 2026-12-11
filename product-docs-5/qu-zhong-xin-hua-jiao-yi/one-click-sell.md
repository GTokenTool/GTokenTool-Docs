---
description: "Venda com um clique: qual escolher entre FOUR.MEME, PancakeSwap V2 e V3, taxas e segurança da chave privada."
---

# Venda com um clique (FOUR / V2 / V3)

A venda com um clique é uma entrada única, com três DEXs para escolher: **mercado interno da FOUR.MEME**, **SWAP (V2)** e **SWAP (V3)**. Você importa várias carteiras, informa a quantidade de venda de cada uma, e a aprovação, a venda e a taxa de serviço vão juntas na transação, caindo no mesmo bloco sempre que possível — assim uma venda grande não afunda o preço de uma vez.

Qual usar depende de onde está a liquidez do token hoje. O passo a passo de cada DEX está nos três tutoriais abaixo:

* [Vender na FOUR com um clique](../kun-bang-zhuan-qu/four-sell.md): o token ainda está no mercado interno da FOUR.MEME.
* [Vender no PancakeSwap V2 com um clique](../kun-bang-zhuan-qu/pancakeswap-v2-sell.md): o token está num pool V2 padrão.
* [Vender no PancakeSwap V3 com um clique](../kun-bang-zhuan-qu/pancakeswap-v3-sell.md): o token está num pool V3 de liquidez concentrada e você precisa escolher o Fee Tier.

## Antes de começar

1. Um computador ou um celular.
2. Uma carteira na BSC ([tutorial de instalação da MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. O endereço do token que vai ser vendido e em qual DEX ele está: FOUR, V2 ou V3.
4. No V2 e no V3, confirmar a moeda de base; no V3, também a faixa de taxa (0,01% / 0,05% / 0,25% / 1%).
5. A chave privada das carteiras que vão vender, com cerca de 0,001 BNB de Gas reservado em cada uma.
6. Taxa de serviço: até 10 endereços, 0,008 BNB por endereço; acima de 10, todos passam a 0,005 BNB por endereço. A primeira carteira paga tudo de uma vez.

## Passo a passo

### 1. Descubra primeiro em qual pool está o token

* Ainda no mercado interno da FOUR.MEME: use a venda com um clique da FOUR.
* Já migrou para o PancakeSwap V2: use SWAP (V2).
* Está num pool V3 de liquidez concentrada: use SWAP (V3) e confirme o Fee Tier.

Escolher a DEX errada faz a cotação não carregar.

### 2. Abra a página da venda com um clique e escolha a DEX

Abra [https://www.gtokentool.com/FourSell?chainId=56](https://www.gtokentool.com/FourSell?chainId=56) e confirme se a rede no canto superior direito é a **BNB Chain**. A página não precisa de carteira conectada.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Página da venda com um clique: confirme a BNB Chain no canto superior direito</p></figcaption></figure>

Em “Escolha da DEX”, clique na opção certa: FOUR.MEME, SWAP (V2) ou SWAP (V3).

### 3. Preencha token, moeda de base e slippage

* Informe o endereço do contrato do token e confira nome, símbolo e decimais.
* No V2 e no V3, escolha a moeda de base; no V3, escolha também o Fee Tier.
* Defina o slippage: a cotação de cada carteira é descontada nesse percentual para virar o valor mínimo de venda. Slippage pequeno demais faz a transação falhar; grande demais pode aceitar um preço ruim.

### 4. Importe ou gere as carteiras

Clique em “Gerar carteiras” ou “Importar carteiras”:

* **Gerar carteiras**: informe a quantidade e gere; as carteiras ficam criptografadas no navegador deste computador. Exporte as chaves privadas na hora, como backup.
* **Importar carteiras**: cole uma chave privada por linha.

Deixe pelo menos 0,001 BNB de Gas em cada carteira.

### 5. Preencha a quantidade de venda linha por linha

Na coluna “Quantidade de venda”, informe o valor de cada carteira:

* Mesma quantidade: preencha “Quantidade de venda unificada” e clique em “Aplicar a todas”.
* Vender tudo: clique em “Máx.” na linha.
* Toda linha precisa de valor; linha em branco gera aviso.

### 6. Clique em “Venda com um clique”

A página busca a cotação → busca o nonce → simula o lote inteiro → assina localmente → envia o bundle → espera o empacotamento. Se qualquer simulação falhar, o processo para antes da assinatura e você não gasta nada.

Quando dá certo, o status fica **On-chain** e a lista abaixo mostra aprovação, venda e taxa de serviço de cada carteira; o hash abre no explorador de blocos.

## Resultado e cuidados

* Vender de vários endereços no mesmo bloco reduz o impacto de uma venda grande no preço. É redução de impacto, não garantia de vender no topo.
* A taxa de serviço é escalonada por endereço e a primeira carteira paga tudo; cada carteira ainda precisa do seu Gas.
* A chave privada só é usada para assinar localmente e não vai para servidor. Use carteiras novas, feitas só para isso, e troque depois de vender.
* Se a simulação não passar, nada vai on-chain e nenhuma taxa é cobrada; corrija saldo, aprovação ou cotação conforme o aviso da página.
* O limite é de 46 carteiras. A página atende mainnet e testnet, mas a operação real é na mainnet.

## Perguntas frequentes

### P: FOUR, V2 ou V3, como escolher?

**R:** Olhe onde está a liquidez: ainda no mercado interno da FOUR, escolha FOUR; já migrou para o PancakeSwap V2, escolha SWAP (V2); está num pool V3 de liquidez concentrada, escolha SWAP (V3).

### P: Como descobrir o Fee Tier do V3?

**R:** Abra o pool desse token no PancakeSwap, veja a taxa (0,01% / 0,05% / 0,25% / 1%) e escolha a mesma faixa na página. Na dúvida, o sintoma de errar é “a cotação não carrega”.

### P: Como a taxa de serviço é calculada?

**R:** Até 10 endereços, 0,008 BNB por endereço; acima de 10, todos caem para 0,005 BNB por endereço. A primeira carteira paga tudo, e cada carteira reserva cerca de 0,001 BNB para o Gas.

### P: A chave privada fica segura?

**R:** A chave privada só assina localmente e não é enviada a servidor. O ideal é usar carteiras novas, feitas só para isso, e trocá-las depois da venda.

### P: Por que aparece uma transação de aprovação?

**R:** Quando a carteira ainda não autorizou o token para a rota correspondente, o sistema aprova automaticamente antes de vender; aprovação e venda aparecem as duas na lista de resultados.

## Conecte-se ao GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Comunidade no Telegram**: [Entre no grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [Acompanhe as novidades](https://x.com/gtokentool)
* **Documentação oficial**: [Ver documentação no GitBook](https://docs.gtokentool.com/)
* **Código aberto**: [Visite o repositório no GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Vídeos**: [Inscreva-se no canal do YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de risco e isenção de responsabilidade**
>
> O GTokenTool reserva-se o direito de modificar, alterar ou cancelar este aviso a qualquer momento, a seu exclusivo critério e por qualquer motivo, sem aviso prévio.
>
> As informações acima são apenas para referência; o GTokenTool não faz qualquer recomendação ou garantia sobre ativos virtuais, produtos ou promoções nesta plataforma. O preço dos ativos virtuais oscila muito e investir ou negociar ativos virtuais envolve riscos elevados. **Invista com cautela.**
