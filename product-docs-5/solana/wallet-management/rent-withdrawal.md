---
description: Feche as contas de token da carteira atual para recuperar o aluguel; a taxa de serviço é 5% do valor recuperado.
---

# Recuperar aluguel Solana

Na Solana, cada conta de token mantém cerca de **0.00204 SOL** travados como aluguel. A ferramenta de **recuperação de aluguel** do GTokenTool varre e fecha contas de token vazias ou que você não usa mais, devolvendo o aluguel para a carteira. Token-2022 é suportado. A página tem dois modos, “carteira atual” e “importar carteiras em lote”; o uso em lote está em [recuperação de aluguel em lote](rent-bulk-withdrawal.md).

A taxa de serviço é de **5% do valor recuperado** (cerca de **0.0001 SOL por conta**). O saldo da carteira precisa ser maior que **0.001 SOL** para a recuperação rodar (é o que paga a tarifa de rede).

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## Antes de começar

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. A carteira precisa ter recebido tokens em algum momento, para existirem contas vazias ou fecháveis.
3. Pelo menos cerca de **0.001 SOL** na carteira para a tarifa de rede.
4. Rede **Solana Mainnet**. As capturas podem mostrar “Connect” sem conexão real; conecte e escolha a mainnet.

## Passo a passo

### 1. Abra a recuperação de aluguel e conecte a carteira

Abra a página: [https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)

Escolha **Solana Mainnet** e clique em “Connect”. A aba aberta por padrão é “carteira atual”.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-top.png" alt="Recuperação de aluguel na carteira atual"><figcaption><p>Fechar contas e recuperar Solana (carteira atual)</p></figcaption></figure>

### 2. Leia o aviso de segurança e filtre as contas

Abra primeiro “aviso de segurança, leia antes”:

1. Recuperar conta vazia normalmente não tem efeito colateral; pode resgatar o aluguel sem medo.
2. Recuperar conta **não vazia** queima os tokens ou NFTs antes de fechar a conta, então confirme que não há mais valor ali.
3. O valor recuperado vem do fechamento da própria conta e não depende da quantidade de tokens dentro dela (1 ou 100 mil, o aluguel é o mesmo).
4. O valor estimado pode variar um pouco em relação ao real; vale o que a transação executar.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-safety-notice.png" alt="Aviso de segurança"><figcaption><p>Janela com o aviso de segurança</p></figcaption></figure>

Use o filtro “todas / contas vazias” e depois “selecionar tudo” ou marque item por item. Ative “recuperar contas vazias” para incluir também as vazias.

### 3. Confirme e assine a recuperação

Depois de conferir “recuperação estimada” e o número de contas a fechar, dispare a recuperação pelo botão da página e confirme na carteira. A linha de taxa mostra que o serviço desta operação é de 5%.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-list.png" alt="Lista de tokens e recuperação de contas vazias"><figcaption><p>Lista de tokens e o botão “recuperar contas vazias”</p></figcaption></figure>

{% hint style="danger" %}
Uma conta não vazia, depois da queima, não volta atrás. Confira de novo se a lista não tem token ou NFT com valor.
{% endhint %}

### 4. Quando precisar de várias chaves privadas

Mude para a aba “importar carteiras em lote” (a URL passa a `rentRecovery?mode=batch`); o fluxo está no tutorial em lote. Também dá para entrar pela [página em lote](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery), que abre o modo lote da mesma tela.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-batch-mode.png" alt="Aba de importação de carteiras em lote"><figcaption><p>O modo “importar carteiras em lote” da mesma página</p></figcaption></figure>

## Resultado e cuidados

* A página indica sucesso e o SOL da carteira aumenta; confira a transação no [Solscan](https://solscan.io).
* Cada conta fechada devolve cerca de **0.00204 SOL**, dos quais 5% são taxa de serviço.
* Regras para USDC e outros tokens são as que o modo lote informa; no modo “carteira atual”, valem as contas listadas.

## Perguntas frequentes

### Q: O que é o aluguel de conta na Solana?

**A:** Cada conta de token precisa manter certo valor em SOL travado para existir; ao fechar a conta, esse aluguel volta para você.

### Q: Qual a diferença entre conta vazia e conta com saldo?

**A:** Conta vazia tem saldo zero: basta fechar para resgatar o aluguel. Conta com saldo queima o conteúdo antes de fechar, e isso não tem volta.

### Q: Por que aparece saldo insuficiente?

**A:** A carteira precisa de mais de cerca de 0.001 SOL para pagar a tarifa de rede. Transfira um pouco de SOL e tente de novo.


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
