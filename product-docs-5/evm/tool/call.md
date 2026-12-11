---
description: Cole o endereço do contrato e a ABI para ler e gravar qualquer método, uma vez ou repetidas vezes.
---

# Chamada de contrato: cole a ABI e leia/grave qualquer contrato

Com o endereço do contrato e a ABI colados, a página lista sozinha todos os métodos de leitura e de escrita: nos de leitura basta preencher os parâmetros e ler, sem assinatura; nos de escrita você define quantas vezes e com que intervalo — 1 é uma chamada única, N repetem a chamada N vezes em sequência.

## Antes de começar

1. Abra a ferramenta de chamada de contrato: [https://www.gtokentool.com/tool/call?chainId=56](https://www.gtokentool.com/tool/call?chainId=56) e, na barra do topo, escolha a rede do contrato.
2. Tenha o endereço do contrato e a **ABI em JSON**: dá para copiar o bloco inteiro da aba Contract do explorador de blocos, sem editar o formato à mão.
3. Métodos de leitura não precisam de carteira; métodos de escrita exigem carteira conectada (confirmando cada transação) ou chave privada local (sem confirmação a cada uma), além de moeda nativa para o Gas.

## Passo a passo

### 1. Informe o contrato e a ABI e clique em analisar

No cartão “Contrato e ABI”, preencha o endereço, cole a ABI e clique em `Analisar ABI`. Se der certo, aparece `Métodos de leitura: X · de escrita: Y`; os contratos já analisados ficam na lista “Contratos salvos” do navegador desta máquina, para escolher na próxima vez.

<figure><img src="../../.gitbook/assets/en-tool-call-abi.png" alt=""><figcaption><p>Cole a ABI e a página mostra quantos métodos de leitura e de escrita existem</p></figcaption></figure>

### 2. Escolha o método

O cartão “Escolher método” separa leitura e escrita em dois grupos, e cada botão traz a assinatura completa, como `balanceOf(address)` e `transfer(address,uint256)`.

<figure><img src="../../.gitbook/assets/en-tool-call-methods.png" alt=""><figcaption><p>Métodos de leitura e de escrita em dois grupos</p></figcaption></figure>

### 3. Preencha os parâmetros e leia

Depois de escolher um método de leitura, preencha os parâmetros conforme os campos (arrays separados por vírgula) e clique em `Ler`. O resultado aparece no cartão “Resultado da execução”: `Total de 1 chamada: 1 sucesso · 0 falhas`, e abaixo qual chamada, o status e o valor retornado.

<figure><img src="../../.gitbook/assets/en-tool-call-read.png" alt=""><figcaption><p>Depois de ler balanceOf, a página devolve o valor uint256 bruto</p></figcaption></figure>

O valor retornado é o dado bruto on-chain, sem conversão de decimais: para o saldo de um ERC-20, divida você mesmo por `10^decimals` — no exemplo, o número dividido por 10^18 é a quantidade de tokens.

### 4. Métodos de escrita: defina repetições e intervalo

Ao escolher um método de escrita, aparece o cartão “Modo de chamada”: `Número de chamadas` com 1 é uma chamada única, até o máximo de 50; `Intervalo entre rodadas (ms)` com 0 começa a próxima assim que a anterior termina, e o máximo é 60.000 ms. A assinatura é uma das duas: `Carteira conectada (confirma cada transação)` ou `Chave privada local (sem confirmação a cada uma)`.

<figure><img src="../../.gitbook/assets/en-tool-call-loop.png" alt=""><figcaption><p>Métodos de escrita aceitam repetições, intervalo e forma de assinatura</p></figcaption></figure>

Antes de gravar, clique em `Chamada estática (sem gas)` para rodar uma vez e receber o valor de retorno ou o motivo exato da falha; confirmando, use `Enviar transação` ou `Repetir transação N vezes`. Clicar em `Parar` no meio do loop afeta só as rodadas seguintes: transações já enviadas não voltam atrás.

## Resultado e cuidados

* Cada rodada espera o recibo da anterior antes de enviar a próxima, na mesma ordem da chain; por padrão, uma rodada que falha interrompe tudo — para seguir até o fim, marque “Continuar após falha em uma rodada”.
* O número de chamadas vai até 50, e o intervalo entre rodadas até 60.000 ms; valores fora da faixa são barrados ao clicar no botão.
* A chave privada só assina na memória desta página: não é enviada, não vai para o armazenamento local e some ao atualizar a página. Em loops, use apenas uma carteira temporária criada para essa operação.
* Se o método for `payable`, `Moeda nativa por rodada` vai junto em cada transação, e repetições × valor saem do saldo.
* Métodos de leitura são sempre uma leitura única, sem repetições nem intervalo, e não gastam Gas.

## Perguntas frequentes

### P: Dá para chamar contrato sem código aberto ou sem verificação?

**R:** Dá. A ferramenta trabalha só com a ABI e não exige contrato verificado; se a ABI não corresponder aos métodos reais, a chamada falha.

### P: Por que o resultado da leitura é uma sequência enorme de números?

**R:** É o valor bruto de um `uint256`. Saldos e suprimentos precisam ser convertidos pelos decimais do token (normalmente 18) para virar uma quantidade legível.

### P: As 50 repetições são enviadas ao mesmo tempo?

**R:** Não. Cada rodada espera o recibo da anterior e segue a ordem do nonce; o intervalo controla a espera entre duas rodadas.

### P: A chave privada que eu informo é enviada?

**R:** Não. Ela só assina dentro do navegador, localmente: não é enviada nem gravada em disco e some ao atualizar ou fechar a página. Não use carteiras com valores altos.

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
