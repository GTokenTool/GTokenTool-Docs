---
description: "Bot de valor de mercado da Sui: carteiras em lote compram, vendem e geram volume automaticamente."
---

# Como usar o bot de volume da Sui

O bot de valor de mercado da GTokenTool na Sui usa carteiras em lote para comprar, vender ou gerar volume em intervalos definidos, com três modos: elevar o preço, derrubar o preço e gerar volume. Basta importar as carteiras, escolher a moeda base e o token de destino, ajustar os parâmetros e iniciar.

A taxa da plataforma é de **0.02 SUI por transação on-chain**, e o Gas da rede é pago à parte.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Um computador ou celular.
2. Carteira Sui Wallet instalada (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
3. As chaves privadas das carteiras que vão operar em lote.
4. Os tokens necessários para as operações em lote.
5. SUI e tokens da pool em quantidade suficiente nas carteiras; saldo curto faz a transação falhar.

## Passo a passo

### 1. Abra o bot e conecte a carteira

Bot de valor de mercado: [https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

Na página, confirme no canto superior direito que a rede é a «Mainnet» e clique em «Conectar carteira». Recomendamos a Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar carteira no canto superior direito"><figcaption><p>Confirme a Mainnet no canto superior direito e clique em «Conectar carteira»</p></figcaption></figure>

### 2. Escolha o par de tokens

<figure><img src="../.gitbook/assets/en-sui3-volume-pair.png" alt="Par de tokens"><figcaption><p>Par de tokens: moeda base e token de destino</p></figcaption></figure>

**Moeda base (moeda de valor):** clique na área da moeda base e escolha SUI, USDC ou USDT na janela que abrir:

<figure><img src="../.gitbook/assets/en-sui3-volume-base-token.png" alt="Escolha da moeda base"><figcaption><p>Moeda base: SUI / USDC / USDT</p></figcaption></figure>

**Token de destino:** clique na área do token de destino e informe o tipo completo do token Sui (formato `0x…::module::SYMBOL`, por exemplo `0x0eab…369c::echo::ECHO`), busque e selecione. A carteira precisa estar conectada para buscar tokens on-chain.

<figure><img src="../.gitbook/assets/en-sui3-volume-target-token.png" alt="Escolha do token de destino"><figcaption><p>Token de destino: informe o tipo completo e busque</p></figcaption></figure>

### 3. Escolha o modo e ajuste os parâmetros

* **Compra (elevar o preço):** o preço-alvo precisa ficar acima do atual; o valor é a quantidade de SUI a gastar.
* **Venda (derrubar o preço):** o preço-alvo precisa ficar abaixo do atual; o valor é a quantidade de tokens a vender.
* **Gerar volume:** compras e vendas aleatórias, com probabilidade de compra/venda, valores e limite mínimo configuráveis.

<figure><img src="../.gitbook/assets/en-sui3-volume-sell-mode.png" alt="Parâmetros do modo de venda"><figcaption><p>Parâmetros do modo de venda (derrubar o preço)</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-volume-wash-mode.png" alt="Parâmetros do modo de volume"><figcaption><p>Parâmetros do modo de geração de volume</p></figcaption></figure>

Sobre os parâmetros de execução:

* **Intervalo de execução:** segundos entre uma compra e uma venda.
* **Slippage:** perda máxima aceita em cada transação; em tokens recém-lançados, vale aumentar um pouco.
* **Escolha da DEX:** selecione o tipo de pool correto, senão a transação pode falhar.
* **GAS:** cerca de 0.01 SUI por padrão, 0.02 SUI no modo rápido, e dá para personalizar.
* **Configurações avançadas:** multithread (carteiras competindo, com alguma chance de falha), limite máximo de compra, número de rodadas etc., abertas conforme a necessidade.

### 4. Importe as carteiras do bot

Clique na aba «Carteiras do bot» à direita (ou em «Gerenciar carteiras») e depois em «Importar carteira»:

* importe a chave privada de carteiras existentes ou gere um lote de carteiras novas;
* depois de importar, use «Atualizar carteiras» para renovar os saldos e «Excluir todas» para limpar;
* só as carteiras marcadas participam das operações.

<figure><img src="../.gitbook/assets/en-sui3-volume-bot-wallets.png" alt="Carteiras do bot"><figcaption><p>Carteiras do bot: importe e marque as que vão operar</p></figcaption></figure>

### 5. Comece a rodar

Volte para a aba «Bot de valor de mercado», marque as carteiras e clique em «Iniciar»; o log aparece em tempo real. Para parar, clique em «Parar». Cada execução gera um registro.

<figure><img src="../.gitbook/assets/en-sui3-volume-run-log.png" alt="Log de execução"><figcaption><p>Log de execução: iniciar / parar, registros e preço atual</p></figcaption></figure>

## Resultado e cuidados

* A transação foi para a blockchain quando o log mostra sucesso e o Suiscan exibe a operação.
* Slippage, preço-alvo, Gas e multithread influenciam a taxa de sucesso; em tokens recém-lançados, comece com valores pequenos.
* As chaves privadas são usadas apenas para assinar no navegador; a plataforma não guarda nada. Depois de usar, o ideal é trocar de carteira.
* A taxa é de **0.02 SUI por transação**, mais o Gas da rede, valendo o que aparece na página.
* Trocar de aba do navegador, minimizar a janela, hibernar ou bloquear o computador pode atrasar a execução; fechar a página interrompe as próximas transações.

## Dúvidas frequentes

### P: Por que o token de destino não aparece na busca?

**R:** É preciso informar o tipo completo do token Sui (`0x…::module::SYMBOL`), não apenas o endereço. Além disso, a carteira precisa estar conectada para buscar.

### P: Por que as transações falham o tempo todo?

**R:** Normalmente é slippage baixo, Gas insuficiente, pool de DEX errada ou saldo curto na carteira. Aumente slippage e Gas e tente de novo.

### P: As chaves privadas estão seguras?

**R:** Elas só assinam localmente e não são enviadas à plataforma. Ainda assim, use carteiras dedicadas com pouco saldo e troque-as depois da operação.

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
