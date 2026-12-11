---
description: Altere nome, símbolo, logo, descrição e links sociais do token enquanto você mantiver a autoridade de atualização.
---

# Atualizar informações do token Solana

Esta página mostra como alterar as informações que aparecem on-chain (os metadados) de um token já emitido: nome, símbolo, logo, descrição, site e links das redes sociais. Os usos mais comuns são rebranding do projeto, troca de logo ou correção de dados preenchidos errado na criação.

Se dá ou não para alterar depende da autoridade de atualização (Update Authority): só consegue quem não renunciou a ela na criação e cuja carteira conectada ainda a detém. Uma vez renunciada, as informações não mudam mais.

## Tutorial em vídeo

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## Preparação

1. Uma carteira Solana que detenha a autoridade de atualização do token.
2. SOL suficiente na carteira para a taxa: atualizar as informações custa 0.05 SOL.
3. O endereço do token a alterar e o material novo: nome, símbolo, logo etc.

## Passo a passo

### 1. Abra a página de atualização e conecte a carteira

Abra a página de atualização: [https://sol.gtokentool.com/zh-CN/Token/management/actions/update](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)

Conecte a carteira e escolha **Main** (mainnet) no seletor de rede.

<figure><img src="../../.gitbook/assets/en-soltok-meta-connect-modal.png" alt=""><figcaption><p>Conectar a carteira e escolher a mainnet</p></figcaption></figure>

### 2. Informe o token e confira se você tem a autoridade de atualização

Informe o endereço do token; a página carrega e mostra as informações atuais dele.

<figure><img src="../../.gitbook/assets/en-soltok-meta-loaded.png" alt=""><figcaption><p>Informar o token para carregar as informações</p></figcaption></figure>

Se a carteira conectada não tiver a autoridade de atualização, a parte de baixo da página avisa que não é possível alterar. Nesse caso, troque para a carteira que detém a autoridade; se a autoridade já tiver sido renunciada, as informações do token não mudam mais.

<figure><img src="../../.gitbook/assets/en-soltok-meta-no-authority.png" alt=""><figcaption><p>Como fica quando não há autoridade</p></figcaption></figure>

### 3. Preencha os dados novos

Com a autoridade confirmada, preencha o que precisa ser atualizado:

**Nome do token**: o nome completo (por exemplo, GTEST). Aceita inglês, chinês ou a mistura dos dois, com até 32 caracteres.

**Símbolo do token**: a abreviação (por exemplo, GTT). Aceita inglês, chinês ou a mistura dos dois, com até 10 caracteres.

**Logo**: a imagem do token, que aparece na carteira e em outros lugares. O arquivo não pode passar de 2 MB.

Os campos abaixo são opcionais:

**Descrição (opcional)**: um resumo do token.

**Site**: link do site do projeto.

**Telegram**: link do Telegram.

**Twitter**: link do Twitter (X).

**Discord**: link do Discord.

### 4. Clique em “Confirmar” para enviar a alteração

Confira as informações e clique em “Confirmar”. Quando a carteira pedir a confirmação da transação, clique em “`Confirm`”.

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>Confirmação na carteira</p></figcaption></figure>

{% hint style="warning" %}
Em geral, se a cobrança foi feita, a alteração deu certo. Se a carteira já cobrou a taxa mas a página diz que a atualização falhou, não clique de novo: primeiro busque o endereço do contrato no explorador da Solana e confira se as informações já mudaram.
{% endhint %}

### 5. Confira se a alteração funcionou

Você pode olhar as informações do token na carteira ou buscar o endereço dele no [explorador da Solana](https://solscan.io/).

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>Comparação das informações on-chain</p></figcaption></figure>

## Resultado e cuidados

* Se o explorador da Solana mostra as informações novas, a alteração deu certo. Os dados on-chain são atualizados na hora; já a exibição dentro da carteira só muda quando a carteira coleta os dados de novo.
* Enquanto você não renunciar à autoridade de atualização, em teoria dá para alterar quantas vezes quiser. Mas, pensando na longevidade do projeto, vá com calma.

## Perguntas frequentes

### Q: Que informações dá para atualizar pelo GTokenTool?

**A:** Dá para alterar nome completo, símbolo, logo, descrição e os links — ou seja, os metadados do token.

### Q: Quanto custa atualizar as informações do token?

**A:** A atualização custa 0.05 SOL.

### Q: A atualização vale na hora?

**A:** Vale. Os dados on-chain são atualizados imediatamente; dentro da carteira, só depois que ela coleta os dados novamente.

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
