# Como enviar tokens em lote na Tron

A ferramenta de envio em lote da GTokenTool serve para mandar TRX ou tokens TRC-20 de **uma carteira** para vários endereços: cole ou suba a lista de endereços e valores, confira e assine uma vez para enviar por lotes. Ideal para airdrops, distribuição de recompensas e transferências para muitos endereços.

A taxa da plataforma é de **30 TRX por lote**, com até **200 endereços** por lote e sem cobrança por endereço; a energia da rede é cobrada à parte. TRX e qualquer token TRC-20 seguem o mesmo fluxo.

## Tutorial em vídeo

{% embed url="https://youtu.be/DQ1YmRUB7MM" %}

## Antes de começar

1. TronLink ou qualquer carteira de navegador que injete o objeto da rede Tron.
2. O TRX ou os tokens TRC-20 a enviar e a lista de destinatários, com apenas duas colunas: endereço e valor.
3. TRX suficiente na carteira: 30 TRX de taxa por lote e a energia da rede. Listas com mais de 200 endereços são divididas em vários lotes.
4. Rede em «Mainnet». O contrato de envio em lote só existe na mainnet; na testnet o recurso fica desativado.

## Passo a passo

### 1. Abra o envio em lote e conecte a carteira

Abra: [https://tron.gtokentool.com/batchSender](https://tron.gtokentool.com/batchSender)

Clique em «Conectar carteira» no canto superior direito e autorize a TronLink, mantendo a rede em «Mainnet».

<figure><img src="../.gitbook/assets/en-tron2-batch-connect.png" alt="Conectar carteira"><figcaption><p>Confirme a rede no canto superior direito e conecte a carteira</p></figcaption></figure>

### 2. Escolha o ativo do airdrop

* **Endereço do token em branco:** envia TRX nativo.
* **Endereço do contrato TRC-20:** envia esse token. No primeiro envio, é preciso autorizar o total do lote para o contrato de envio em lote; depois, uma única chamada distribui seu saldo transferência por transferência, sem assinar um endereço por vez.

<figure><img src="../.gitbook/assets/en-tron2-batch-asset.png" alt="Escolha do ativo do airdrop"><figcaption><p>Em branco envia TRX; com o endereço do contrato, TRC-20</p></figcaption></figure>

### 3. Prepare a lista de destinatários

Há dois caminhos:

* colar direto no campo, com um endereço por linha;
* subir um arquivo CSV, TXT ou XLSX. A planilha precisa de apenas duas colunas, endereço e valor; o `.xls` antigo não é aceito — salve como `.xlsx` ou CSV.

A página oferece um modelo de lista para download. Antes de calcular o total, endereços repetidos são unificados em uma única transferência e listados na tela.

<figure><img src="../.gitbook/assets/en-tron2-batch-address.png" alt="Preparação da lista de destinatários"><figcaption><p>Cole a lista ou envie um CSV / TXT / XLSX</p></figcaption></figure>

### 4. Defina os valores

Com a lista pronta, escolha como definir o valor:

* **Valor uniforme:** o mesmo valor para todos os endereços; informe e clique em «Aplicar a todos».
* **Aleatório no intervalo:** defina mínimo e máximo e distribua por linha, com até 6 casas decimais.

O valor precisa respeitar as casas decimais do token.

<figure><img src="../.gitbook/assets/en-tron2-batch-amount.png" alt="Definição dos valores"><figcaption><p>Valor uniforme ou aleatório no intervalo</p></figcaption></figure>

### 5. Confira a prévia e as taxas

A «Prévia do pareamento» lista cada linha com endereço e valor; revise linha por linha antes de enviar.

As taxas têm duas partes:

* **Taxa de serviço:** 30 TRX fixos por lote de até 200 endereços.
* **Energia da rede:** estimada linha a linha com um dry-run on-chain; sem dados, usa 32.000 de energia como base, mais 10% de margem.

Listas com mais de 200 endereços são cortadas em lotes consecutivos, cada um cobrado a 30 TRX.

<figure><img src="../.gitbook/assets/en-tron2-batch-fee.png" alt="Prévia e taxas"><figcaption><p>Confira a prévia e as taxas e clique em «Iniciar airdrop»</p></figcaption></figure>

### 6. Assine e envie

Uma lista exige apenas uma confirmação de assinatura. Clique em «Iniciar airdrop» e confirme na janela da TronLink; o canto inferior direito mostra o progresso e o status das transações, e no fim você pode conferir linha por linha.

{% hint style="info" %}
No envio de TRC-20, só o total do lote é autorizado ao contrato; o restante do saldo da carteira não é tocado.
{% endhint %}

## Resultado e cuidados

* O lote foi para a blockchain quando a página indica sucesso e o [TronScan](https://tronscan.org) mostra tudo pelo hash da transação ou pelo endereço de destino.
* Cada lote aceita até 200 endereços; listas maiores são divididas e cada lote custa 30 TRX.
* Endereços repetidos são unificados antes do cálculo do total, evitando pagar duas vezes para a mesma pessoa.
* O envio em lote só funciona na mainnet; na testnet o recurso não está disponível.
* A energia da rede é estimada por dry-run; o consumo real é o da blockchain.

## Dúvidas frequentes

### P: O envio em lote cobra por endereço?

**R:** Não. Um lote de até 200 endereços custa 30 TRX, mais a energia da rede daquelas transações. Cada lote novo custa outros 30 TRX.

### P: O que acontece com endereços repetidos na lista?

**R:** Eles são unificados em uma única transferência antes do cálculo do total, e o resultado aparece na página.

### P: Quantos endereços cabem em um envio?

**R:** 200 por lote. Listas maiores são divididas em lotes consecutivos, cada um a 30 TRX.

### P: Por que não dá para enviar em lote na testnet?

**R:** O contrato de envio em lote foi implantado e configurado apenas na mainnet; na testnet o recurso está desligado.

### P: Preciso entregar a chave privada à plataforma?

**R:** Não. Depois de conectar a carteira, quem assina é a sua própria carteira, e a plataforma não guarda chaves privadas.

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
