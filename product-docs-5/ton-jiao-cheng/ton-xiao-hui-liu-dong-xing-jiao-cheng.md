---
description: Enviar os tokens de LP para o endereço buraco negro e queimar essa liquidez para sempre.
---

# Como queimar liquidez na TON

A ferramenta de queima envia os tokens de LP da STON.fi que estão na carteira para o endereço buraco negro, tirando-os de circulação para sempre. Depois da queima, ninguém consegue resgatar esses LPs e a liquidez correspondente fica travada na pool permanentemente — é uma operação **sem volta**.

A taxa da plataforma é de **2 TON por operação de carteira**, com o Gas da rede à parte. Dá para conectar a carteira ou importar chave privada / frase de recuperação e assinar localmente.

## Antes de começar

1. A carteira que detém o LP, ou a chave privada / frase de recuperação que vai importar.
2. Certeza de que não vai precisar resgatar essa parte do LP: depois da queima não há recuperação.
3. Taxa da plataforma de 2 TON por operação de carteira, mais o Gas da rede.
4. De preferência, faça um teste com pouco LP para confirmar a operação e as mensagens da página.

## Passo a passo

### 1. Abra a página de queima de liquidez

Abra: [https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn)

No topo da página você escolhe o modo de operação:

* **Operação por carteira:** usa a carteira conectada, com uma assinatura por passo;
* **Operação por chave privada:** importe a chave privada ou a frase de recuperação e assine localmente.

<figure><img src="../.gitbook/assets/ton-liq-burn-open-2026-12.png" alt="Queima de liquidez"><figcaption><p>Página de queima de liquidez</p></figcaption></figure>

### 2. Encontre a posição de LP e selecione

Depois de conectar ou importar a carteira, clique em «Atualizar» e a página lista em «Minha liquidez» as pools do endereço, o saldo de LP e a cota. Confira a pool e clique em «Selecionar».

<figure><img src="../.gitbook/assets/ton-liq-burn-list-2026-12.png" alt="Posições de LP"><figcaption><p>Em destaque: selecione a posição de LP a queimar</p></figcaption></figure>

### 3. Informe a quantidade e confirme o que é irreversível

Escolha 25%, 50%, 75%, 100% ou digite uma quantidade de LP personalizada. A página mostra o LP a queimar, o valor que fica travado para sempre e o aviso de que «a queima envia o LP para o endereço buraco negro e ninguém consegue recuperá-lo».

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="Quantidade a queimar"><figcaption><p>Em destaque: escolha 100% ou informe a quantidade; abaixo, o aviso de irreversibilidade</p></figcaption></figure>

### 4. Assine a queima

Confira a pool, a quantidade de LP e o aviso de perda impermanente e clique em «Queimar LP de N carteiras»; confirme a transação na carteira. No fim, verifique no explorador da TON: o saldo de LP diminui.

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="Botão de queima"><figcaption><p>Em destaque: confira e clique em «Queimar LP de 1 carteira»</p></figcaption></figure>

## Resultado e cuidados

* Com a transação confirmada, os tokens de LP vão para o endereço buraco negro e essa liquidez fica na pool para sempre, sem resgate possível.
* A taxa é de 2 TON por operação de carteira, mais o Gas; várias carteiras assinam e são cobradas separadamente.
* A queima não destrói os tokens da pool, apenas os comprovantes de LP correspondentes; os ativos continuam na pool, mas o controle dessa cota é abandonado para sempre.
* A queima não tem volta: confira pool, quantidade de LP e o impacto no projeto antes de assinar.

## Dúvidas frequentes

### P: Queimar LP destrói os tokens da pool?

**R:** Não. Os tokens continuam na pool, mas o comprovante de LP daquela cota é destruído para sempre, então essa liquidez não pode mais ser resgatada.

### P: Dá para recuperar depois da queima?

**R:** Não. O LP vai para o endereço buraco negro, ninguém consegue recuperá-lo e a operação não tem volta.

### P: Qual a diferença entre queimar e remover liquidez?

**R:** Remover liquidez destrói o LP e resgata os ativos dos dois lados; queimar liquidez destrói apenas o LP e deixa a liquidez travada na pool para sempre.

### P: Quanto custa a queima?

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
