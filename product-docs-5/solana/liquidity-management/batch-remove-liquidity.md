---
description: Remova em lote as posições de LP da PumpSwap da carteira; taxa de 0.001 SOL por posição selecionada.
---

# Remover liquidez em lote

A ferramenta de **remoção de liquidez em lote** do GTokenTool varre as posições de LP da **PumpSwap** na carteira conectada e permite retirar várias de uma vez. A parte bloqueada não entra na remoção em lote: ela precisa ser tratada na gestão de bloqueios depois do vencimento.

A taxa de serviço da plataforma é de **0.001 SOL por posição selecionada** (resumo da página: `taxa de serviço 0.001 SOL × N`). A tarifa de rede é cobrada à parte.

## Antes de começar

1. A carteira com LP da PumpSwap ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), na rede **Solana Mainnet**.
2. `0.001 SOL × número de posições` reservados, mais a tarifa de rede.
3. Se for retirar um único pool que não é PumpSwap, use [remover liquidez](remove-liquidity.md).

## Passo a passo

### 1. Abra a página e conecte a carteira

Abra a página: [https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="Remoção de liquidez em lote vazia"><figcaption><p>Remoção em lote (posições 0 / taxa 0.001 SOL × 0)</p></figcaption></figure>

### 2. Veja o resumo e a lista de posições

Depois de conectar, a página lista as posições PumpSwap com saldo de LP maior que zero e separa o que está disponível, parcialmente bloqueado e totalmente bloqueado. LP bloqueado não entra na remoção em lote.

### 3. Marque as posições a remover

Cada posição é marcada individualmente. A página em lote retira **todo** o LP das posições marcadas, sem opção parcial; para retirar parte, use a página de remoção por pool.

### 4. Confirme o resumo e assine

Confira “selecionados” e “taxa de serviço 0.001 SOL × N”, clique na ação e confirme na carteira. Cada pool costuma ser uma transação separada, então a carteira pode pedir assinaturas em sequência.

## Resultado e cuidados

* O SOL e os tokens removidos voltam para a carteira atual.
* LP bloqueado precisa ser resgatado ou tratado em [gestão de bloqueios](https://sol.gtokentool.com/zh-CN/locks/managementLock) depois do vencimento.

## Perguntas frequentes

### Q: Posso selecionar só algumas posições?

**A:** Sim, basta marcar as caixas desejadas.

### Q: Por que aparecem várias transações?

**A:** Cada pool sobe para a rede separadamente; a página envia uma por vez.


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
