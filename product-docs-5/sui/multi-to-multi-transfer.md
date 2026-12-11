---
description: "Transferência muitos-para-muitos na Sui: combine livremente carteiras de envio e endereços de destino."
---

# Como fazer transferência muitos-para-muitos na Sui

O modo «muitos para muitos» do envio em lote da GTokenTool permite **combinar livremente várias carteiras de envio com vários endereços de destino**: dá para usar valor fixo, definir o valor por endereço de destino ou esvaziar o saldo disponível de cada carteira de envio. Cai bem para quem toca vários conjuntos de carteiras e endereços ao mesmo tempo.

A taxa da plataforma é a que aparece na página, e o Gas da rede é pago à parte.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale a carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. As chaves privadas das carteiras de envio (uma por linha, apenas chaves Ed25519 da Sui).
3. A lista de endereços de destino (um por linha; duplicados são removidos automaticamente).
4. Um pouco de SUI em cada carteira de envio para o Gas.

## Passo a passo

### 1. Abra a página muitos-para-muitos

Transferência muitos-para-muitos: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)

Confirme no canto superior direito que a rede é a «Mainnet»; também dá para chegar aqui por «Este módulo», à direita. A página segue três etapas: «Preparar → Confirmar → Enviar em lote».

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar carteira no canto superior direito"><figcaption><p>Confirme a Mainnet no canto superior direito e clique em «Conectar carteira»</p></figcaption></figure>

### 2. Escolha o token e o modo de valor

* **Token:** escolha SUI ou o token específico a enviar;
* **Modo de valor:**
  * **Valor fixo:** todos os endereços de destino recebem a mesma quantidade;
  * **Valor personalizado:** você define um valor para cada endereço de destino;
  * **Usar todo o saldo:** cada carteira de envio manda todo o saldo disponível.

### 3. Informe as carteiras de envio e os endereços de destino

* **Carteiras de envio (chave privada):** cole uma chave por linha ou envie um arquivo; apenas chaves Ed25519 da Sui;
* **Endereços de destino:** um por linha ou por arquivo; duplicados são removidos automaticamente.

<figure><img src="../.gitbook/assets/en-sui3-multisender-setup.png" alt="Configuração do muitos-para-muitos"><figcaption><p>Modo de valor, carteiras de envio e endereços de destino</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-multisender-amounts.png" alt="Quantidades e envio"><figcaption><p>Quantidade por endereço, consulta de saldo e mapa de envios</p></figcaption></figure>

### 4. Defina a quantidade por endereço de destino

Em «Quantidade por endereço de destino», informe quanto cada carteira de envio manda para cada destino (modo de valor fixo).

### 5. Consulte o saldo e envie

Clique em «Consultar saldo» para conferir o saldo das carteiras e o detalhamento dos envios; depois siga para «Confirmar → Enviar em lote» e confirme transação por transação na carteira.

## Resultado e cuidados

* Ao terminar, confira transação por transação no Suiscan; a página mostra o mapa de envios e o resultado.
* A chave privada só assina localmente neste navegador e não é enviada. Antes de começar, exporte e guarde um backup.
* Carteira de envio sem saldo para o Gas pode ter a transação falhada; complete o saldo e tente de novo.
* A taxa e a forma de agrupamento valem conforme a página, com o Gas da rede por fora.

## Dúvidas frequentes

### P: O número de carteiras de envio e de endereços precisa ser igual?

**R:** Não. Os dois lados se combinam livremente; a relação de envio depende do modo de valor e da «Quantidade por endereço de destino».

### P: Quais formatos de chave privada são aceitos?

**R:** Apenas chaves Ed25519 da Sui (uma por linha), exportadas da carteira e coladas ou enviadas em arquivo.

### P: Os endereços podem se repetir?

**R:** Endereços de destino duplicados são removidos automaticamente; não é preciso limpar a lista à mão.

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
