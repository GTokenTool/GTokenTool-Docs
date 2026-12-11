---
description: Vender de vários endereços ao mesmo tempo os tokens de um pool V2 do PancakeSwap, com quantidade própria por endereço e tudo empacotado no mesmo bloco para não derrubar o preço.
---

# Vender no PancakeSwap V2 com um clique

A **venda com um clique do GTokenTool** funciona nos pools de liquidez V2 do PancakeSwap: você importa várias carteiras, define a quantidade de cada uma, e aprovação, venda e taxa de serviço vão juntas, caindo no mesmo bloco sempre que possível.

É a opção para tokens que já migraram para o PancakeSwap V2 ou que sempre negociaram num pool V2. Token ainda no mercado interno da FOUR.MEME usa a [venda FOUR com um clique](four-sell.md); pool V3 de liquidez concentrada usa a [venda no PancakeSwap V3 com um clique](pancakeswap-v3-sell.md).

## Antes de começar

1. Um computador ou um celular.
2. Uma carteira na BSC ([tutorial de instalação da MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. O endereço do token e a moeda de base do par dele no PancakeSwap V2 (normalmente WBNB ou USDT).
4. A chave privada das carteiras com o token, com BNB reservado para o Gas em cada uma.

## Passo a passo

### 1. Abra a página e confirme a rede

Abra `https://www.gtokentool.com/FourSell?chainId=56` e confirme se a rede no canto superior direito é a **BNB Chain**.

Esta página não precisa de carteira conectada: as carteiras entram por chave privada importada ou gerada na própria página.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Página da venda com um clique: confirme a BNB Chain no canto superior direito</p></figcaption></figure>

### 2. Informe o endereço do token e escolha SWAP (V2)

Cole o endereço do contrato do token, confira se nome, símbolo e decimais que aparecem abaixo estão certos e clique em **SWAP (V2)** em “Escolha da DEX”.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-01.png" alt=""><figcaption><p>Escolha SWAP (V2) e informe o endereço do token e a moeda de base</p></figcaption></figure>

### 3. Escolha a moeda de base

“Escolher moeda de base” vem com WBNB; você pode trocar por uma moeda comum na lista ou colar o endereço do contrato.

Moeda de base errada faz o pool não ser encontrado e a página avisa “cotação não carrega”. Nesse caso, veja no PancakeSwap com qual moeda esse token forma par no V2 (WBNB, USDT, BUSD etc.) e use a correta. Quando aparece “Pool deste token encontrado em SWAP (V2)”, a rota está disponível.

### 4. Defina o slippage

“Slippage” vem em 10%: a cotação de cada carteira é descontada nesse percentual e vira o valor mínimo de venda. Slippage pequeno demais falha com facilidade; grande demais aceita um preço pior.

### 5. Importe ou gere as carteiras

Clique em “Gerar carteiras” ou “Importar carteiras” para abrir a gestão de carteiras:

* **Gerar carteiras**: informe a quantidade e clique em “Gerar”; as carteiras ficam criptografadas no navegador deste computador. Exporte as chaves privadas na hora, como backup.
* **Importar carteiras**: basta colar uma chave privada por linha.

Deixe pelo menos 0,001 BNB de Gas em cada carteira.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-02.png" alt=""><figcaption><p>Gestão de carteiras: importe chaves privadas ou gere carteiras novas</p></figcaption></figure>

### 6. Preencha a quantidade de venda linha por linha

Na coluna “Quantidade de venda (símbolo do token)”, informe a quantidade de cada carteira:

* Mesmo valor: preencha “Quantidade de venda unificada” e clique em “Aplicar a todas”;
* Para vender tudo: clique em “Máx.” na linha;
* Toda linha precisa de valor; linha em branco gera aviso.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-03.png" alt=""><figcaption><p>Três carteiras com quantidades próprias; a taxa de serviço é somada por faixa</p></figcaption></figure>

### 7. Clique em “Venda com um clique”

Ao clicar, a página faz em sequência: **buscar cotação → buscar nonce → simular o lote inteiro → assinar localmente → enviar o bundle → esperar o empacotamento**. Se qualquer simulação falhar, o processo para antes da assinatura e você não gasta nada.

Quando dá certo, “Status” mostra **On-chain** e a lista abaixo traz a aprovação e a venda de cada carteira mais a taxa de serviço paga pela primeira carteira; o hash abre no explorador de blocos.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-04.png" alt=""><figcaption><p>Venda concluída: aprovação, venda e taxa de serviço já empacotadas on-chain</p></figcaption></figure>

## Resultado e cuidados

* Vender de vários endereços no mesmo bloco reduz o impacto de uma venda grande no preço — sem garantia de vender no topo.
* A taxa de serviço é de 0,008 BNB por endereço (até 10 endereços); acima de 10, todos passam a 0,005 BNB por endereço. A primeira carteira paga tudo, e cada carteira reserva mais uns 0,001 BNB de Gas.
* A moeda de base tem de ser a mesma do pool V2 do token; senão a cotação não carrega. O V2 é o pool padrão de taxa fixa.
* Se a simulação não passar, nada vai on-chain e nenhuma taxa é cobrada; corrija saldo, aprovação ou cotação primeiro.
* A chave privada só assina localmente. Use carteiras novas, feitas só para isso, e troque depois de vender.

## Perguntas frequentes

### P: V2 ou V3, como escolher?

**R:** Veja em que tipo de pool está a liquidez. O PancakeSwap V2 é o pool padrão de taxa fixa; o V3 é pool de liquidez concentrada, separado por faixa de taxa. Escolher a DEX errada na página faz a cotação não carregar.

### P: O que informar na moeda de base?

**R:** A outra moeda do par no pool V2. Na maioria das vezes é WBNB, mas também aparece USDT, BUSD e outras; na dúvida, veja o par na página do token no PancakeSwap.

### P: Por que aparece uma transação de aprovação?

**R:** Quando a carteira ainda não autorizou o token para a rota V2, o sistema aprova automaticamente antes de vender; aprovação e venda aparecem as duas na lista de resultados.

### P: Como a taxa de serviço é calculada?

**R:** Até 10 endereços, 0,008 BNB por endereço; acima de 10, todos caem para 0,005 BNB por endereço. A primeira carteira paga tudo, e cada carteira reserva mais uns 0,001 BNB de Gas.

### P: A chave privada fica segura?

**R:** A chave privada só assina localmente e não é enviada a servidor. Use carteiras novas, feitas para isso, e troque depois de vender.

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
