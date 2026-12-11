---
description: Informe a reserva total desejada e o contrato completa só a diferença, recolocando o pool V2 no ponto certo.
---

# Reparar liquidez: levar um pool V2 à reserva desejada

No reparo de liquidez você não informa “quanto adicionar”, e sim “quanto o pool deve ter no final”. O contrato lê as reservas on-chain, completa apenas a diferença entre o alvo e o valor atual e cunha o LP extra para a carteira conectada; se o alvo for menor que a reserva atual, a transação reverte.

## Antes de começar

1. Abra a ferramenta de reparo de liquidez: [https://www.gtokentool.com/tool/liquidity?chainId=56](https://www.gtokentool.com/tool/liquidity?chainId=56) e, na barra do topo, escolha a rede do pool.
2. Tenha o endereço do token e confirme a factory do pool e a moeda do outro lado: em `Factory V2` há PancakeSwap V2 e FistSwap; em `Moeda` há BNB (nativa), USDT, USD1, BUSD, U, DOGE e FIST.
3. Na carteira, tenha **as duas moedas** do par (a parte da diferença) e Gas; o lado da moeda nativa é pago via `msg.value`, e o lado do token recebe aprovação automática antes da transação, no valor exato desta diferença.

## Passo a passo

### 1. Escolha factory e moeda e informe o token e a reserva alvo

Escolha `Factory V2` e `Moeda (outro lado do pool)` e, em “Endereço do token (ERC-20)”, informe o endereço da outra moeda do pool. Ao preencher, aparecem abaixo do campo nome, símbolo e decimais do token — se o endereço estiver errado, dá para ver na hora.

Os dois campos `Reserva alvo` recebem o **total final** do pool, não o quanto será adicionado agora; o “Atual …” abaixo dos campos é a reserva que está on-chain. Depois de preencher, clique em `Ler pool e calcular diferença` — é preciso clicar de novo para o “Detalhamento do cálculo” abaixo ser atualizado com o novo alvo.

<figure><img src="../../.gitbook/assets/en-tool-fix-form.png" alt=""><figcaption><p>Escolha factory e moeda e informe a reserva alvo total</p></figcaption></figure>

### 2. Confira o detalhamento do cálculo

O “Detalhamento do cálculo” fixa a diferença: endereço do par, reserva atual, reserva alvo, quanto falta completar, LP estimado e preço (que não muda quando a proporção alvo é praticamente igual à atual). A diferença vem do `calculateTokenAmount` on-chain, e a página também calcula localmente para comparar; se os dois não baterem, ela avisa para conferir antes de continuar, e não seguir.

<figure><img src="../../.gitbook/assets/en-tool-fix-calc.png" alt=""><figcaption><p>Reserva atual, reserva alvo e o que falta completar, de uma vez</p></figcaption></figure>

### 3. Execute o reparo de liquidez

O cartão “Executar” lista primeiro os saldos dos dois lados, e a linha sem saldo suficiente fica em vermelho. Clique em `Executar reparo de liquidez` e o processo vai por etapas: no passo 1 o token é aprovado para o contrato de reparo, no passo 2 a moeda é aprovada se ela também for token, e por fim a transação de reparo é enviada. O lado da moeda nativa é pago via `msg.value` e não precisa de aprovação.

<figure><img src="../../.gitbook/assets/en-tool-fix-exec.png" alt=""><figcaption><p>Saldo insuficiente fica em vermelho, para não falhar só depois do clique</p></figcaption></figure>

## Resultado e cuidados

* Quando o reparo passa, a página mostra “Reparo concluído” e o hash da transação e relê o pool sozinha; conferindo a “Reserva atual”, ela já é o novo alvo.
* O `LP estimado` é uma estimativa; a quantidade real sofre o desconto da taxa, então vale o recibo da transação e o saldo de LP.
* O alvo tem de ser maior que a reserva atual, senão o contrato reverte; para apenas conferir o pool, leia sem preencher o alvo — nesse caso nenhuma diferença é calculada.
* A proporção dos dois lados precisa seguir o mesmo preço; proporção torta é o mesmo que mover o preço com as próprias mãos.
* Em rede sem o contrato de reparo implantado, a página avisa “Esta rede não tem o contrato de reparo de liquidez implantado”; troque para uma rede suportada.

## Perguntas frequentes

### P: A reserva alvo é o quanto vou adicionar?

**R:** Não. É o total que o pool terá depois do reparo; a página calcula sozinha a diferença entre o alvo e o atual.

### P: O reparo muda o preço do pool?

**R:** Completando os dois lados na mesma proporção, o preço praticamente não muda; se a proporção alvo não bater com o preço de mercado, você está movendo o preço de propósito.

### P: Preciso retirar a liquidez e adicionar de novo?

**R:** Não. O contrato completa só a diferença e cunha o LP correspondente direto para você, o que economiza os dois passos de retirar e recriar.

### P: Por que o botão está cinza?

**R:** Ele fica indisponível quando o pool não foi lido, quando a diferença não foi calculada ou quando a reserva alvo é menor que a atual. Ajuste o alvo e clique de novo em `Ler pool e calcular diferença`.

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
