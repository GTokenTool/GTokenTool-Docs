---
description: Mande para um grupo do Telegram o resultado das execuções do bot de venda follow-up.
---

# Configurar alertas de venda follow-up

O bot de venda follow-up consegue enviar ao grupo do Telegram que você escolher as ordens de compra detectadas e o resultado das vendas. Para usar o recurso, pegue o ID do grupo, adicione o bot de alertas ao grupo e volte à página de follow-up para preencher o ID.

## Antes de começar

1. Uma conta de Telegram e um grupo para receber os alertas (de preferência, comece com um grupo de teste).
2. O ID do grupo. Dá para obter com um bot, como nos passos abaixo. Em supergrupos, o ID costuma começar com `-100`.
3. A página do bot de venda follow-up já aberta, para preencher o “ID do grupo”. O passo a passo está em [Bot de venda follow-up Solana](solana-follow-up-robot-tutorial.md).

## Passo a passo

### 1. Descubra o ID do grupo do Telegram

Convide <mark style="color:purple;">@raw\_data\_bot</mark> para o grupo e envie `/start`. Ele responde com as informações completas do grupo, incluindo o ID. Anote o ID, porque ele vai ser usado na página de follow-up.

Exemplo (os números são só ilustrativos; use o ID do seu grupo):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

O `This group ID` é o valor a preencher. Em supergrupos, ele normalmente começa com `-100`.

### 2. Convide o bot de alertas de follow-up

No mesmo grupo, convide <mark style="color:purple;">@hdjfnmdbot</mark>. Só convidar não basta: é preciso ativar as notificações na página de follow-up e informar o ID do grupo para os alertas começarem a chegar.

### 3. Preencha o ID do grupo na página de follow-up

Abra a página do bot: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Logo abaixo de “Regras de venda” fica “Notificações e infraestrutura”. É opcional: sem preencher, o monitoramento continua funcionando. A página já vem com “Notificação do Telegram” ativada. Cole em “ID do grupo” o valor copiado no passo anterior; o campo mostra a dica “informe o ID do seu grupo do Telegram”.

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Notificação do Telegram e ID do grupo em Notificações e infraestrutura"><figcaption><p>Preencha o ID do seu grupo do Telegram em “ID do grupo”</p></figcaption></figure>

Depois de preencher, inicie o monitoramento e mantenha a página aberta. Se a configuração estiver certa, as mensagens de venda chegam no grupo. A imagem abaixo é um exemplo do formato antigo de alerta, só para você comparar a estrutura da mensagem — não é o resultado desta operação.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Exemplo de mensagem de venda no Telegram"><figcaption><p>Exemplo do formato de alerta no Telegram (não é o resultado desta operação)</p></figcaption></figure>

## Resultado e cuidados

* ID do grupo errado, <mark style="color:purple;">@hdjfnmdbot</mark> não convidado ou “Notificação do Telegram” desligada: a mensagem não chega.
* “Notificações e infraestrutura” é opcional: sem o ID do grupo, o monitoramento funciona, só não envia nada ao Telegram.
* Com o follow-up rodando, mantenha a página aberta; fechada, o monitoramento e os alertas podem parar.
* Não publique o seu ID pessoal nem o ID do grupo.

## Perguntas frequentes

### Q: Preenchi tudo e ainda não recebo alerta. Por quê?

**A:** Confira nesta ordem: <mark style="color:purple;">@hdjfnmdbot</mark> está no grupo; “Notificação do Telegram” está ativada com o ID do grupo correto; o monitoramento de follow-up foi iniciado e a página continua aberta.

### Q: Dá para fazer follow-up sem informar o ID do grupo?

**A:** Dá. A própria página diz que é um ajuste opcional e que o monitoramento funciona sem ele. O ID só decide se os alertas vão para o Telegram.

### Q: Onde fica o campo do ID do grupo?

**A:** Na página descrita em [Bot de venda follow-up Solana](solana-follow-up-robot-tutorial.md), em “Notificações e infraestrutura”, nos campos “Notificação do Telegram” e “ID do grupo”.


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
