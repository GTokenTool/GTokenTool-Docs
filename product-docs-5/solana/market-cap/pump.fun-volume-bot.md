---
description: Passo a passo completo do bot de valor de mercado da Pump.fun
hidden: true
---

# Bot de volume Pump.fun

O bot de valor de mercado da Pump.fun é um sistema de negociação automatizada e em lote para o mercado interno da pump.fun: compra e vende nos preços-alvo que você definir. Gere várias contas com folga, execute lotes com eficiência, reduza custo e tempo de operação e use o capital de forma mais inteligente.

## Demonstração em vídeo

{% embed url="https://youtu.be/wwexq1wDYP0" %}
Tutorial em vídeo
{% endembed %}

Com a ferramenta de negociação em lote do bot de valor de mercado da pump.fun, você administra várias contas sem esforço, executa lotes com eficiência, reduz custo e tempo de operação e usa melhor o capital.

## Antes de começar

1. Um computador ou um celular.
2. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. As chaves privadas das carteiras que vão negociar em lote.
4. Os tokens necessários para as negociações em lote.
5. Um pouco de SOL para o GAS das transações.

## Cuidados

1. O bot trabalha em **rota única**: em pool de SOL, só dá para negociar com SOL.
2. Hoje o bot atende apenas pools da pump.
3. Token recém-lançado tem preço instável e normalmente exige **slippage mais alto** para a negociação passar.
4. As falhas de transação quase sempre vêm destes motivos: saldo insuficiente (confira se os parâmetros estão certos), transação expirada (nó lento), operação fora do fluxo (por exemplo, negociar sem consultar o pool antes) ou taxa de rede baixa (dá para aumentar).
5. A sua chave privada não fica armazenada na plataforma: tudo roda no front-end, pode usar tranquilo. Se preferir, opere com uma carteira nova.

## Tutorial do bot de volume Pump.fun

### 1. Conecte a carteira

Abra a página do bot de valor de mercado da Pump.fun: [https://sol.gtokentool.com/zh-CN/market/pumpMarket](https://sol.gtokentool.com/zh-CN/market/pumpMarket). No canto superior direito, clique em conectar carteira e escolha a rede Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-33-41.png" alt=""><figcaption></figcaption></figure>

### 2. Informe o token da negociação em lote

Busque o token pelo contrato e selecione o alvo.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-36-33.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-03.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-13.png" alt=""><figcaption></figcaption></figure>

### 3. Veja o preço atual do token no pool

Com o token escolhido, role até o log no fim da tela para ver o preço atual do token no pool. “Limpar log” apaga as mensagens; se quiser conferir o preço de novo depois de limpar, clique em “Consultar pool”.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-38-28.png" alt=""><figcaption></figcaption></figure>

### 4. Importe as carteiras do lote

Importe as carteiras e consulte os saldos; “Atualizar carteiras” atualiza os saldos e “Excluir tudo” remove todas. Marque as carteiras e clique em “Vender tudo” para vender de uma vez todo o token alvo que estiver nelas. O botão “Excluir” apaga uma carteira individualmente e “Vender” vende todo o token alvo daquela carteira. O ícone de atualizar ao lado do token atualiza o saldo daquele token na carteira.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-39-42.png" alt=""><figcaption></figcaption></figure>

### 5. Ajuste os parâmetros

**Modo de negociação:** Subida → compra tokens; Queda → vende tokens; Girar volume → compra e vende aleatoriamente.

**Preço-alvo:** no modo subida, <mark style="color:purple;">o preço-alvo precisa ser maior que o preço atual do token</mark>. No modo queda, <mark style="color:purple;">o preço-alvo precisa ser menor que o preço atual do token</mark>.

**Valor:** no modo subida, é a quantidade de SOL que você gasta. No modo queda, é a quantidade de tokens que você vende.

* **Tudo:** vende todos os tokens de uma vez, ignorando preço e slippage.
* **Aleatório:** compra/vende tokens aleatoriamente dentro da faixa de valor definida.
* **Fixo:** compra com um valor fixo em SOL ou vende uma quantidade fixa de tokens.

**Chance de compra (%):** no modo girar volume, a probabilidade de executar uma compra.

**Chance de venda (%):** no modo girar volume, a probabilidade de executar uma venda.

**Valor de compra:** a faixa de valor das compras.

**Percentual de venda (%):** o percentual de tokens vendido.

**Quantidade mínima para vender:** quanto ainda precisa sobrar do token alvo para o bot parar de vender e só comprar.

**Intervalo de execução:** o tempo entre cada compra ou venda, em segundos.

**Slippage:** o custo máximo aceitável em cada transação. Para token recém-lançado, use um slippage mais alto.

**Gas:** influencia a velocidade da transação — em princípio, quanto mais taxa de rede, mais rápido.

* Padrão: 500000 de gas extra, algo como 0.000175 SOL.
* Rápido: 1000000 de gas extra, algo como 0.00035 SOL.
* Outro: você digita o valor de gas que quiser.

**Rodadas de volume:** define o número de operações. <mark style="color:purple;">Com esse valor definido, o bot para sozinho ao atingir o número, sem precisar parar na mão.</mark> Todas as carteiras rodarem uma vez conta como uma rodada.

**Multithread:** com multithread ligado, as carteiras competem entre si; é normal uma carteira nova falhar na primeira transação e melhorar depois de uma rodada.

{% hint style="warning" %}
Se o nosso nó não atender ao número de threads que você precisa, compre um nó privado.

Se clicar em parar e as threads não pararem, clique em parar mais algumas vezes; escolher vender tudo também encerra automaticamente.
{% endhint %}

**Parâmetros do modo subida:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-41-57.png" alt=""><figcaption></figcaption></figure>

**Parâmetros do modo queda:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-49-31.png" alt=""><figcaption></figcaption></figure>

**Parâmetros do modo girar volume:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-51-18.png" alt=""><figcaption></figcaption></figure>

### 6. Comece a negociar em lote

Marque as carteiras e clique em “Iniciar” para começar; o log acompanha em tempo real. Ao final, clique em “Ver hash” no log, copie o hash e confira o registro no [explorador de blocos](https://solscan.io/), ou use o ícone de atualizar ao lado do token para ver se a negociação passou.

**Exemplo no modo subida:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-47-29.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-17-53.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Atenção**: este bot trabalha principalmente com moedas do mercado interno da PUMP. Se o token já foi lançado na Raydium, use o outro bot e escolha Raydium AMM.
{% endhint %}

## Perguntas frequentes (FAQ)

### Q: Por que o meu pool não aparece?

**A:** Hoje o bot não suporta tokens Token2022; pools desse tipo podem não ser encontrados.

### Q: Ao importar vários endereços para girar volume anti-sanduíche, o número de operações é por endereço ou total?

**A:** É o total de todos os endereços. Cada endereço faz uma compra + uma venda e isso conta como uma operação. As carteiras se revezam no volume até atingir o total definido.

### Q: Dá para usar este bot para pegar meme coin no lançamento?

**A:** A ferramenta existe para o projeto controlar o próprio mercado, não para caçar lançamentos. Até dá para negociar com ela, mas não compra e vende na velocidade de um PEPE BOT; esse recurso não existe por enquanto.

### Q: Quantas carteiras posso importar?

**A:** Para manter a operação estável e fluida, o ideal é importar menos de 100 carteiras por vez.

### Q: A plataforma tem acesso à minha chave privada?

**A:** De jeito nenhum: a chave privada não fica armazenada na plataforma, tudo roda no front-end, pode usar tranquilo. Se preferir, opere com uma carteira nova.

[_**GTokenTool | kit de ferramentas Solana: criação de tokens, airdrop em lote, bots de market making e mais**_](https://sol.gtokentool.com)

**Seguro, open source e com a experiência tudo-em-um mais prática para usuários Solana.**

Comunidade GTokenTool:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter: [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">reserva-se o direito de modificar, alterar ou cancelar este aviso a qualquer momento, a seu exclusivo critério e por qualquer motivo, sem aviso prévio. As informações acima são apenas para referência; o GTokenTool não faz qualquer recomendação ou garantia sobre ativos virtuais, produtos ou promoções nesta plataforma. O preço dos ativos virtuais oscila muito e investir ou negociar ativos virtuais envolve riscos elevados. Invista com cautela.</mark>_
