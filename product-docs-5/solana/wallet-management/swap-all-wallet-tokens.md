---
description: Venda em um clique os tokens selecionados da carteira e receba em SOL; a taxa é de 1% sobre o SOL recebido na operação.
---

# Vender todos os tokens com um clique

A ferramenta de **venda total com um clique** do GTokenTool varre a carteira, você marca o que quer e os tokens são vendidos por SOL. Funciona com **carteira conectada** e com **chave privada**, e o campo “selecionar automaticamente ≥ $” marca em lote pelos valores em dólar.

Taxa da plataforma: **1% do SOL recebido** em cada operação, descontado na própria transação; **troca que falha não é cobrada**. O SOL nativo permanece na carteira; SPL e Token-2022 são aceitos. A venda **não** fecha automaticamente contas de token vazias (cerca de 0.00204 SOL de aluguel cada). Para isso, use a [recuperação de aluguel](rent-withdrawal.md).

## Antes de começar

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) ou a chave privada da carteira a esvaziar.
2. SOL suficiente na carteira para a tarifa de rede e a taxa de serviço.
3. Confirme que os tokens a vender têm liquidez; sem liquidez, a troca pode falhar.
4. Rede **Solana Mainnet**. As capturas podem mostrar “Connect” sem conexão real; conecte e escolha a mainnet.

## Passo a passo

### 1. Abra a página e escolha a origem

Abra a página: [https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)

O modo padrão é “carteira”: conecte a carteira e clique em “Atualizar lista”.

<figure><img src="../../.gitbook/assets/en-solwal-swap-source.png" alt="Venda total no modo carteira"><figcaption><p>Origem: modo carteira / modo chave privada</p></figcaption></figure>

Se for usar o modo “chave privada”, importe a chave conforme a orientação da página (nunca em ambiente que você não confia).

<figure><img src="../../.gitbook/assets/en-solwal-swap-private-key.png" alt="Venda total no modo chave privada"><figcaption><p>Modo chave privada: importe a chave e atualize a lista</p></figcaption></figure>

### 2. Marque os tokens a vender

A lista mostra o símbolo do token, o endereço, o valor e o saldo. Marque manualmente ou defina “selecionar automaticamente ≥ $” e clique em “Selecionar” (o valor de exemplo costuma ser 1; ajuste como quiser). A página resume quantos tokens foram marcados, o valor marcado e o valor total da carteira.

<figure><img src="../../.gitbook/assets/en-solwal-swap-list.png" alt="Lista de tokens e seleção automática"><figcaption><p>Lista de tokens, limite de seleção automática e resumo</p></figcaption></figure>

{% hint style="warning" %}
Vender é executar a venda: existe slippage e existe chance de a operação não ser preenchida. Confira a lista antes de enviar; para valores altos, teste primeiro com uma quantia pequena.
{% endhint %}

### 3. Confirme e assine

Confira a linha de taxa (**taxa: 1%**) e dispare a transação, confirmando na carteira. Trocas que falham não pagam taxa de plataforma, mas a tarifa de rede pode ter sido cobrada.

<figure><img src="../../.gitbook/assets/en-solwal-swap-submit.png" alt="Confirmação e linha de taxa"><figcaption><p>Resumo e linha de taxa: assine e envie depois de conectar</p></figcaption></figure>

## Resultado e cuidados

* A página indica sucesso e o saldo em SOL aumenta; confira no [Solscan](https://solscan.io).
* A taxa de serviço é de 1% do SOL recebido.
* Contas vazias não são fechadas automaticamente; quando precisar, use a recuperação de aluguel.

## Perguntas frequentes

### Q: A ferramenta vende todos os tokens de qualquer jeito?

**A:** Não. Só vende o que estiver marcado; dá para marcar em lote pelo valor mínimo.

### Q: Por que deixar um pouco de SOL na carteira?

**A:** Para pagar a tarifa de rede e a taxa de serviço de 1%. Saldo muito baixo pode impedir o envio.

### Q: A lista está vazia. O que faço?

**A:** Clique em “Atualizar lista”. Se continuar vazia, pode ser que não haja posição, atraso do nó ou token temporariamente sem negociação.

### Q: Operação que falha cobra taxa?

**A:** Troca que falha não cobra taxa de plataforma; o Gas on-chain ainda pode ser cobrado.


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
