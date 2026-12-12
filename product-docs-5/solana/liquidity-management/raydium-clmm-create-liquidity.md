---
description: Na página unificada de criação de liquidez, escolha Raydium CLMM para liquidez concentrada; taxa de 0.08 SOL por pool.
---

# Adicionar liquidez stablecoin (CLMM) Solana

A ferramenta de **criação de pool de liquidez** do GTokenTool reúne a criação de pools de várias plataformas em uma página só: conecte a carteira, escolha o tipo de pool “**CLMM pool estável**”, informe o par de tokens e as quantidades (ou o preço) e assine para subir on-chain. A entrada oficial é a mesma para todos os tipos, [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), e este guia cobre apenas o fluxo **CLMM pool estável**. A taxa de serviço da plataforma é de **0.08 SOL por pool**, cobrada uma vez na criação. On-chain entram ainda a taxa de criação do pool e o aluguel de contas: a taxa oficial gira em torno de **0.15 SOL** e o recomendado é reservar cerca de **0.25 SOL**. Raydium **CLMM** é liquidez concentrada: você fornece liquidez em torno de uma faixa de preço e pode usar pool de moeda única (só com o token alvo).

## Tutorial em vídeo

{% embed url="https://youtu.be/cGobK9dgxZ4" %}

## Antes de começar

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) conectada à **Solana Mainnet**.
2. **0.08 SOL por pool** reservados para a taxa de serviço, mais o custo on-chain de criação descrito abaixo; deixe também um pouco de SOL para a tarifa de rede.
3. O **token alvo** (SPL fungível ou Token-2022; NFT não pode formar pool) e saldo do token de cotação.
4. A criação oficial do CLMM custa cerca de **0.15 SOL**; o recomendado é reservar algo como **0.25 SOL** no total, mais a taxa de 0.08 da plataforma, conforme a página.
5. Conexão estável (use VPN/acelerador se precisar).

## Passo a passo

### 1. Abra a página e conecte a carteira

Abra a página: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

No canto superior direito, confirme o idioma e a rede **Solana Mainnet** e clique em “Connect” para conectar a carteira que tem os tokens.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-clmm-stable.png" alt="CreatePool CLMM vazio"><figcaption><p>Criação de pool · Raydium CLMM pool estável (taxa: 0.08 SOL por pool)</p></figcaption></figure>

### 2. Escolha o tipo de pool “CLMM pool estável”

Clique em **CLMM pool estável** nas opções de tipo de pool no topo da página. Cada opção corresponde a uma DEX/contrato de pool diferente, e as posições não se misturam.

O CLMM exige **preço inicial** e quantidade depositada, e você precisa entender a faixa de preço: as taxas só continuam entrando enquanto o preço ficar dentro da sua faixa.

### 3. Escolha o par e preencha os parâmetros

* **Preço inicial**: quanto vale 1 token alvo em token de cotação
* **Quantidade depositada**: deposite conforme a página pede; no pool de moeda única, dá para entrar só com o token alvo
* **Faixa de taxa**: escolha entre as opções oferecidas na página

### 4. Confira a taxa, clique em criar e assine

A linha de taxa mostra a taxa de serviço (**0.08 SOL por pool**). Com preço inicial e quantidades conferidos, clique no botão de criar/confirmar e assine na carteira.

{% hint style="warning" %}
Criar o pool já deixa um par negociável no ar. Na primeira vez, use só dinheiro que você aceita perder; se o Token-2022 tiver extensões não suportadas pela plataforma, a página bloqueia antes da assinatura.
{% endhint %}

### 5. Guarde as informações do pool

Depois da criação, salve o **endereço do pool** e a assinatura da transação, confirme que a carteira recebeu os tokens LP ou o NFT da posição e só então pense em adicionar mais liquidez, bloquear ou queimar.

## Resultado e cuidados

* Taxa de serviço de **0.08 SOL** por pool, mais a criação on-chain e a tarifa de rede.
* Criar o pool não bloqueia nada: depois você pode sair com [remover liquidez](remove-liquidity.md). Para provar que a liquidez “não pode ser retirada”, use [queimar liquidez](burn-liquidity.md) ou [criar bloqueio](../lock/create-lock.md).
* Uma posição criada na plataforma A não aparece na entrada da plataforma B.

## Perguntas frequentes

### Q: Quanto custa criar um pool?

**A:** A plataforma cobra uma vez **0.08 SOL por pool**. Somam-se a taxa de criação/aluguel on-chain da DEX escolhida e a tarifa de rede; os detalhes estão em “Antes de começar” e no aviso atual da página.

### Q: Token-2022 é suportado?

**A:** Sim, tanto SPL fungível quanto Token-2022, mas cada plataforma de negociação aceita apenas as extensões da própria lista branca; extensões não suportadas são recusadas antes da criação. NFT (decimais 0, oferta 1) não pode formar pool.

### Q: Preciso criar antes o Market ID da OpenBook?

**A:** No **AMM V4**, o próprio fluxo de criação gera o mercado, sem preencher Market ID. CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca não usam mercado OpenBook.

### Q: Criar o pool trava os tokens para sempre?

**A:** Não. Você recebe LP ou o NFT da posição e depois pode remover a liquidez. Só a queima do LP ou o uso de uma ferramenta de bloqueio impede o resgate.

### Q: O que é um pool de moeda única?

**A:** Nele você entra só com o token alvo, dentro de uma faixa de preço, e o outro lado se forma conforme as negociações. Ocupa menos capital, mas depende de o preço ficar dentro da faixa.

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

