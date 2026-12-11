---
description: Mande os avisos do congelamento automático para um grupo do Telegram.
---

# Configurar alertas de congelamento automático

O congelamento automático consegue enviar ao grupo do Telegram que você escolher as situações que detectou, para você conferir antes de agir — e pode até rodar sozinho, sem aviso. Para usar o recurso, pegue o ID do grupo, adicione o bot de alertas ao grupo e volte à página de congelamento automático para ativar a notificação e preencher o ID.

## Antes de começar

1. Uma conta de Telegram e um grupo para receber os avisos (de preferência, comece com um grupo de teste).
2. O ID do grupo. Dá para obter com um bot, como nos passos abaixo. Em supergrupos, o ID costuma começar com `-100`.
3. A página de congelamento automático já aberta, para preencher o “ID do grupo”. O passo a passo está em [Congelamento automático Solana](solana-auto-freeze-tutorial.md).

## Passo a passo

### 1. Descubra o ID do grupo do Telegram

Convide <mark style="color:purple;">@raw\_data\_bot</mark> para o grupo e envie `/start`. Ele responde com as informações completas do grupo, incluindo o ID. Anote o ID, porque ele vai ser usado na página de congelamento automático.

Exemplo (os números são só ilustrativos; use o ID do seu grupo):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

O `This group ID` é o valor a preencher. Em supergrupos, ele normalmente começa com `-100`.

### 2. Convide o bot de alertas do congelamento automático

No mesmo grupo, convide <mark style="color:purple;">@OfflineTxBot</mark>. Só convidar não basta: é preciso ativar a “Notificação do Telegram” na página de congelamento automático e informar o ID do grupo para os avisos começarem a chegar.

### 3. Ative a notificação e preencha o ID do grupo

Abra a página de congelamento automático: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Em “Configurações de monitoramento”, abra “Configurações avançadas” (opcional, vem recolhido). Nesta página, “Notificação do Telegram” vem **desligada**: é preciso ativar manualmente e depois colar em “ID do grupo” o valor copiado no passo anterior; o campo mostra a dica “informe o ID do seu grupo do Telegram”.

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Ativar a notificação do Telegram e preencher o ID do grupo"><figcaption><p>A página de congelamento vem com a notificação do Telegram desligada; ative e preencha o “ID do grupo”</p></figcaption></figure>

Congelamento automático e aviso no Telegram são dois interruptores independentes: dá para só avisar, só congelar ou usar os dois juntos. Depois de preencher, mantenha a página aberta. A imagem abaixo é um exemplo do formato antigo de alerta, só para comparar a estrutura da mensagem — não é o resultado desta operação.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Exemplo de aviso de congelamento automático no Telegram"><figcaption><p>Exemplo do formato de aviso no Telegram (não é o resultado desta operação)</p></figcaption></figure>

## Resultado e cuidados

* ID do grupo errado, <mark style="color:purple;">@OfflineTxBot</mark> não convidado ou “Notificação do Telegram” desligada: a mensagem não chega.
* Na página de congelamento automático a notificação do Telegram vem desligada, ao contrário da página de follow-up (que vem ligada): ative o interruptor antes de preencher o ID.
* Com o congelamento automático rodando, mantenha a página aberta; fechada, o monitoramento e os avisos podem parar.
* Não publique o seu ID pessoal nem o ID do grupo.

## Perguntas frequentes

### Q: Preenchi tudo e ainda não recebo aviso. Por quê?

**A:** Confira nesta ordem: <mark style="color:purple;">@OfflineTxBot</mark> está no grupo; a página de congelamento está com “Configurações avançadas” aberta, “Notificação do Telegram” ativada e o ID do grupo correto; o monitoramento foi iniciado e a página continua aberta.

### Q: Dá para usar só a notificação do Telegram, sem o congelamento automático?

**A:** Dá. A página explica que são dois interruptores independentes: você pode só avisar ou ativar os dois.

### Q: Onde fica o campo do ID do grupo?

**A:** Na página descrita em [Congelamento automático Solana](solana-auto-freeze-tutorial.md), em “Configurações avançadas”, nos campos “Notificação do Telegram” e “ID do grupo”.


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
