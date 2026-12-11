---
description: "Transferência intermediária na Sui: passar o SUI por carteiras novas para esconder o rastro on-chain."
---

# Como fazer transferência intermediária na Sui

O modo «transferência intermediária» do envio em lote da GTokenTool usa **carteiras novas em vários níveis** para levar o SUI da carteira de origem até o endereço final, evitando que o destino fique ligado diretamente à origem. A intermediação só funciona com SUI, e o número de saltos pode ir de 1 a 500.

A taxa é calculada pelos endereços intermediários e pelos saltos (exemplo da página: cerca de 10 SUI a cada 100 endereços intermediários), e cada salto ainda precisa de Gas reservado. O valor que chega é menor que o enviado — vale a estimativa da página.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale a carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. A carteira de origem (conectada) ou a chave privada dela.
3. SUI suficiente: valor + taxa + Gas de cada salto.
4. O endereço final de destino.

## Passo a passo

### 1. Abra a página de transferência intermediária

Transferência intermediária: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay)

Confirme no canto superior direito que a rede é a «Mainnet»; também dá para chegar aqui por «Este módulo», à direita. A página segue três etapas: «Gerar → Revisar → Intermediar».

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar carteira no canto superior direito"><figcaption><p>Confirme a Mainnet no canto superior direito e clique em «Conectar carteira»</p></figcaption></figure>

### 2. Escolha a origem e o token

* **Origem:** «Carteira» (carteira conectada) ou «Chave privada»;
* **Token:** a intermediação só aceita SUI.

### 3. Informe o valor e o número de saltos

* **Valor:** quanto entra na primeira carteira intermediária;
* **Número de saltos:** 10 / 50 / 100 / 200 / 500 ou um valor personalizado (1–500). Quanto mais saltos, maior o tempo e o Gas.

### 4. Informe o endereço final e veja a estimativa

Digite o endereço final (quem recebe o SUI restante) e a página mostra a estimativa:

<figure><img src="../.gitbook/assets/en-sui3-relay-settings.png" alt="Configuração e estimativa da intermediação"><figcaption><p>Configuração: origem, valor, saltos, endereço de destino e estimativa</p></figcaption></figure>

* **Taxa:** calculada pelos endereços intermediários e pelos saltos;
* **Gas descontado:** conforme o Gas real na rede;
* **Valor máximo recebido:** o que chega depois de descontar o Gas real de cada salto.

### 5. Gere as carteiras intermediárias e faça os saltos

Clique em «Gerar endereços intermediários» e o navegador cria as carteiras localmente, nível por nível. Antes de começar, exporte e guarde com cuidado as chaves privadas dessas carteiras; depois siga as instruções da página e assine cada nível até concluir.

## Resultado e cuidados

* Cada salto desconta o Gas real, então o valor final recebido fica abaixo do enviado; quanto mais saltos, maior o Gas.
* As carteiras intermediárias são geradas localmente. Exporte e guarde as chaves privadas antes de começar, senão não há como recuperá-las.
* A taxa é calculada pelos endereços intermediários e pelos saltos (exemplo da página: cerca de 10 SUI a cada 100 endereços), valendo a estimativa mostrada.
* Só funciona com SUI; saldo insuficiente na origem pode interromper o processo no meio.

## Dúvidas frequentes

### P: Como a intermediação é cobrada?

**R:** Por endereço intermediário e por salto (cerca de 10 SUI a cada 100 endereços), mais o Gas reservado de cada salto. O valor final recebido fica menor que o enviado.

### P: Preciso guardar as chaves das carteiras intermediárias?

**R:** Sim. Elas são geradas localmente no navegador; exporte e guarde tudo antes de começar.

### P: Dá para mudar o número de saltos?

**R:** Dá, de 1 a 500. Quanto mais saltos, maior o tempo e o Gas.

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
