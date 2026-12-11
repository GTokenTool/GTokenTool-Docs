---
description: "Endereços Solana quase não têm checksum: confira o endereço inteiro antes de transferir para não cair em um “buraco negro”."
---

# Cuidados com endereços Solana

Endereços de carteira Solana são codificados em Base58 e costumam ter 43 ou 44 caracteres — as duas formas podem ser válidas.

Diferente de redes com checksum forte, na Solana **é muito difícil perceber pelo formato que “faltou copiar um caractere”**: a string alterada muitas vezes continua com “cara de válida”, mas não tem relação com a sua chave privada, e o ativo enviado para lá normalmente **não pode ser recuperado** (é um buraco negro).

## Recomendações práticas

1. Antes de transferir, compare os 4 a 6 primeiros e os 4 a 6 últimos caracteres, ou use o catálogo de endereços da carteira.
2. Faça primeiro um teste com valor pequeno, depois o valor alto.
3. Ao sacar de uma exchange, escolha com atenção a rede **Solana** e o endereço.
4. Não acrescente nem apague caracteres “na mão” para corrigir o tamanho.

## Perguntas frequentes

### Q: 43 ou 44 caracteres, qual está certo?

**A:** Os dois podem estar certos, depende do resultado da codificação daquele endereço; vale o endereço completo que a carteira mostra, sem completar nem remover dígitos por conta própria.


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
