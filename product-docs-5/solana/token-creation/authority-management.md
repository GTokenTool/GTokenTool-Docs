---
description: Renuncie às autoridades de mintagem, congelamento e atualização de metadados do token Solana. Não tem volta.
---

# Gerenciar autoridades Solana (mint, congelar, renunciar)

Esta página mostra como renunciar, pelo GTokenTool, às três autoridades de um token Solana: mintagem, congelamento e atualização de metadados. Depois da renúncia, essas configurações ficam travadas e nem o próprio projeto consegue mexer nelas — é o passo que muitos projetos dão antes de abrir a negociação ou de construir confiança na comunidade.

* **Renunciar à autoridade de mintagem**: trava a oferta total; não há mais emissão de tokens novos.
* **Renunciar à autoridade de congelamento**: não dá mais para congelar o token de nenhum holder.
* **Renunciar à autoridade de atualização**: trava as informações do token (nome, ícone etc.); não dá mais para alterar.

{% hint style="success" %}
Tokens emitidos pelo GTokenTool com logo enviado vêm com essas três autoridades; tokens emitidos em outras plataformas podem ter só duas ou uma. Não importa onde o token foi criado: dá para renunciar às autoridades pelo GTokenTool.
{% endhint %}

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## Preparação

1. Uma carteira Solana que detenha a autoridade correspondente do token. Só a carteira que hoje tem a autoridade consegue assinar a renúncia.
2. SOL suficiente na carteira para a taxa (a página mostra 0.05 SOL de serviço).
3. O endereço do token em questão.

## Passo a passo

### 1. Abra a página de renúncia e conecte a carteira

Abra a página de gestão de autoridades: [https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)

Conecte a carteira e escolha **Main** (mainnet) no seletor de rede.

<figure><img src="../../.gitbook/assets/en-soltok-auth-connect-modal.png" alt=""><figcaption><p>Conectar a carteira e escolher a mainnet</p></figcaption></figure>

### 2. Informe e carregue o endereço do token

Preencha o endereço em “Endereço do token” e carregue. A página mostra as informações do token (nome, padrão, oferta total) e, logo abaixo, a área “Controle de autoridades” lista as três opções: renunciar ao congelamento, à mintagem e à atualização.

<figure><img src="../../.gitbook/assets/en-soltok-auth-loaded.png" alt=""><figcaption><p>Informar o endereço e carregar o token</p></figcaption></figure>

### 3. Veja quais autoridades você tem

Se a autoridade aparece como uma chave que pode ser acionada, a carteira conectada detém essa autoridade e pode renunciar a ela.

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>Como fica com a autoridade ainda ativa</p></figcaption></figure>

Se a autoridade aparece como “já renunciada”, a carteira conectada não a detém e não é possível operar. Você só consegue mexer nas autoridades que possui.

<figure><img src="../../.gitbook/assets/en-soltok-auth-revoked.png" alt=""><figcaption><p>Como fica depois da renúncia</p></figcaption></figure>

### 4. Escolha a autoridade e confirme

Ligue a chave da autoridade a que quer renunciar e clique no botão de confirmação (na interface atual, “Confirmar e assinar”). A carteira pede a confirmação da transação; confirme nela e a página avisa que a operação deu certo.

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>Confirmação na carteira</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>Aviso de sucesso</p></figcaption></figure>

{% hint style="warning" %}
É preciso ligar pelo menos uma chave de autoridade para o botão de confirmação ficar clicável.
{% endhint %}

## Resultado e cuidados

* Depois do aviso de sucesso, carregue o token de novo: a autoridade em questão aparece como “já renunciada”.
* A renúncia é definitiva e não pode ser desfeita. Confira bem antes de operar.
* A renúncia não afeta a negociação nem as transferências normais do token.

## Perguntas frequentes

### Q: Dá para recuperar uma autoridade depois de renunciar?

**A:** Não. A renúncia é definitiva e não tem volta.

### Q: Por que renunciar às autoridades?

**A:** A renúncia aumenta a transparência do projeto e a confiança da comunidade.

### Q: Quais autoridades são as mais importantes?

**A:** Normalmente as de Mint (mintagem) e Freeze (congelamento), que garantem a segurança do suprimento do token e das contas dos holders.

### Q: A renúncia afeta a negociação do token?

**A:** Não. A negociação e as transferências normais do token seguem funcionando.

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
