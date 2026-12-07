---
description: Chame o endpoint de bundle da Binance do GTokenTool com txs e maxBlockNumber.
icon: book
---

# Guia de integração do Bundle Binance

O GTokenTool oferece um serviço de bundle semelhante ao Jito na Solana. Inclua uma tip, envie várias transações no mesmo bundle e reduza o risco de sandwich bots. Cada hash custa 0.001 BNB.

## Antes de começar

1. Carteira capaz de assinar raw transactions na BNB Chain.
2. BNB suficiente para a tip (0.001 BNB por transação no bundle) mais gas.
3. Endereço de taxa: `0x3Dc20503e9E423201685AeE8687c94b6C4f8D846`.

## Parâmetros

Endpoint: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parâmetro      | Obrigatório | Tipo      | Notas                                                       |
| -------------- | ----------- | --------- | ----------------------------------------------------------- |
| txs            | Sim         | \[]string | Raw tx assinadas; a primeira paga a taxa (0.001 BNB por tx) |
| maxBlockNumber | Sim         | uint64    | No máximo 100 blocos à frente                               |

## Passos

1. Assine a tip primeiro.
2. Acrescente as demais raw transactions (máx. 50).
3. Defina maxBlockNumber.
4. POST no endpoint.

Página de API; sem screenshots de UI do produto.

## Conectar com o GTokenTool

* **Comunidade no Telegram**: [Entrar no grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [Siga as novidades](https://x.com/gtokentool)
* **Documentação**: [Ler no GitBook](https://docs.gtokentool.com/pt)
* **Open source**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriais em vídeo**: [Canal no YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de risco e isenção de responsabilidade**
>
> O GTokenTool pode modificar, alterar ou retirar este aviso a qualquer momento, a seu exclusivo critério e por qualquer motivo, sem aviso prévio.
>
> As informações acima são apenas de referência. O GTokenTool não recomenda nem garante nenhum ativo virtual, produto ou promoção nesta plataforma. Os preços de ativos virtuais são altamente voláteis e negociá-los envolve risco significativo. **Invista com cuidado.**
