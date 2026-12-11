---
description: "Emissão de token na Sui em um clique: conecte a carteira, preencha os campos e assine."
---

# Como criar um token na Sui

A ferramenta de emissão da GTokenTool para a Sui dispensa programação: conecte a carteira, informe nome e símbolo, envie o logo e assine uma vez para colocar o token na rede Sui. Nome, símbolo e decimais ficam gravados nos metadados on-chain e não podem ser alterados depois; o suprimento total define quantos tokens são mintados na primeira emissão.

A taxa da plataforma é de **10 SUI por emissão**, e o Gas da rede é pago à parte.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale a carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Se você não tiver essas carteiras, a OKX Web3 Wallet também serve.
3. Deixe pelo menos **11 SUI** na carteira: 10 SUI de taxa e o restante para cobrir o Gas. Saldo insuficiente faz a emissão falhar.
4. No celular, prefira a OKX Web3 Wallet; a TP Wallet não envia logo.

## Passo a passo

### 1. Abra a página de criação e conecte a carteira

Criar token: [https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

Na página, confirme no canto superior direito que a rede é a **Mainnet** e clique em «Conectar carteira», autorizando na extensão que aparecer. Quando a conexão termina, o endereço da carteira aparece no canto superior direito.

<figure><img src="../.gitbook/assets/en-sui3-create-token-connect.png" alt="Conectar carteira no canto superior direito"><figcaption><p>Confirme a Mainnet no canto superior direito e clique em «Conectar carteira»</p></figcaption></figure>

### 2. Preencha as informações básicas

A seção «Informações básicas» tem quatro campos:

* **Nome do token:** até 32 caracteres, apenas letras, números e pontuação em inglês.
* **Símbolo do token:** até 8 caracteres, e o primeiro não pode ser número.
* **Decimais:** recomendamos 9; com 9 decimais, o suprimento máximo é 10.000.000.000.
* **Suprimento total:** apenas números inteiros; tudo é mintado para a carteira conectada.

<figure><img src="../.gitbook/assets/en-sui3-create-token-base-info.png" alt="Preenchimento das informações básicas"><figcaption><p>Informações básicas: nome, símbolo, decimais e suprimento total</p></figcaption></figure>

### 3. Envie o logo e a descrição (opcional)

* **Logo do token (obrigatório):** aceita PNG / JPG / GIF / WebP; envie o arquivo ou cole o link da imagem. O ideal é uma imagem quadrada (1000×1000).
* **Descrição do token (opcional):** um resumo do projeto, até 320 caracteres, gravado nos metadados junto com o logo.

### 4. Escolha as opções de recurso

As «Opções de recurso» mudam o que o contrato on-chain é capaz de fazer e não podem ser adicionadas depois da emissão. Escolha conforme a sua necessidade:

* **Habilitar blacklist:** depois da emissão, você pode incluir endereços na blacklist em «Gerenciamento de token → Bloqueio».
* **Sufixo personalizado:** o sufixo entra no nome do módulo do contrato e só aceita letras minúsculas.

<figure><img src="../.gitbook/assets/en-sui3-create-token-features.png" alt="Opções de recurso"><figcaption><p>Opções de recurso: blacklist e sufixo personalizado</p></figcaption></figure>

### 5. Confirme a emissão e assine

Confira «Taxa de implantação: **10 SUI**» (o Gas é pago à parte) e clique em «Emitir»; confirme a autorização e o pagamento na carteira:

<figure><img src="../.gitbook/assets/en-sui3-create-token-launch.png" alt="Botão de emissão e taxa"><figcaption><p>Área de emissão: taxa de implantação de 10 SUI</p></figcaption></figure>

Depois da implantação, dá para ver a transação e os dados do token no [explorador da Sui](https://suiscan.xyz/):

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-43.png" alt=""><figcaption><p>Página do token no Suiscan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-26.png" alt="" width="497"><figcaption><p>Informações do token no Suiscan</p></figcaption></figure>

## Resultado e cuidados

* A emissão deu certo quando a página mostra o hash da transação e o Suiscan exibe essa transação.
* A taxa é de **10 SUI por emissão**, mais o Gas da rede; saldo insuficiente faz a operação falhar na hora.
* Nome, símbolo, decimais e opções de recurso ficam gravados no contrato on-chain e **não podem ser alterados nem complementados depois**, então revise tudo antes de enviar.
* O suprimento inicial vai inteiro para a carteira conectada; depois da emissão, você pode mintar mais ou mudar os metadados em «Gerenciamento de token».
* Na primeira emissão, vale testar com parâmetros pequenos e só fazer a versão definitiva depois de confirmar que está tudo certo.

## Dúvidas frequentes

### P: Depois de emitir, consigo mudar nome, símbolo ou suprimento total?

**R:** Nome, símbolo e decimais não mudam; o suprimento inicial é definido na emissão. Depois você pode mintar mais em «Gerenciamento de token → Mintar token», mas é preciso ter a autoridade de mintagem.

### P: Por que o logo é obrigatório?

**R:** O logo vai para a blockchain junto com os metadados, e as carteiras e exploradores o usam para exibir o ícone do token. Se ficar vazio, a emissão falha.

### P: Para que servem a blacklist e o sufixo personalizado?

**R:** A blacklist dá ao token o poder de bloquear endereços, acionável depois em «Gerenciamento de token → Bloqueio». O sufixo personalizado entra no nome do módulo, o que facilita identificar o token no explorador. Nenhum dos dois pode ser adicionado após a emissão.

### P: Quanto custa criar um token?

**R:** Hoje são **10 SUI por emissão**, mais o Gas da rede. O valor que vale é o que aparece em «Taxa de implantação» na página.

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
