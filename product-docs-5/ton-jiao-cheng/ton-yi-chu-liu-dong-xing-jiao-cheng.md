---
description: Retirar liquidez de uma pool STON.fi e resgatar os dois ativos conforme a sua cota de LP.
---

# Como remover liquidez na TON

A ferramenta de remoção retira liquidez de uma pool STON.fi: escolha a posição de LP que está na carteira, defina a porcentagem de saída e a pool devolve a moeda base e a moeda de cotação na proporção da sua cota. Funciona com uma carteira só e também importando várias carteiras para sair em lote.

A taxa da plataforma é de **2 TON por operação de carteira**, com o Gas da rede à parte.

## Antes de começar

1. A carteira que detém o LP, ou a chave privada / frase de recuperação que vai importar.
2. A pool e a quantidade de LP que vai retirar; os LPs aparecem na lista de tokens e na STON.fi.
3. Taxa da plataforma de 2 TON por operação de carteira, mais o Gas da rede.
4. A saída devolve os dois ativos conforme o estado da pool no momento da execução on-chain, então as quantidades reais podem variar um pouco em relação à prévia.

## Passo a passo

### 1. Abra a página de remoção de liquidez

Abra: [https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove)

No topo da página você escolhe o modo de operação:

* **Operação por carteira:** usa a carteira conectada, com uma assinatura por passo;
* **Operação por chave privada:** importe a chave privada ou a frase de recuperação e assine localmente — melhor para sair de várias carteiras em lote.

<figure><img src="../.gitbook/assets/ton-liq-remove-open-2026-12.png" alt="Remoção de liquidez"><figcaption><p>Página de remoção de liquidez</p></figcaption></figure>

### 2. Encontre a posição de LP e selecione

Depois de conectar ou importar a carteira, clique em «Atualizar» e a página lista em «Minha liquidez» as pools do endereço, o saldo de LP, a cota e a estimativa de valor. Confira a pool e clique em «Selecionar».

<figure><img src="../.gitbook/assets/ton-liq-remove-list-2026-12.png" alt="Posições de LP"><figcaption><p>Em destaque: selecione a posição de LP a retirar</p></figcaption></figure>

### 3. Defina a porcentagem de saída

Você pode escolher **25%, 50%, 75% ou 100%**, ou informar uma quantidade personalizada de LP. A página mostra a quantidade estimada de moeda base e de cotação que volta.

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="Porcentagem de saída"><figcaption><p>Em destaque: escolha 100% ou informe uma porcentagem personalizada</p></figcaption></figure>

### 4. Assine e confira

Clique em «Retirar de N carteiras» e confirme a transação na carteira. Ao terminar, confira o saldo dos dois tokens na carteira e verifique o resultado no explorador da TON.

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="Botão de retirada"><figcaption><p>Em destaque: confira e clique em «Retirar de 1 carteira»</p></figcaption></figure>

## Resultado e cuidados

* A retirada terminou quando, após a confirmação, o LP é destruído e a pool devolve os dois ativos conforme as reservas atuais e a sua cota.
* A taxa é de 2 TON por operação de carteira, mais o Gas; várias carteiras assinam e são cobradas separadamente.
* As quantidades reais dependem do estado da pool na execução on-chain e podem variar um pouco em relação à prévia, incluindo perda impermanente.
* A retirada não tem volta: confira pool, quantidade de LP e porcentagem antes de assinar.

## Dúvidas frequentes

### P: A retirada devolve os dois tokens?

**R:** Sim. Ao destruir o LP, a pool devolve moeda base e moeda de cotação conforme as reservas atuais e a sua cota; as quantidades reais são as da execução on-chain.

### P: A retirada tem risco extra de preço?

**R:** Tem. A proporção da pool muda com as negociações e a liquidação usa a proporção do momento, o que pode incluir perda impermanente; a prévia é apenas estimativa.

### P: Como retirar de várias carteiras?

**R:** Alterne para «Operação por chave privada», importe as chaves privadas ou frases de recuperação, escolha a porcentagem e assine uma a uma; cada carteira paga a própria taxa.

### P: Quanto custa a retirada?

**R:** 2 TON de taxa da plataforma por operação de carteira, mais o Gas da rede, conforme o valor na confirmação da carteira.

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
