---
description: >-
  Integre a API Bundle Binance/BSC da GTokenTool—semelhante ao Jito na Solana,
  anti-MEV com tip, 0.001 BNB por hash.
icon: book
---

# Tutorial de integração Bundle Binance

A GTokenTool oferece um serviço semelhante ao Jito da Solana. Basta adicionar um tip para agrupar transações e ajudar a evitar bots de sandwich. Cada hash custa apenas 0.001 BNB. Veja o tutorial abaixo.

## Parâmetros da solicitação

Simplificamos o payload. Enviar uma transação bundle exige apenas dois parâmetros—simples e rápido.

`txs` pode conter até 50 metadados de transação.

`maxBlockNumber` pode ser no máximo 100 blocos após o bloco atual e não pode ser menor que o bloco atual.

URL da solicitação: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parâmetro      | Obrigatório | Formato   | Exemplo                   | Observações                                                                                                                                                                                   |
| -------------- | ----------- | --------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| txs            | Sim         | string\[] | \["SIGNED\_RAW\_TX\_HEX"] | Metadados de raw tx assinadas Nota: a primeira raw tx deve transferir para o nosso endereço. Preço: 0.001 BNB por transação. Endereço de cobrança: 0x3Dc20503e9E423201685AeE8687c94b6C4f8D846 |
| maxBlockNumber | Sim         | uint64    | 39177941                  | Número máximo de bloco em que este bundle permanece válido                                                                                                                                    |

### Exemplo de solicitação <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
{
  "txs": ["SIGNED_RAW_TX_HEX"],
  "maxBlockNumber": 39177941
}
```

Envie este JSON para o endpoint acima com `Content-Type: application/json`.

### Exemplo de resposta <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**Sucesso**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**Erro**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low"}}
```

1.Perguntas frequentes: mensagem `nonce too low`

Causa: quando um mesmo endereço usa vários serviços de binding juntos (ex.: approve + compra), cada transação precisa de um nonce diferente.

### 🤝 Conectar-se à GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Comunidade no Telegram**: [Entrar no grupo oficial](https://t.me/gtokentool)
* **🐦 Twitter (X)**: [Siga para novidades](https://x.com/gtokentool)
* **📚 Documentação oficial**: [Ver docs no GitBook](https://docs.gtokentool.com/pt)
* **💻 Código aberto**: [Repositório no GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Tutoriais em vídeo**: [Inscreva-se no YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Aviso de risco e isenção de responsabilidade
>
> A GTokenTool reserva-se o direito de modificar, alterar ou cancelar este aviso a qualquer momento, a seu exclusivo critério e por qualquer motivo, sem aviso prévio.
>
> As informações acima são apenas para referência. A GTokenTool não recomenda nem garante quaisquer ativos virtuais, produtos ou promoções nesta plataforma. O preço dos ativos virtuais é muito volátil e negociá-los envolve risco elevado. **Invista com cuidado.**
