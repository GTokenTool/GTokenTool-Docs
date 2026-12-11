---
description: "Coleta em lote na Sui: juntar os ativos de várias carteiras em um único endereço."
---

# Como fazer coleta em lote na Sui

O modo «muitos para um» do envio em lote da GTokenTool serve para juntar os ativos de **várias carteiras** em **um endereço de destino**. Basta importar as chaves privadas das carteiras de origem e informar o endereço de coleta para executar tudo em lote — ideal para reunir SUI ou tokens espalhados por aí.

A taxa da plataforma é de **0.1 SUI por carteira de origem**, e o Gas da rede é pago à parte. Cada carteira de origem precisa de pelo menos 0.102 SUI (0.1 de taxa + 0.002 reservado para Gas); abaixo disso, é ignorada.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale a carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. As chaves privadas das carteiras a coletar (uma por linha).
3. O endereço que vai receber tudo.
4. Um pouco de SUI em cada carteira de origem para o Gas e a taxa.

## Passo a passo

### 1. Abra a página de coleta

Coleta em lote: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)

Confirme no canto superior direito que a rede é a «Mainnet». Também dá para chegar aqui por «Este módulo», à direita, trocando de modo.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar carteira no canto superior direito"><figcaption><p>Confirme a Mainnet no canto superior direito e clique em «Conectar carteira»</p></figcaption></figure>

### 2. Escolha o token e informe o endereço de coleta

* **Token:** escolha SUI ou o token específico a coletar;
* **Endereço de coleta:** tudo o que for coletado vai para cá;
* **Quantidade por carteira:** em branco significa tudo; no SUI nativo, o Gas é descontado antes.

<figure><img src="../.gitbook/assets/en-sui3-sweep-settings.png" alt="Configurações da coleta"><figcaption><p>Configurações: token, endereço de destino e quantidade por carteira</p></figcaption></figure>

### 3. Confirme a taxa

A taxa é cobrada por carteira de origem (0.1 SUI cada) e sai junto com a transação de coleta daquela carteira. A página mostra o total estimado; carteiras sem saldo, ignoradas ou com falha não são cobradas.

<figure><img src="../.gitbook/assets/en-sui3-sweep-fee.png" alt="Taxa"><figcaption><p>Taxa: 0.1 SUI por carteira de origem</p></figcaption></figure>

### 4. Importe as carteiras de origem

Em «Importar carteiras de origem», cole uma chave privada por linha ou envie um arquivo; aceita os formatos `suiprivkey…`, Base64 e Hex. A chave é usada só na memória local para assinar: não é enviada e não fica salva no navegador.

<figure><img src="../.gitbook/assets/en-sui3-sweep-import.png" alt="Importação das carteiras de origem"><figcaption><p>Carteiras de origem: a chave privada só assina localmente</p></figcaption></figure>

### 5. Comece a coleta

Clique em «Iniciar coleta»; a assinatura e o envio acontecem em lotes, localmente. A página mostra quantas carteiras foram reconhecidas e o resultado de cada uma.

## Resultado e cuidados

* Ao terminar, o saldo do endereço de destino aumenta e o Suiscan exibe as transações.
* A taxa é de **0.1 SUI por carteira de origem**; cada uma precisa de pelo menos 0.102 SUI, senão é ignorada.
* No SUI nativo, o Gas real é simulado e descontado com precisão, com o objetivo de zerar o saldo da carteira de origem.
* Só paga taxa a carteira que conseguiu iniciar a transação de coleta; sem saldo, ignorada ou com falha, não há cobrança.
* A chave privada é usada apenas localmente. Ainda assim, prefira carteiras temporárias e faça um teste pequeno antes do lote completo.

## Dúvidas frequentes

### P: O saldo da carteira de origem fica zerado depois da coleta?

**R:** Na coleta de SUI nativo, o Gas é simulado e descontado com precisão justamente para zerar o saldo da carteira de origem.

### P: Por que algumas carteiras foram ignoradas?

**R:** Carteiras com saldo abaixo de 0.102 SUI (taxa + reserva de Gas) são ignoradas. Complete o saldo e tente de novo.

### P: A chave privada é enviada para algum lugar?

**R:** Não. Ela fica só na memória desta página, para assinar localmente: não é enviada nem gravada no armazenamento do navegador.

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
