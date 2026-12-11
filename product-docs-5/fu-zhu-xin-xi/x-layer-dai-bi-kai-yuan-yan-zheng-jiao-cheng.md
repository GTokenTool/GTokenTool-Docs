---
description: Como verificar o código-fonte do seu token X Layer no explorador OKLink
---

# Como verificar o código-fonte de um token X Layer

Muita gente cria o token no GTokenTool e depois não sabe como publicar o código. Este tutorial mostra, passo a passo, como verificar o código-fonte de um token na X Layer (a OK Chain), deixando o contrato com o código aberto no explorador.

## O que é abrir o código-fonte? <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

Abrir o código-fonte é publicar o contrato do token inteiro, sem esconder nada, para que qualquer pessoa consiga ler o código pelo explorador de blocos. Assim fica fácil ver se existe alguma backdoor no contrato — e é justamente isso que deixa quem compra mais tranquilo.

## Passo a passo da verificação do token X Layer <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### 1. Abra a página de gerenciamento de tokens

Primeiro, entre na página de gerenciamento de tokens: [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

Na página, selecione a rede X Layer e conecte a carteira.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>Conecte a carteira e selecione a rede X Layer</p></figcaption></figure>

### 2. Escolha o token e abra o console

### 3. Clique em "Entrar no explorador de blocos"

### 4. Clique em "Contrato"

### 5. Clique em "Verificar contrato"

### 6. Preencha os parâmetros

**Endereço do contrato:** informe o endereço do contrato do token.

**Tipo de compilador:** Solidity (SingleFile)

**Versão do compilador:** v0.8.6+commit.11564f7e

Com tudo preenchido, clique em "`Avançar`".

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>Preencha os parâmetros</p></figcaption></figure>

### 7. Selecione os parâmetros

**Otimização habilitada:** Sim

**Otimizações:** 200

**Baseado em IR:** Não

**Tipo de licença de código aberto:** MIT License (MIT)

**Versão da EVM:** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>Selecione os parâmetros</p></figcaption></figure>

### 8. Copie o código-fonte

Volte ao console do GTokenTool e clique em "`Copiar código-fonte`".

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>Copie o código-fonte</p></figcaption></figure>

Depois de copiar, cole o código na página de verificação.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>Cole o código-fonte do contrato</p></figcaption></figure>

### 9. Clique em "Enviar"

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>Clique em "Enviar"</p></figcaption></figure>

Espere alguns instantes e a verificação é concluída.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>Verificação concluída</p></figcaption></figure>

Clique no endereço do contrato e depois em "`Contrato`" para confirmar que o código-fonte já está publicado.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>Código-fonte do contrato verificado</p></figcaption></figure>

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
