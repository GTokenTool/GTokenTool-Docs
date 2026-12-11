---
description: No modo “importar carteiras em lote” da página de recuperação de aluguel, feche contas em lote e resgate o aluguel; taxa de 5%.
---

# Recuperar aluguel em lote Solana

A recuperação em lote e a recuperação na “carteira atual” são **a mesma ferramenta**, em abas diferentes. A entrada em lote leva a:

[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)

(`/walletManagement/batchRentRecovery` também redireciona para esse endereço.)

Nesse modo você importa as chaves privadas de várias carteiras e varre e fecha as contas ociosas de uma vez. A taxa de serviço continua sendo **5% do valor recuperado**. A página avisa: cada endereço consome cerca de **0.00001 GAS** e o saldo precisa passar de **0.001 SOL** para recuperar; **o recomendado é usar uma carteira pagadora**, que cobre o GAS por todos. **USDC não é recuperado.**

## Tutorial em vídeo

{% embed url="https://youtu.be/gRyFP1W362k" %}

## Antes de começar

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) para conectar e, se quiser, pagar o Gas.
2. A lista de chaves privadas das carteiras a recuperar (uma por linha) ou um arquivo para importar.
3. A carteira pagadora, ou cada carteira a recuperar, com SOL suficiente (o pagamento por terceiro é o recomendado).
4. Rede **Solana Mainnet**. As capturas podem não ter conexão real; escolha a mainnet na prática.

## Passo a passo

### 1. Abra o modo em lote

Abra: [https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)

Confirme que você caiu na aba “importar carteiras em lote”: o título continua “fechar contas e recuperar Solana” e o subtítulo fala em fechar contas ociosas em lote e resgatar o aluguel.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-top.png" alt="Formulário de recuperação de aluguel em lote"><figcaption><p>Importar carteiras em lote: taxa, importação e fechamento de todas as contas</p></figcaption></figure>

Também dá para chegar aqui trocando de aba na página de [recuperação de aluguel](rent-withdrawal.md).

### 2. Importe as carteiras

Clique em “Importar carteira” e escolha “assistente de carteiras local” ou “importação manual”. Na manual, cole uma chave privada por linha ou envie um arquivo; o sistema remove duplicadas. Você pode marcar “salvar também no assistente de carteiras local”.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-import-modal.png" alt="Pop-up de importação em lote"><figcaption><p>Pop-up de importação (uma chave privada por linha)</p></figcaption></figure>

{% hint style="warning" %}
A chave privada só assina localmente. Depois de usar funções que envolvem chave privada, troque de carteira; não deixe a segurança de lado por preguiça.
{% endhint %}

Depois da importação, a tela mostra endereço, total de contas, contas vazias, SOL a resgatar, status e saldo. Clique em “Atualizar carteiras” para varrer de novo.

### 3. Escolha o escopo do fechamento

Por padrão, só contas vazias são tratadas. Ao ativar “fechar todas as contas”, todas as contas encontradas são fechadas — **contas com saldo têm os tokens queimados antes**, ou seja, não é só o que está vazio. Confirme que não há valor ali antes de ativar.

### 4. Gas pago por terceiro e endereço de recebimento (recomendado)

Ative “Gas pago por terceiro (recomendado)” para que uma carteira com saldo folgado pague o GAS de cada endereço.

Em “Endereço de recebimento” você manda o SOL recuperado para um endereço específico; se deixar em branco, ele volta para a conta correspondente. Também dá para escolher “carteira atual”.

### 5. Confirme a recuperação

Confira o resumo (total de contas, SOL a resgatar, quantidade selecionada) e clique em “Recuperar”; depois assine. Terminada a operação, clique em “Atualizar carteiras” para ver o status.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-list.png" alt="Lista de carteiras em lote"><figcaption><p>Lista de carteiras: endereço, contas, SOL a resgatar e status</p></figcaption></figure>

{% hint style="danger" %}
1. Fechar conta com saldo destrói tokens/NFT, sem possibilidade de desfazer.
2. O valor recuperado não depende da quantidade de tokens: vem do aluguel devolvido ao fechar a conta.
3. A estimativa pode diferir um pouco do valor real.
4. Cada endereço consome cerca de 0.00001 GAS e o saldo precisa passar de 0.001 SOL; o pagamento por terceiro é o recomendado.
5. USDC não é recuperado.
{% endhint %}

## Resultado e cuidados

* O status muda e o SOL chega (na conta original ou no endereço escolhido); confira no [Solscan](https://solscan.io).
* Taxa de serviço de 5%; vale o que a linha “Taxa” da página mostrar.
* Usa a mesma lógica de fechamento de contas do modo “carteira atual”, com a diferença de aceitar várias chaves privadas.

## Perguntas frequentes

### Q: Posso receber todo o aluguel em um único endereço?

**A:** Pode. Basta preencher “endereço de recebimento”; se deixar vazio, cada valor volta para a conta de origem.

### Q: Dá para recuperar de carteiras importadas sem SOL?

**A:** Sim, se você ativar o Gas pago por terceiro e a carteira pagadora cobrir a tarifa de rede. Garanta que essa carteira tenha saldo suficiente.

### Q: Qual a diferença em relação à recuperação na “carteira atual”?

**A:** São duas abas da mesma página. A “carteira atual” trabalha com a carteira conectada; o modo lote aceita várias chaves privadas de uma vez.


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
