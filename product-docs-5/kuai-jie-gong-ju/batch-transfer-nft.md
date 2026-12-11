---
description: Envie NFTs de um endereço para vários destinatários ao mesmo tempo. Importa arquivo CSV. Várias transferências numa única transação, com até 90% de economia de Gas.
---

# Envio de NFT em lote

A **ferramenta de envio de NFT em lote do GTokenTool** resolve o trabalho chato de transferir NFT em massa. Ela oferece **importação de vários endereços de uma vez, execução automática em lote e acompanhamento do status de cada envio em tempo real**, e a vantagem é gastar bem menos Gas e bem menos tempo, com cada ativo chegando ao destino certo. É feita para quem faz airdrop e ações de comunidade: **projetos de NFT, artistas digitais e administradores de comunidade** que querem engajar holders e divulgar a marca com eficiência.

## Antes de começar

* Conecte a carteira e confirme a rede, com a moeda nativa na carteira para o Gas.
* Tenha o endereço do contrato do NFT.
* Organize os endereços de destino e os tokenIds, um por linha.
* Confirme que a carteira conectada tem esses NFTs.

## Passo a passo

### 1. Conecte a carteira e informe o contrato do NFT

Abra o [envio de NFT em lote](https://gtokentool.com/sendernft?chainId=56), conecte a carteira e informe o endereço do contrato ERC-721 que vai ser enviado.

<figure><img src="../.gitbook/assets/en-batch2-nft-contract.png" alt=""><figcaption><p>Informe o endereço do contrato do NFT</p></figcaption></figure>

### 2. Aprove e informe os endereços de destino

Primeiro autorize o contrato da ferramenta em lote a transferir os NFTs desse contrato (uma única vez). Depois preencha linha por linha no formato “endereço de destino,TokenID”, até 200 linhas por lote.

<figure><img src="../.gitbook/assets/en-batch2-nft-list.png" alt=""><figcaption><p>Informe os endereços de destino e os TokenIDs</p></figcaption></figure>

### 3. Confira e envie

Confira a taxa de serviço, clique em enviar e confirme a transação na carteira.

<figure><img src="../.gitbook/assets/en-batch2-nft-submit.png" alt=""><figcaption><p>Confira e envie</p></figcaption></figure>

## Resultado e cuidados

* O envio de NFT em lote não tem taxa de plataforma, só o Gas.
* Cada tokenId só pode ser transferido uma vez, e a quantidade de endereços tem de corresponder à de tokenIds.
* Antes do envio grande, faça um teste com poucos itens para confirmar contrato e tokenIds.

## Perguntas frequentes

### P: Como a taxa é calculada?

**R:** O uso é gratuito; você paga apenas o Gas.

### P: Dá para desfazer um envio errado?

**R:** Transação on-chain não volta atrás. Confira antes de enviar.

### P: Se o envio falhar, o NFT volta?

**R:** Os NFTs que falharam voltam automaticamente para a carteira de origem.

### Conecte-se ao GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
