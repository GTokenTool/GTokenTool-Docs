---
description: O que é o aluguel de conta na Solana, por que ele volta e como se relaciona com a ATA e a taxa de serviço das ferramentas.
---

# Aluguel (rent) na Solana

A Solana guarda dados em contas. Ocupar armazenamento exige depositar um **aluguel (rent)**, cotado em SOL; o valor depende do tamanho dos dados da conta.

## Pontos principais

* Na primeira vez que você recebe um mint novo, em geral é criada automaticamente uma **ATA (conta de token associada)**, que trava algo como **0.00204 SOL** de aluguel (depende da rede e do tipo de conta).
* Na maioria dos casos, **ao fechar a conta o aluguel volta** para o dono.
* Ferramentas como a [recuperação de aluguel](../wallet-management/rent-withdrawal.md) do GTokenTool varrem e fecham contas de token que você não usa mais para devolver o aluguel (com taxa de serviço da plataforma à parte).

## Diferença para a taxa de serviço da plataforma

* **Aluguel**: depósito de armazenamento on-chain, devolvido ao fechar a conta.
* **Taxa de serviço da plataforma**: preço do serviço da ferramenta, cobrado conforme a página.
* **Tarifa de rede**: o custo de cada transação para a rede.

## Perguntas frequentes

### Q: Por que criar pool ou mercado pede tanto SOL de uma vez?

**A:** Além da taxa da plataforma, é preciso criar várias contas de programa e pagar o aluguel delas (fila da OpenBook, conta do pool etc.). Não é “o minerador cobrando mais”: é custo de criação de conta.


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
