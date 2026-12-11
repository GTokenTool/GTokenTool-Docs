---
description: Como comprar um domínio na GoDaddy e resolver para o site da IDO.
---

# Guia de resolução de domínio

O guia tem duas partes: comprar o domínio na GoDaddy e apontar o domínio para o site da IDO da GTokenTool, e por fim vincular o domínio no console da IDO.

## Antes de começar

1. Uma conta na GoDaddy e uma forma de pagamento válida.
2. Uma IDO já criada (com “configurações de domínio” disponíveis no console).
3. O domínio escolhido, por exemplo `suamarca.com`.

## 1. Comprar o domínio na GoDaddy

### 1. Abra o site da GoDaddy e crie a conta

[Ir para o site da GoDaddy](https://www.godaddy.com/)

### 2. Desça até o fim da página e escolha a forma de pagamento

<figure><img src="../.gitbook/assets/image (384).png" alt=""><figcaption><p>Escolher a forma de pagamento</p></figcaption></figure>

### 3. Escolha o domínio e adicione ao carrinho

<figure><img src="../.gitbook/assets/image (383).png" alt=""><figcaption><p>Escolher o domínio</p></figcaption></figure>

### 4. Clique em continuar para ir ao carrinho

<figure><img src="../.gitbook/assets/image (385).png" alt=""><figcaption><p>Ir ao carrinho</p></figcaption></figure>

### 5. Clique em “estou pronto para pagar”

<figure><img src="../.gitbook/assets/image (388).png" alt=""><figcaption><p>Pronto para pagar</p></figcaption></figure>

### 6. Conclua o pagamento

Siga as instruções da página até o fim; o domínio aparece em “meus produtos”.

## 2. Apontar o domínio para o site da IDO

### 1. Abra a página “meus produtos”

[Ir para a página meus produtos](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src="../.gitbook/assets/image (389).png" alt=""><figcaption><p>Meus produtos</p></figcaption></figure>

### 2. Selecione o domínio recém-comprado e clique em DNS

<figure><img src="../.gitbook/assets/image (390).png" alt=""><figcaption><p>Entrar nas configurações de DNS</p></figcaption></figure>

### 3. Clique em “adicionar novo registro”

<figure><img src="../.gitbook/assets/image (391).png" alt=""><figcaption><p>Adicionar novo registro</p></figcaption></figure>

### 4. Preencha o registro como na imagem e salve

* Tipo: `CNAME`
* Nome: `ido`
* Valor: `dns.gtokentool.com`

<figure><img src="../.gitbook/assets/image (393).png" alt=""><figcaption><p>Preencher o registro CNAME</p></figcaption></figure>

### 5. Vincule o domínio no console da IDO

Abra “configurações de domínio” no console da IDO, informe `ido.seudominio` (por exemplo `ido.example.com`) e confirme.

<figure><img src="../.gitbook/assets/image (394).png" alt=""><figcaption><p>Vincular o domínio no console</p></figcaption></figure>

### 6. Espere a resolução propagar

Um domínio recém-comprado pode levar cerca de 1 hora, mas o normal é por volta de 10 minutos. Quando propagar, `ido.seudominio` abre o site da IDO.

## Resultado e cuidados

* O registro de resolução é do tipo `CNAME`, não um registro A; o valor é sempre `dns.gtokentool.com`.
* No nome do registro vai só `ido`, sem o sufixo do domínio; o que você vincula no console é o endereço completo `ido.seudominio`.
* Domínio novo leva tempo para resolver, e de 10 minutos a 1 hora é normal; nesse intervalo não fique mudando o registro.
* Se depois de 1 hora ainda não abrir, confira se o CNAME foi salvo e depois peça ajuda na comunidade oficial do Telegram.

## Perguntas frequentes

### P: Quanto tempo a resolução leva?

**R:** Normalmente por volta de 10 minutos; em domínio novo, até 1 hora.

### P: O que colocar no valor do CNAME?

**R:** Sempre `dns.gtokentool.com`; no nome do registro, `ido`.

### P: Por que não abre mesmo depois de vincular?

**R:** Espere o DNS propagar, confirme se o console está com `ido.seudominio` e verifique se o registro CNAME não foi sobrescrito por outro registro.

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
