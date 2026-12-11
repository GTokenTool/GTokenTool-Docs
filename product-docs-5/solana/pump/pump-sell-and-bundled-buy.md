---
description: Uma carteira vende e várias outras compram dentro do mesmo Jito Bundle.
---

# Vender e comprar em bundle Pump

«Vender e comprar de novo» usa uma carteira para vender o token e várias outras para comprar no mesmo Jito Bundle; a venda e as compras são concluídas no mesmo bloco. Cada carteira de compra usa o próprio saldo e a própria quantidade. A taxa na página aparece como **0.005 SOL**, e o texto de custos do formulário diz: a taxa de serviço é de **0.005 SOL por carteira de compra marcada** (0.001 SOL para membros), paga de uma vez pela **carteira de venda**; a gorjeta é cobrada uma vez por rodada, também paga pela carteira de venda. O formulário vazio não tem seletor de DEX.

## Preparação

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. O contrato do token; uma carteira de venda que detenha o token; uma ou mais carteiras de compra com SOL.
3. A carteira de venda precisa cobrir o total da taxa de serviço, a gorjeta da rodada e a taxa de rede.
4. **Custos**: «taxa 0.005 SOL» no rodapé. Texto do formulário: a taxa de serviço é cobrada por carteira de compra marcada, 0.005 SOL cada (0.001 SOL para membros), e o total sai de uma vez da carteira de venda; a gorjeta é cobrada uma vez por rodada, paga pela carteira de venda, independente de quantas carteiras de compra foram marcadas; a taxa de rede é cobrada por transação. O guia ainda diz: taxa de serviço de 0.005 SOL × número de endereços de compra (VIP 0.001), paga de uma vez pela carteira de venda. Faixas de gorjeta de **0.0001 / 0.0003 / 0.0008** SOL.

## Passo a passo

### 1. Abra a página de venda e recompra

Acesse: [https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)

O título da página é «Vender e comprar de novo». Sem conexão, a ação principal é **Connect**. O formulário vazio não tem seletor de DEX.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="Página inteira de vender e comprar de novo, sem carteira conectada"><figcaption><p>Tela completa sem conexão: endereço do token, carteira de venda, carteiras de compra e gorjeta de aceleração; a ação principal é Connect</p></figcaption></figure>

### 2. Informe o endereço do token

Em «01 Endereço do token», preencha conforme «selecione ou informe o endereço do token».

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="Campo de endereço do token vazio"><figcaption><p>Preencha o endereço do token que será vendido e recomprado</p></figcaption></figure>

### 3. Opcional: comprar para um endereço específico

Se precisar, abra e preencha «Comprar os tokens para um endereço específico (opcional)». Em branco, a lógica padrão da página compra para cada carteira de compra.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="Campo opcional de endereço de recebimento"><figcaption><p>O opcional «Comprar os tokens para um endereço específico (opcional)»</p></figcaption></figure>

### 4. Configure a carteira de venda

Em «Configuração da carteira de venda», preencha a «Chave privada» da carteira de venda e a «Quantidade a vender / TOKEN» (há o botão MAX). Com os campos vazios, endereço e saldo aparecem em branco.

{% hint style="warning" %}
Preencha a chave privada apenas na página oficial. A carteira de venda ainda paga a taxa de serviço e a gorjeta desta rodada, então deixe SOL suficiente.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="Formulário da carteira de venda vazio"><figcaption><p>Chave privada e quantidade a vender; sem preencher, o saldo fica em branco</p></figcaption></figure>

### 5. Importe as carteiras de compra

Em «02 Configuração das carteiras de compra», clique em «Importar carteiras». Também há «Atualizar carteiras», «Excluir todas», «Transferir» e «Consolidar». O estado vazio avisa: nenhuma carteira importada; clique em «Importar carteiras» para adicionar. A tabela tem colunas de seleção, endereço, saldo de SOL, quantidade da compra e outras.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="Lista de carteiras de compra vazia"><figcaption><p>Com a lista vazia, clique em «Importar carteiras», adicione e preencha as quantidades</p></figcaption></figure>

### 6. Confira custos e gorjeta

Texto de custos do formulário:

* Taxa de serviço: cobrada por carteira de compra marcada, 0.005 SOL cada (0.001 SOL para membros), com o total pago de uma vez pela carteira de venda.
* Gorjeta: cobrada uma vez por rodada, paga pela carteira de venda, independente de quantas carteiras de compra foram marcadas.
* Taxa de rede: cobrada por transação, de quem envia aquela transação.

Em «03 Gorjeta de aceleração», escolha a faixa ou um valor personalizado. Sem conexão, a ação principal é **Connect**; a taxa no rodapé é **0.005 SOL**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="Explicação de custos e gorjeta de aceleração"><figcaption><p>Confira a taxa de serviço e a gorjeta e escolha a aceleração; sem conexão, o botão é Connect e a taxa é 0.005 SOL</p></figcaption></figure>

## Resultado e cuidados

* A venda e as compras são enviadas no mesmo Jito Bundle: o pacote inteiro passa ou falha junto.
* A taxa de serviço é cobrada por **carteira de compra marcada** e paga pela carteira de venda; garanta SOL suficiente nela.
* O formulário vazio não tem seletor de DEX.
* Este tutorial não exibe resultados assinados nem enviados.

## Perguntas frequentes

### Q: Como a taxa de serviço é contada e quem paga?

**A:** 0.005 SOL por carteira de compra marcada (0.001 para membros), paga de uma vez pela carteira de venda; a gorjeta é cobrada uma vez por rodada, também pela carteira de venda. O guia diz «0.005 SOL × número de endereços de compra (VIP 0.001), quitado de uma vez pela carteira de venda».

### Q: O formulário vazio tem seletor de DEX?

**A:** Não.

### Q: «Comprar os tokens para um endereço específico» é obrigatório?

**A:** Não, o campo é marcado como opcional.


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
