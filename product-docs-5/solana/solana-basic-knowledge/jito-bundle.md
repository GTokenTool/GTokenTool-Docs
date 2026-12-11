---
description: Como o Jito Bundle faz várias transações executarem de forma atômica e para que ele serve no GTokenTool.
---

# Jito bundle

## O que é um Jito Bundle?

O Jito Bundle empacota várias transações e tenta executá-las em ordem, de forma **atômica**: ou as transações do pacote sobem juntas como planejado, ou, no cenário de falha, evita-se a exposição de “só metade deu certo” (o resultado final depende do validador/da construção do bloco).

Um exemplo simples: se “criar liquidez + comprar” vira um único bundle, cai o risco de sanduíche ou de alguém furar a fila entre as duas transações enviadas separadamente.

## Relação com o GTokenTool

1. **Gorjeta para validador/construtor**: aumenta a prioridade de empacotamento.
2. **Estratégias de várias etapas**: nas ferramentas de criação de pool, compra e transferência intermediária depois da emissão, se a página oferecer a opção Jito, ative conforme a orientação.
3. **Não faz milagre**: com parâmetro errado, saldo insuficiente ou autoridade de conta incorreta, o bundle também falha; em falha normalmente não se cobra a taxa de serviço de sucesso, mas pode haver custo de rede.

## Perguntas frequentes

### Q: Todas as operações do GTokenTool passam pelo Jito?

**A:** Não. Só algumas ferramentas/modos oferecem; veja se a página mostra gorjeta de bundle ou algum interruptor relacionado a Jito.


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
