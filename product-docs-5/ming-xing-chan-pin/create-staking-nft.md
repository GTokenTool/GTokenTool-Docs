---
description: "Crie um pool de staking de NFT: o usuário deposita NFTs de uma coleção, minera recompensas por segundo, com período de bloqueio e comissão de indicação."
---

# Criar staking NFT

Staking NFT é deixar NFTs em um pool e receber um token de recompensa de forma contínua ao longo do tempo. O usuário pode depositar vários NFTs de uma vez, a recompensa acumula por segundo e pode ser resgatada quando quiser, e na retirada ele recebe os mesmos NFTs de volta.

O fluxo de criação é praticamente o mesmo do [staking de mineração](create-mining.md); a diferença é que o ativo depositado deixa de ser ERC-20 e passa a ser uma coleção NFT.

## Antes de começar

1. Uma carteira EVM ([instalar a MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), com moeda nativa para a taxa de implantação e o Gas.
2. O **endereço do contrato do NFT** que o pool vai aceitar. O pool só aceita NFTs dessa coleção, e o usuário precisa autorizar o NFT antes de depositar.
3. **Token de recompensa**: o que o usuário minera, distribuído pela carteira do criador. Separe “recompensa diária × dias” em quantidade suficiente.
4. Decidir se haverá período de bloqueio e comissão de indicação.

## Passo a passo

### 1. Conecte a carteira e escolha a rede

Abra [https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56), conecte a carteira e escolha a rede.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-form.png" alt=""><figcaption><p>Preencha os parâmetros do staking NFT</p></figcaption></figure>

### 2. Preencha os parâmetros

<figure><img src="../.gitbook/assets/en-ft-nftstaking-fields.png" alt=""><figcaption><p>Informe o contrato do NFT, o token de recompensa e a recompensa diária</p></figcaption></figure>

* **Início**: a contagem começa nesse horário.
* **Duração (dias)**: por quantos dias o pool funciona.
* **Endereço do contrato do NFT**: só aceita NFTs dessa coleção.
* **Token de recompensa**: o endereço do token que o usuário minera.
* **Endereço do proprietário**: o administrador do pool, que pode alterar os dados do projeto e o período de bloqueio; por padrão, a carteira atual.
* **Recompensa diária**: quanto do token de recompensa é distribuído por dia; aceita decimais.

### 3. Limites opcionais

<figure><img src="../.gitbook/assets/en-ft-nftstaking-limits.png" alt=""><figcaption><p>Defina período de bloqueio, limite por endereço e outros limites opcionais</p></figcaption></figure>

Depois de ligar as opções correspondentes, você pode definir:

* **Staking máximo / mínimo**: limita a quantidade depositada por endereço.
* **Comissão de indicação (%)**: o indicante recebe uma parte do rendimento de mineração de quem ele indicou.
* **Período de bloqueio (dias)**: depois de depositar, o usuário espera esses dias para retirar; 0 significa sem bloqueio.

A página calcula o total de recompensas em tempo real; confira o saldo do token de recompensa antes de enviar.

### 4. Confira as taxas e crie

Depois de conferir os parâmetros, clique em `confirmar criação do staking NFT` e, na carteira, autorize o token de recompensa e pague a taxa de implantação e o Gas. Implantado o pool, ele já aparece na [lista de staking NFT](https://www.gtokentool.com/miningListnft).

<figure><img src="../.gitbook/assets/en-ft-nftstaking-submit.png" alt=""><figcaption><p>Confira as taxas e confirme a criação do staking NFT</p></figcaption></figure>

## Resultado e cuidados

* O usuário encontra o pool na [lista de staking NFT](https://www.gtokentool.com/miningListnft) e, dentro dele, pode depositar vários NFTs de uma vez, retirar e resgatar rendimentos.
* A página do pool mostra número de participantes, total depositado, início e fim, total distribuído, duração do bloqueio, a coleção NFT aceita e o token de recompensa.
* O proprietário, em [Gestão do pool](https://www.gtokentool.com/mining/info?chainId=56), pode alterar nome do projeto, descrição, links de redes sociais e período de bloqueio; recompensa, duração e limites não podem ser alterados depois da criação.
* Durante o staking os NFTs ficam em custódia do pool e, na retirada, voltam os mesmos tokenIds.

## Perguntas frequentes

### P: Quais NFTs podem ser depositados?

**R:** Só os da coleção definida na implantação do pool. A página do pool mostra o endereço da coleção; confira antes de depositar.

### P: Quantos NFTs dá para depositar de uma vez?

**R:** Dá para selecionar vários. O limite da página depende de quantos NFTs dessa coleção você tem; cada endereço continua sujeito ao staking mínimo e máximo configurado.

### P: Recebo de volta os mesmos NFTs?

**R:** Sim. Durante o staking os NFTs ficam sob a custódia do contrato do pool e, na retirada, voltam os mesmos tokenIds.

### P: Dá para retirar durante o período de bloqueio?

**R:** Não. O bloqueio conta a partir do último depósito e a retirada só é liberada depois que ele termina; durante o bloqueio ainda dá para resgatar as recompensas já geradas.

### P: O que acontece quando o pool de recompensas esvazia?

**R:** O staking continua funcionando, mas não gera rendimento novo até o projeto repor o token de recompensa.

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
