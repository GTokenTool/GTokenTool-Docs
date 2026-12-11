---
description: "Ferramenta de endereço vanity de contrato: varre o salt do CREATE2 para o endereço do contrato nascer com o prefixo ou sufixo escolhido e mostra o resultado antes do deploy."
---

# Endereço vanity de contrato

Aviso: instale antes a extensão da MetaMask. Tutorial: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

## Antes de começar

* Tenha o endereço da carteira que vai fazer o deploy e os parâmetros da factory (vale o que a página mostra).
* Decida o prefixo ou sufixo que o endereço deve ter.
* A varredura do vanity é calculada localmente e não custa nada.

## Passo a passo

### 1. Abra a ferramenta e conecte a carteira

Abra a [ferramenta de endereço vanity de contrato](https://gtokentool.com/tool/vanity?chainId=56), conecte a carteira e confirme a rede.

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>Depois de conectar a carteira, você entra na ferramenta de vanity de contrato</p></figcaption></figure>

### 2. Defina prefixo e sufixo e varra

Informe o prefixo ou sufixo desejado para o endereço e clique em iniciar a varredura; o cálculo é local e não tem custo.

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption><p>undefined</p></figcaption></figure>

### 3. Copie o Bytecode e faça o deploy

Quando encontrar um endereço que sirva, copie o Bytecode que a página mostra e use na ferramenta de deploy (o deploy continua exigindo Gas).

## Resultado e cuidados

* A ferramenta varre o salt do CREATE2 e gera um endereço de contrato com o prefixo/sufixo escolhido; isso muda só o endereço, não a lógica do contrato.
* A varredura é local e não tem taxa de plataforma; quanto mais longa a condição, mais tempo demora.
* Ao encontrar o resultado, leve o salt / endereço de volta para a página de criação do contrato e faça o deploy.
* Se a condição for longa demais e nada aparecer, encurte o prefixo/sufixo ou tente outro conjunto.

## Perguntas frequentes

### P: A ferramenta de vanity cobra algo?

**R:** É gratuita; consome apenas o processamento local.

### P: Dá para definir prefixo e sufixo?

**R:** Vale o que a página aceita; quanto mais longa a condição, mais demora a varredura.

### P: Como uso o resultado?

**R:** Leve o salt / endereço de volta para a página de criação do contrato correspondente.

### P: Sempre encontro um resultado?

**R:** Quanto mais longa a condição, mais difícil. Se não aparecer, encurte o prefixo/sufixo ou troque a condição.
