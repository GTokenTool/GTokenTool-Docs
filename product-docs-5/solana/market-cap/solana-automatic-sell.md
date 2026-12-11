---
hidden: true
---

# 📤 Venda automática Solana

## Antes de começar

1. Um computador ou um celular.
2. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. As chaves privadas das carteiras que vão negociar em lote.
4. Os tokens necessários para as negociações em lote.
5. Um pouco de SOL para o GAS das transações.

## Cuidados

1. O bot trabalha em **rota única**: em pool de SOL, só dá para negociar com SOL.
2. O bot suporta todos os tipos de pool.
3. Token recém-lançado tem preço instável e normalmente exige **slippage mais alto** para a negociação passar.
4. As falhas de transação quase sempre vêm destes motivos: saldo insuficiente (confira se os parâmetros estão certos), transação expirada (nó lento), operação fora do fluxo (por exemplo, negociar sem consultar o pool antes) ou taxa de rede baixa (dá para aumentar).
5. A sua chave privada não fica armazenada na plataforma: tudo roda no front-end, pode usar tranquilo. Se preferir, opere com uma carteira nova.

## Fluxo da venda automática Solana

### 1. Conecte a carteira

Abra a página da venda automática Solana: [https://sol.gtokentool.com/zh-CN/market/AutoSell](https://sol.gtokentool.com/zh-CN/market/AutoSell). No canto superior direito, clique em conectar carteira e escolha a rede Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. Informe o token da negociação em lote

Busque o token pelo contrato e selecione o alvo.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

Depois, escolha a moeda base correspondente.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. Veja o id do pool

Com o token escolhido, role até o log no fim da tela para ver o id do pool atual e o preço atual. “Limpar log” apaga as mensagens; se quiser conferir o id do pool de novo depois de limpar, clique em “Consultar pool”.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. Ajuste os parâmetros

**Modo de negociação:** comprar e depois vender; só vender, sem comprar.

**Valor:** há quatro formas de escolher.

* Tudo: compra todos os tokens de uma vez, ignorando preço e slippage.
* Aleatório: compra tokens aleatoriamente dentro da faixa de valor definida.
* Fixo: compra uma quantidade fixa em SOL.
* Percentual aleatório: compra tokens aleatoriamente dentro da faixa percentual definida.

**Quantidade a vender (%):** o percentual do valor a vender.

**Variação de preço (%):** define o preço de venda. Em <mark style="color:purple;">comprar e depois vender</mark>: se a variação for 2% e a compra foi a 100, a venda sai a 102. Em <mark style="color:purple;">só vender, sem comprar</mark>: se a variação for 2% e o preço atual for 100, o preço de venda é 102 e todas as carteiras vendem a 102. <mark style="color:purple;">Se o preço não for atingido dentro do tempo de venda, a venda sai pelo preço do momento em que o tempo termina.</mark>

**Tempo de venda:** o intervalo entre a compra e a execução da venda, em segundos.

**Intervalo de execução:** o intervalo entre uma carteira e outra, em segundos.

**Slippage:** o custo máximo aceitável em cada transação. Para token recém-lançado, use um slippage mais alto.

**RPC:** o nó padrão é público e mais lento; se precisar de velocidade, informe o seu próprio nó RPC.

**PUMP não consegue consultar o pool**: ative esta opção quando a PUMP não conseguir consultar o pool.

**Escolher DEX automaticamente**: quando você sabe qual é a DEX, dá para escolher manualmente. Quando não sabe, ative esta opção. <mark style="color:purple;">Se a negociação não passar com a DEX escolhida na mão, mude para escolha automática e tente de novo.</mark>

**Gas:** influencia a velocidade da transação — em princípio, quanto mais taxa de rede, mais rápido.

* Padrão: 500000 de gas extra, algo como 0.000175 SOL.
* Rápido: 1000000 de gas extra, algo como 0.00035 SOL.
* Outro: você digita o valor de gas que quiser.

{% hint style="warning" %}
Se o nosso nó não atender ao número de threads que você precisa, compre um nó dedicado.

Se clicar em “Parar” e as threads não pararem, clique mais algumas vezes. Se você escolher vender tudo, elas param automaticamente.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. Importe as carteiras do lote e ajuste os parâmetros

Importe as carteiras e consulte os saldos; “Atualizar carteiras” atualiza os saldos, o botão “Excluir” remove uma carteira e “Vender” vende por uma carteira individual. Preencha “variação de preço” e “tempo de venda”. <mark style="color:purple;">Se você já configurou acima, pode deixar em branco: todas as carteiras usam os parâmetros de cima, e você também pode definir os parâmetros de cada carteira separadamente.</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. Comece a negociar em lote

O log de negociação aparece em tempo real.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

[_**GTokenTool | kit de ferramentas Solana: criação de tokens, airdrop em lote, bots de market making e mais**_](https://sol.gtokentool.com)

**Seguro, open source e com a experiência tudo-em-um mais prática para usuários Solana.**

Comunidade GTokenTool:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter:  [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">reserva-se o direito de modificar, alterar ou cancelar este aviso a qualquer momento, a seu exclusivo critério e por qualquer motivo, sem aviso prévio. As informações acima são apenas para referência; o GTokenTool não faz qualquer recomendação ou garantia sobre ativos virtuais, produtos ou promoções nesta plataforma. O preço dos ativos virtuais oscila muito e investir ou negociar ativos virtuais envolve riscos elevados. Invista com cautela.</mark>_
