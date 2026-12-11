---
description: Vender de vários endereços ao mesmo tempo um token do mercado interno da FOUR.MEME, com quantidade própria por endereço e tudo empacotado no mesmo bloco para não derrubar o preço.
---

# Vender FOUR com um clique

A **venda com um clique do GTokenTool** coloca os tokens de várias carteiras no mesmo lote de transações: cada carteira tem a sua quantidade de venda, e aprovação, venda e taxa de serviço vão juntas, caindo no mesmo bloco sempre que possível. Este artigo usa um token do mercado interno da FOUR.MEME como exemplo; se o seu token já migrou para o PancakeSwap, use a [venda no PancakeSwap V2 com um clique](pancakeswap-v2-sell.md) ou a [venda no PancakeSwap V3 com um clique](pancakeswap-v3-sell.md).

## Antes de começar

1. Um computador ou um celular.
2. Uma carteira na BSC ([tutorial de instalação da MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. O endereço do token da FOUR.MEME que vai ser vendido — e o token ainda precisa estar em negociação no mercado interno.
4. A chave privada das carteiras com o token, com BNB reservado para o Gas em cada uma.

## Passo a passo

### 1. Abra a página e confirme a rede

Abra `https://www.gtokentool.com/FourSell?chainId=56` e confirme se a rede no canto superior direito é a **BNB Chain**.

Esta página **não precisa de carteira conectada**: as carteiras entram por chave privada importada ou gerada na própria página, e a chave só é usada no seu computador.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Página da venda com um clique: confirme a BNB Chain no canto superior direito</p></figcaption></figure>

### 2. Informe o endereço do token e escolha FOUR.MEME

Cole o endereço do contrato do token em “Endereço do token”. Depois que o contrato é lido, a página mostra **nome, símbolo e decimais**, para você confirmar que é o token certo.

Em seguida, clique em **FOUR.MEME** em “Escolha da DEX”. A página verifica se existe um pool desse token ainda ativo no mercado interno da FOUR.MEME; a rota só está disponível quando aparece “Pool deste token encontrado na FOUR.MEME”.

Se aparecer “Este token já migrou da FOUR.MEME”, o mercado interno foi encerrado: escolha **SWAP (V2)** ou **SWAP (V3)**.

<figure><img src="../.gitbook/assets/kunbang-four-sell-01.png" alt=""><figcaption><p>Informe o endereço, escolha FOUR.MEME e confirme que o pool está disponível</p></figcaption></figure>

### 3. Defina o slippage

“Slippage” vem em 10% e define o mínimo que cada carteira aceita receber: a cotação é descontada nesse percentual e vira o valor mínimo de venda; abaixo disso, a ordem não executa.

Meme coin oscila muito, então slippage pequeno demais falha com facilidade. Mas não suba para perto de 100% só para garantir a execução: você pode acabar vendendo a um preço muito ruim.

### 4. Importe ou gere as carteiras

Clique em “Gerar carteiras” ou “Importar carteiras” para abrir a gestão de carteiras.

* **Gerar carteiras**: informe a quantidade e clique em “Gerar”. As carteiras novas ficam criptografadas no navegador deste computador. Exporte as chaves privadas na hora e guarde o backup: depois de limpar o cache, trocar de aparelho ou reinstalar o navegador, não tem como recuperar.
* **Importar carteiras**: cole uma chave privada por linha na caixa “Importar chaves privadas”.

Feche a janela quando terminar; as carteiras aparecem na tabela abaixo. Cada carteira precisa de um pouco de BNB para o Gas — pelo menos 0,001 BNB.

<figure><img src="../.gitbook/assets/kunbang-four-sell-02.png" alt=""><figcaption><p>Gestão de carteiras: importe chaves privadas ou gere carteiras novas</p></figcaption></figure>

### 5. Preencha a quantidade de venda linha por linha

Na coluna “Quantidade de venda (símbolo do token)”, informe a quantidade de cada carteira.

* Se for a mesma quantidade, preencha “Quantidade de venda unificada” e clique em “Aplicar a todas”.
* Para vender tudo de uma carteira, clique em “Máx.” na linha; o saldo atual do token é preenchido.
* Toda linha precisa de valor; se alguma ficar em branco, a página diz qual carteira está sem preencher.

O “Total de venda” acima da tabela soma todas as carteiras — confira se o total está certo.

<figure><img src="../.gitbook/assets/kunbang-four-sell-03.png" alt=""><figcaption><p>Três carteiras com quantidades próprias; a taxa de serviço é somada por faixa</p></figcaption></figure>

### 6. Clique em “Venda com um clique”

Ao clicar em “Venda com um clique”, a página executa nesta ordem:

1. **Cotação**: lê a cotação atual de cada carteira e usa como valor mínimo de venda;
2. **Nonce**: lê o próximo nonce de cada carteira;
3. **Simulação do lote**: simula tudo antes; se qualquer transação não passar, para e não cobra nada;
4. **Assinatura local**: assina cada transação no seu computador;
5. **Envio do bundle / espera do empacotamento**: entrega o lote ao nó de bundle e espera entrar no bloco.

Quando dá certo, “Status” vira **On-chain** e a lista abaixo traz cada transação do lote (aprovação e venda de cada carteira, mais a taxa de serviço paga pela primeira carteira); cada hash abre no explorador de blocos.

<figure><img src="../.gitbook/assets/kunbang-four-sell-04.png" alt=""><figcaption><p>Venda concluída: aprovação, venda e taxa de serviço já empacotadas on-chain</p></figcaption></figure>

## Resultado e cuidados

* Vender de vários endereços no mesmo bloco reduz o impacto de uma venda grande no preço. É redução de impacto, não garantia de vender no topo.
* A taxa de serviço é de 0,008 BNB por endereço (até 10 endereços); acima de 10, todos passam a 0,005 BNB por endereço. A primeira carteira paga tudo, e cada carteira reserva mais uns 0,001 BNB de Gas.
* Se a simulação não passar, nada vai on-chain e nenhuma taxa é cobrada; corrija saldo, aprovação ou cotação conforme o aviso da página.
* Token no mercado interno da FOUR usa a página da FOUR; depois de migrar para o PancakeSwap V2/V3, use a venda com um clique da versão correspondente.
* A chave privada só assina localmente. Use carteiras novas, feitas só para isso, e troque depois de vender.

## Perguntas frequentes

### P: Preciso conectar a carteira antes?

**R:** Não. A venda com um clique usa chaves privadas importadas (ou carteiras geradas no seu computador) e não depende de conexão com carteira do navegador.

### P: Por que aparece uma “transação de aprovação” na lista de sucesso?

**R:** Se alguma carteira ainda não tinha autorizado o token para o contrato de venda, o sistema envia primeiro uma aprovação e depois a venda. As duas aparecem no resultado — é o fluxo normal.

### P: Como a taxa de serviço é calculada?

**R:** Até 10 endereços, 0,008 BNB por endereço; acima de 10, todos caem para 0,005 BNB por endereço. A primeira carteira paga tudo. Cada carteira ainda precisa de cerca de 0,001 BNB de Gas.

### P: A chave privada fica segura?

**R:** A chave privada só assina no navegador, localmente, e não é enviada a servidor. Ainda assim, use carteiras novas, feitas para isso, troque depois de vender e não faça isso em carteira onde você guarda ativos.

### P: O que fazer quando aparece “cotação não carrega”?

**R:** Primeiro confirme se a DEX está certa: token ainda no mercado interno da FOUR pede **FOUR.MEME**; token já migrado pede **SWAP (V2)/(V3)**. Se a DEX estiver certa, provavelmente o pool está raso demais ou o nó não respondeu naquele momento — tente de novo em instantes.

### P: Quantas carteiras no máximo?

**R:** Até 46 carteiras. Quanto mais carteiras, mais transações em um único empacotamento; vale começar com um lote pequeno.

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
