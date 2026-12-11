---
description: "Bloquear liquidez na Sui: enviar os tokens de LP para o endereço buraco negro e travar tudo para sempre."
---

# Como bloquear liquidez na Sui

Bloquear liquidez significa enviar os tokens de LP da pool para o endereço buraco negro, de onde ninguém consegue recuperá-los depois — é assim que você prova à comunidade que a liquidez não vai ser retirada. Este tutorial usa o envio direto pela carteira; antes de começar, confirme que a rede está correta e que há saldo para o Gas.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale e faça o backup da carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Tenha na carteira os tokens de LP a bloquear (os que você recebeu ao adicionar liquidez).
3. Deixe SUI suficiente na carteira para o Gas.
4. Confirme o endereço buraco negro: `0x0000000000000000000000000000000000000000000000000000000000000000`

## Passo a passo

### 1. Abra a carteira e escolha enviar

Abra a carteira, clique em `send` e localize o token de LP que você recebeu ao adicionar liquidez.

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. Escolha o token de LP a enviar

Selecione o token de LP que vai ser bloqueado e clique em `Next Step`.

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. Preencha o endereço buraco negro

No campo de endereço de destino, cole o endereço buraco negro (está na lista de preparação) e clique em `Next Step`.

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. Escolha a quantidade e confirme

Escolha quanto vai enviar (ou seja, a proporção da liquidez a bloquear), clique em `confirm` e confirme a transação na carteira.

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Atenção: esta operação não pode ser desfeita.** Tokens de LP enviados ao endereço buraco negro nunca mais voltam.
{% endhint %}

## Resultado e cuidados

* Confirmada a transação, os tokens de LP vão para o endereço buraco negro e a liquidez fica bloqueada para sempre.
* O bloqueio **não tem volta**; confirme token e quantidade antes de assinar.
* O endereço buraco negro é o endereço todo em zeros, sem nenhuma chave privada que o controle — verifique se está correto.
* O bloqueio mexe apenas na titularidade dos tokens de LP e não afeta as negociações da pool.

## Dúvidas frequentes

### P: Dá para desbloquear depois?

**R:** Não. O endereço buraco negro não tem chave privada correspondente; o que foi enviado não volta nunca.

### P: Como controlar a proporção bloqueada?

**R:** Pela quantidade enviada: mandar todos os tokens de LP equivale a 100% de bloqueio; mandar parte bloqueia a proporção correspondente.

### P: A pool continua negociando depois do bloqueio?

**R:** Continua. O bloqueio impede apenas o resgate dos tokens de LP e não interfere nas trocas normais da pool.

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
