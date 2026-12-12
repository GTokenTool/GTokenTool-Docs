---
description: Envie tokens de um endereço para vários destinatários ao mesmo tempo. Importa arquivo CSV e permite valores iguais ou diferentes. Várias transferências numa única transação, com até 90% de economia de Gas.
---

# Envio em lote / airdrop

A ferramenta de envio em lote foi feita para quem precisa distribuir tokens em alto volume e com frequência: desenvolvedores e projetos. A interface é direta e dá para ir da importação da lista até a confirmação do envio em menos de um minuto.

## Tutorial em vídeo

{% embed url="https://youtu.be/_h8hc6uVms8" %}

## Antes de começar

* Conecte a carteira e confirme a rede, com a moeda nativa na carteira para o Gas e a taxa de serviço.
* Defina o ativo: deixe o endereço do token em branco para enviar a moeda nativa, ou informe o endereço do token ERC-20 / BEP-20.
* Organize endereços e valores: arquivo CSV / TXT ou “endereço,valor” colado, uma linha por item.
* Taxa de serviço: 0,01 da moeda nativa por lote de 200 endereços, cobrada por lote.

## Passo a passo

### 1. Conecte a carteira

Abra o [envio em lote](https://gtokentool.com/sendertoken?chainId=56), conecte a carteira e confirme a rede.

<figure><img src="../.gitbook/assets/en-batch2-send-connect.png" alt=""><figcaption><p>Conecte a carteira e confirme a rede</p></figcaption></figure>

### 2. Informe os destinatários e a lista

Com o endereço do token em branco, o envio é da moeda nativa; com um endereço ERC-20, a página aprova o valor total uma vez antes. Endereços e valores podem vir de um arquivo CSV/TXT ou ser colados direto, uma linha por item.

<figure><img src="../.gitbook/assets/en-batch2-send-list.png" alt=""><figcaption><p>Com endereços e valores preenchidos, a página mostra à direita quantas linhas são válidas</p></figcaption></figure>

### 3. Confira a taxa de serviço e envie

Acima de 200 endereços o envio é dividido em lotes automaticamente, e a taxa é cobrada por lote. Confira o valor, clique em enviar e confirme na carteira, lote por lote.

<figure><img src="../.gitbook/assets/en-batch2-send-submit.png" alt=""><figcaption><p>Confira a taxa de serviço e envie</p></figcaption></figure>

## Resultado e cuidados

* Cada lote aceita até 200 endereços; acima disso o envio é dividido, e cada lote pede uma confirmação.
* O ERC-20 é aprovado uma única vez, no primeiro lote, e os seguintes reaproveitam a aprovação; a moeda nativa não precisa de aprovação.
* A taxa é cobrada por lote, independentemente do número de endereços; o Gas é à parte.
* Antes de enviar, endereços e valores são validados, e formato errado é apontado antes do pagamento.

## Perguntas frequentes

### P: O que é envio em lote?

**R:** Enviar tokens para vários endereços de uma vez, com eficiência e economia de Gas.

### P: Como a taxa é calculada?

**R:** 0,01 BNB a cada 200 endereços, mais barato que transferir uma por uma.

### P: Dá para enviar BNB?

**R:** Sim, o envio em lote funciona com tokens e com BNB.

### P: Se o envio falhar, o valor volta?

**R:** A parte que falhou volta automaticamente; a parte que já foi enviada não é revertida.

O GTokenTool é uma ferramenta de automação on-chain eficiente e segura para a Solana, feita para quem quer fazer airdrops e distribuições em massa de SOL e tokens SPL em vários endereços, sem escrever código.

### Conecte-se ao GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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

