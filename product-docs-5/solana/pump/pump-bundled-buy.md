---
description: Compre um token da pump.fun com várias carteiras importadas no mesmo Jito Bundle.
---

# Comprar Pump com um clique

«Compra em lote com carteiras importadas» permite que várias carteiras comprem juntas, pela rota, na mesma Jito Bundle. A apresentação da página diz: até cerca de **10** carteiras na curva interna da Pump e no PumpSwap, e cerca de **15** na Raydium; a taxa de serviço é de **0.005 SOL por carteira** (0.001 SOL para membros) e, junto com a gorjeta do Jito, sai da **primeira carteira importada**; o slippage é fixo em 100%.

## Tutorial em vídeo

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## Preparação

1. Uma carteira Solana ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)), na rede **Solana Mainnet**.
2. O endereço do token a comprar e as carteiras importadas que vão comprar.
3. Em cada carteira, reserve, conforme o guia da página: o valor da compra da linha × 1.01, mais cerca de 0.007 SOL de Gas; a primeira carteira importada ainda cobre o total da taxa de serviço e a gorjeta do Jito.
4. **Custos (valem os que a página mostrar no momento)**: a taxa aparece como **0.005 SOL**; as faixas de gorjeta vêm em **0.0001** / rápido **0.0003** / turbo **0.0008** SOL.

## Passo a passo

### 1. Abra a página de compra em lote

Acesse: [https://sol.gtokentool.com/zh-CN/pump/pumpBuy](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)

O título da página é «Compra em lote com carteiras importadas». Clique em **Connect** para conectar a carteira.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-01-full.png" alt="Página inteira de compra em lote, sem carteira conectada"><figcaption><p>Tela completa sem conexão: token da compra, lista de carteiras e gorjeta de aceleração</p></figcaption></figure>

### 2. Informe o token da compra

Em «01 Token da compra», preencha ou selecione o token conforme o texto «selecione ou informe o endereço do token».

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-02-token.png" alt="Campo do token da compra vazio"><figcaption><p>Selecione ou informe o endereço do token a comprar</p></figcaption></figure>

### 3. (Opcional) Compre para um endereço específico

O campo «Comprar os tokens para um endereço específico (opcional)” explica: os tokens comprados vão para o endereço informado; se ficar em branco, vão para a própria conta. Há o botão «Carteira atual» (conforme a dica da página).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-03-recv-optional.png" alt="Campo opcional de endereço de recebimento"><figcaption><p>Preencha um endereço de recebimento se quiser; em branco, a compra vai para a carteira importada correspondente</p></figcaption></figure>

### 4. Importe as carteiras e defina as quantidades

Em «02 Lista de carteiras», clique em «Importar carteiras». O estado vazio avisa: nenhuma carteira importada; clique em «Importar carteiras» para adicionar. A tabela tem as colunas #, endereço, saldo de SOL, quantidade da compra e ação. A área de totais mostra o número de endereços, o saldo de SOL e o total comprado.

{% hint style="warning" %}
As chaves privadas são usadas apenas localmente, para assinar. Não as envie para ninguém. Depois de importar, use «Atualizar carteiras» para conferir o saldo e só então preencha a quantidade de cada linha.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-04-wallets-empty.png" alt="Lista de carteiras de compra em lote vazia"><figcaption><p>Depois de importar, preencha a quantidade de cada linha; sem importação, a lista fica vazia</p></figcaption></figure>

### 5. Defina a gorjeta e envie

Em «03 Gorjeta de aceleração», escolha padrão / rápido / turbo ou um valor personalizado. Sem conexão, o botão é **Connect**; conectado e com o total da compra conferido, envie pelo botão da página e confirme na carteira. Se o bundle não for on-chain, segundo o guia não há cobrança de taxa de serviço nem de gorjeta (este tutorial não mostra captura de hash de sucesso).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-05-tip-fee.png" alt="Gorjeta de aceleração e taxa de 0.005 SOL"><figcaption><p>Escolha a faixa de gorjeta; a taxa aparece como 0.005 SOL</p></figcaption></figure>

## Resultado e cuidados

* Todas as ordens vão juntas em um único Jito Bundle: tudo ou nada.
* A primeira carteira importada precisa cobrir a taxa de serviço × número de carteiras, a gorjeta do Jito e, se você informar um endereço de recebimento, o aluguel da conta de token que pode ser criada.
* Os valores de compra podem variar entre as carteiras; geralmente não dá para enviar com linha em branco.
* A página detecta sozinha se o token ainda está na curva de bonding ou já está no PumpSwap; tokens em processo de migração podem não aceitar compra.

## Perguntas frequentes

### Q: Quanto SOL cada carteira precisa ter?

**A:** O guia da página diz: pelo menos o valor da linha × 1.01, mais 0.007 SOL de Gas. A primeira carteira importada ainda paga a taxa de serviço e a gorjeta do Jito.

### Q: Todas as carteiras precisam comprar o mesmo valor?

**A:** Não. Cada endereço importado tem o próprio campo de quantidade.

### Q: Quantas carteiras cabem?

**A:** A apresentação e o guia dizem: 10 na curva interna da Pump e no PumpSwap; 15 na Raydium. Vale o que a página informar no momento.

### Q: Se o bundle falhar, ainda cobra taxa e gorjeta?

**A:** Segundo a página, a taxa de serviço e a gorjeta fazem parte das transações empacotadas; se o bundle não for on-chain, não há cobrança. Só as transações que realmente entram on-chain pagam a própria taxa de rede.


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
