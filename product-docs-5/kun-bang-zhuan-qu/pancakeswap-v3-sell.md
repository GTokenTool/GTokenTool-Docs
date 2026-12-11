---
description: Vender de vários endereços ao mesmo tempo os tokens de um pool V3 de liquidez concentrada do PancakeSwap, com quantidade própria por endereço e tudo empacotado no mesmo bloco.
---

# Vender no PancakeSwap V3 com um clique

A **venda com um clique do GTokenTool** funciona nos pools V3 de liquidez concentrada do PancakeSwap: você importa várias carteiras, define a quantidade de cada uma, e aprovação, venda e taxa de serviço vão juntas, caindo no mesmo bloco sempre que possível.

A diferença em relação ao V2 é que **o mesmo par pode ter várias faixas de taxa** (0,01%, 0,05%, 0,25% e 1%). Na hora de vender, escolha o Fee Tier do pool real, senão a cotação não carrega. Token ainda no mercado interno da FOUR.MEME usa a [venda FOUR com um clique](four-sell.md); pool V2 padrão usa a [venda no PancakeSwap V2 com um clique](pancakeswap-v2-sell.md).

## Antes de começar

1. Um computador ou um celular.
2. Uma carteira na BSC ([tutorial de instalação da MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. O endereço do token, a moeda de base do par e a faixa de taxa do pool V3 em que o token está.
4. A chave privada das carteiras com o token, com BNB reservado para o Gas em cada uma.

## Passo a passo

### 1. Abra a página e confirme a rede

Abra `https://www.gtokentool.com/FourSell?chainId=56` e confirme se a rede no canto superior direito é a **BNB Chain**. Esta página não precisa de carteira conectada.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Página da venda com um clique: confirme a BNB Chain no canto superior direito</p></figcaption></figure>

### 2. Informe o endereço do token e escolha SWAP (V3)

Cole o endereço do contrato, confira nome, símbolo e decimais e clique em **SWAP (V3)** em “Escolha da DEX”.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-01.png" alt=""><figcaption><p>Escolha SWAP (V3), a moeda de base e o Fee Tier</p></figcaption></figure>

### 3. Escolha a moeda de base

“Escolher moeda de base” vem com WBNB; dá para escolher outra moeda comum na lista ou colar o endereço da moeda de base.

A moeda de base tem de ser a mesma do pool V3 em que o token está; se estiver errada, a página avisa que a cotação não carrega.

### 4. Escolha o Fee Tier

Em “Fee Tier”, escolha a faixa de taxa do pool: **0,01% / 0,05% / 0,25% / 1%**.

O mesmo par pode ter pools em faixas diferentes, mas a liquidez costuma se concentrar em uma delas. Faixa errada não carrega a cotação; a rota só fica disponível quando a página mostra “Pool deste token encontrado em SWAP (V3)”.

Na dúvida sobre a faixa, veja a taxa do pool na página do token no PancakeSwap.

### 5. Defina o slippage

“Slippage” vem em 10%: a cotação de cada carteira é descontada nesse percentual e vira o valor mínimo de venda. Em pool V3 de liquidez concentrada o preço pode se mover mais rápido; em pool raso vale afrouxar um pouco, mas não leve o slippage ao extremo só para garantir a execução.

### 6. Importe ou gere as carteiras

Clique em “Gerar carteiras” ou “Importar carteiras”:

* **Gerar carteiras**: informe a quantidade e clique em “Gerar”; as carteiras ficam criptografadas neste computador. Exporte as chaves privadas na hora, como backup;
* **Importar carteiras**: uma chave privada por linha.

Deixe pelo menos 0,001 BNB de Gas em cada carteira.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-02.png" alt=""><figcaption><p>Gestão de carteiras: importe chaves privadas ou gere carteiras novas</p></figcaption></figure>

### 7. Preencha a quantidade de venda linha por linha

Na coluna “Quantidade de venda (símbolo do token)”, informe a quantidade de cada carteira; se for o mesmo valor, use “Aplicar a todas”, e para vender tudo clique em “Máx.” na linha. Toda linha precisa de valor.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-03.png" alt=""><figcaption><p>Três carteiras com quantidades próprias; a taxa de serviço é somada por faixa</p></figcaption></figure>

### 8. Clique em “Venda com um clique”

Ao clicar, a página faz em sequência: **buscar cotação → buscar nonce → simular o lote inteiro → assinar localmente → enviar o bundle → esperar o empacotamento**. Se a simulação não passar, o processo para antes da assinatura e você não gasta nada.

Quando dá certo, “Status” mostra **On-chain** e a lista abaixo traz a aprovação e a venda de cada carteira mais a taxa de serviço paga pela primeira carteira.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-04.png" alt=""><figcaption><p>Venda concluída: aprovação, venda e taxa de serviço já empacotadas on-chain</p></figcaption></figure>

## Resultado e cuidados

* Vender de vários endereços no mesmo bloco reduz o impacto de uma venda grande no preço — sem garantia de vender no topo.
* A taxa de serviço é de 0,008 BNB por endereço (até 10 endereços); acima de 10, todos passam a 0,005 BNB por endereço. A primeira carteira paga tudo, e cada carteira reserva mais uns 0,001 BNB de Gas.
* No V3 o Fee Tier precisa estar certo (0,01% / 0,05% / 0,25% / 1%); errado, a cotação não carrega.
* Se a simulação não passar, nada vai on-chain e nenhuma taxa é cobrada; em pool raso, afrouxe o slippage com moderação, sem exagerar só para executar.
* A chave privada só assina localmente. Use carteiras novas, feitas só para isso, e troque depois de vender.

## Perguntas frequentes

### P: Como descobrir o Fee Tier?

**R:** Abra a página do pool desse token no PancakeSwap, veja a taxa (0,01%, 0,05%, 0,25% ou 1%) e escolha a mesma faixa na página. O sintoma de errar é “a cotação não carrega”.

### P: V3 ou V2, como escolher?

**R:** Veja em que tipo de pool está a liquidez. O V3 é pool de liquidez concentrada, separado por faixa de taxa; o V2 é o pool padrão de taxa fixa. Escolher a DEX errada faz a cotação não carregar.

### P: Por que aparece uma transação de aprovação?

**R:** Quando a carteira ainda não autorizou o token para a rota V3, o sistema aprova automaticamente antes de vender; aprovação e venda aparecem as duas na lista de resultados.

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
