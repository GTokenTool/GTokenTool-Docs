---
description: Passo a passo completo para gerar LP Tokens adicionando liquidez na STON.fi.
---

# Como gerar o token de liquidez na STON.fi

A STON.fi é uma das principais exchanges descentralizadas AMM da TON e permite criar pools, adicionar e remover liquidez com TON e qualquer Jetton. Ao adicionar liquidez, você recebe LP Tokens que representam a sua cota na pool, e as taxas geradas pelas negociações aparecem no valor desses LP Tokens.

Este tutorial segue a ordem «conectar carteira → escolher token → informar quantidade → confirmar» para mostrar o fluxo completo de adicionar liquidez na STON.fi e gerar LP Tokens.

## Antes de começar

1. Uma carteira TON: Tonkeeper ([instalação](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), OpenMask ou MyTonWallet.
2. TON na mainnet para o Gas; o ideal é ter pelo menos 5–10 TON.
3. O par que você pretende colocar na pool, com valor parecido nos dois lados.
4. Confirme o endereço do contrato e as quantidades: criar a pool custa cerca de 1.7 TON além do Gas, então a carteira precisa de pelo menos 2.7 TON para iniciar a transação.
5. Dica de segurança: baixe a carteira nos canais oficiais, teste com valores pequenos antes de mover quantias maiores e guarde a frase de recuperação offline.

## Passo a passo

### 1. Conecte a carteira

Abra o site da STON.fi: [https://app.ston.fi/pools](https://app.ston.fi/pools) e clique em `Connect Wallet` no canto superior direito.

<figure><img src="../.gitbook/assets/en-ton2-ston-pools.png" alt=""><figcaption></figcaption></figure>

Aparece uma lista de carteiras: escolha a Tonkeeper e a extensão abre pedindo a conexão — clique para conectar.

<figure><img src="../.gitbook/assets/en-ton2-ston-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ton2-ston-tonkeeper.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. Gere a liquidez

Clique em `Add liquidity` e escolha o token que vai entrar na pool.

<figure><img src="../.gitbook/assets/en-ton3-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

Informe o endereço do contrato do token e defina a quantidade a adicionar.

<figure><img src="../.gitbook/assets/en-ton2-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

### 3. Confirme a transação

Depois de conferir tudo, clique em `Confirm`; a carteira abre para você confirmar.

## Resultado e cuidados

* A liquidez foi adicionada quando, após a confirmação, o LP Token correspondente aparece na página da pool.
* Criar a pool custa cerca de 1.7 TON além do Gas; a carteira precisa de pelo menos 2.7 TON para iniciar a transação.
* O valor do LP Token varia com a proporção dos ativos na pool — é o comportamento normal de uma pool AMM e inclui perda impermanente. O rendimento das taxas aparece no crescimento do valor do LP Token e a STON.fi não mostra isso separado.
* Se preferir não ir até a STON.fi, o site da GTokenTool para TON também tem ferramentas de liquidez, com taxa de 2 TON por operação e o Gas à parte: [criar liquidez](https://ton.gtokentool.com/fluidity/create) · [adicionar liquidez](https://ton.gtokentool.com/fluidity/add) · [remover liquidez](https://ton.gtokentool.com/fluidity/remove) · [queimar liquidez](https://ton.gtokentool.com/fluidity/burn)

## Dúvidas frequentes

### P: Por que meu token não tem avatar na STON?

**R:** É preciso fazer a solicitação na STON e ter mais de 10 mil dólares de liquidez na pool para entrar na lista padrão da STON e receber avatar. Formulário: [https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### P: Ao criar liquidez aparece saldo insuficiente.

**R:** Criar a pool na STON custa cerca de 1.7 TON além do Gas, então a carteira precisa de pelo menos 2.7 TON para iniciar a transação.

### P: Negociar na STON tem taxa?

**R:** Cada negociação paga 0.3%: 0.2% vão para a pool e são pagos aos provedores de liquidez, e 0.1% vai para o protocolo STON.fi.

### P: Por que o valor do meu LP Token muda?

**R:** É o comportamento normal de uma pool AMM: o valor acompanha a proporção dos ativos na pool e inclui perda impermanente.

### P: Adicionei liquidez e não vejo rendimento.

**R:** O rendimento aparece no próprio valor do LP Token; a STON.fi não mostra as taxas separadamente.

### P: Qual é o mínimo para adicionar liquidez?

**R:** Em teoria não há mínimo, mas com o Gas pesando demais a operação deixa de valer a pena. O recomendado é pelo menos o equivalente a 10 TON.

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
