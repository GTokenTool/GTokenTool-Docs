---
description: Erros de programa mais comuns ao usar Solana / GTokenTool e como tratar cada um.
---

# Erros comuns on-chain na Solana

Um erro on-chain costuma vir de uma instrução que falhou. O `Instruction #N Failed` na carteira ou na página indica que a instrução de número N deu erro; abaixo estão os significados mais frequentes.

## Antes de começar

1. Copie o texto completo do erro (com o número da instrução).
2. Abra a assinatura da transação no [Solscan](https://solscan.io) para ver o log.
3. Confirme que a rede é a Mainnet e que a carteira tem saldo.

## Erros comuns

### Account is frozen

**O que significa:** a conta de token está congelada. Enquanto a autoridade de congelamento não for renunciada, quem a detém pode congelar a ATA, o que impede transferências e negociações.

**Como tratar:** se você é o emissor, veja se congelou por engano; se a conta da contraparte estiver congelada, a negociação não fecha. Depois de emitir, se for entrar em DEX, normalmente é preciso renunciar ao congelamento.

### Instruction #N Failed - InvalidInput / null

**O que significa:** o parâmetro da instrução N é inválido ou o campo veio vazio.

**Como tratar:** confira endereço do token, quantidade, tipo de pool, slippage e horário de abertura; atualize a página e tente de novo; não envie na mainnet endereços da testnet.

### insufficient funds

**O que significa:** saldo insuficiente (SOL ou algum SPL).

**Como tratar:** complete o SOL (taxa de serviço + aluguel + taxa de prioridade) ou a quantidade do token e envie outra vez.

### Outra ordem de investigação

1. Troque para um RPC oficial ou tente mais tarde (em congestionamento, o timeout é comum).
2. Limpe o cache do site (veja [Limpar cache do Chrome](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)).
3. Confirme o tipo de pool certo (remover na DEX errada mostra “sem posição”).
4. Ao perguntar no grupo do Telegram, anexe a **assinatura da transação** e a captura de tela.

## Perguntas frequentes

### Q: Os números #3, #5 no erro têm significado fixo?

**A:** O número indica apenas a ordem da instrução; a causa concreta está no log do programa daquela instrução, não dá para deduzir pelo número.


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
