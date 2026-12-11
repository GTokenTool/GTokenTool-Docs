---
description: "Mover de uma vez a moeda nativa e os tokens de várias carteiras antigas para um endereço novo: primeiro os tokens, a moeda nativa por último."
---

# Migrar ativos da carteira

A migração move os tokens e a moeda nativa das carteiras antigas para um endereço novo: primeiro a varredura de ativos, depois a conferência da lista e, por fim, a confirmação das transferências. A moeda nativa vai por último, deixando Gas suficiente.

## Antes de começar

1. A página das ferramentas de carteira EVM: [https://www.gtokentool.com/wallet/migrate?chainId=56](https://www.gtokentool.com/wallet/migrate?chainId=56).
2. As chaves privadas das carteiras de origem, uma por linha — dá para migrar várias carteiras antigas de uma vez.
3. O endereço de destino: todos os ativos das carteiras de origem vão para lá.
4. Se a carteira de origem só tiver tokens, sem moeda nativa, tenha uma carteira que pague o Gas no lugar.
5. Taxa de serviço: 0,0001 BNB por token, mais o Gas on-chain.

## Passo a passo

### 1. Informe as chaves privadas de origem e o endereço de destino

Preencha “Chave privada da carteira de origem” com uma chave por linha e “Endereço de destino” com a carteira nova. Endereços copiados da página de saque da Binance, sem `0x`, também podem ser colados.

<figure><img src="../../.gitbook/assets/en-wallet-migrate-form.png" alt=""><figcaption><p>Informe as chaves privadas de origem e o endereço de destino</p></figcaption></figure>

### 2. Ative o pagamento de Gas por terceiro, se precisar

Se a carteira de origem só tem tokens e não tem moeda nativa para o Gas, ative “Carteira pagadora adianta o Gas”. A carteira pagadora só adianta para a origem o tanto exato de moeda nativa necessário; a origem assina as próprias transações, e a chave privada não é entregue a quem paga.

### 3. Defina as condições de varredura e varra

* **Só migrar valor ≥ (U)**: 0 significa migrar tudo; tokens sem cotação não entram no filtro.
* **Quanto deixar de BNB na carteira de origem**: 0 significa não deixar nada; se quiser troco, preencha.
* **Contratos de token adicionais**: para tokens que a varredura não encontrou, cole o endereço do contrato para incluí-los.
* **Incluir tokens de alto risco**: por padrão, tokens de airdrop sem valor e honeypots ficam de fora; ative para migrar tudo junto.

Clique em “Varrer ativos” e a página lista tokens, saldos, decimais e taxa de serviço.

<figure><img src="../../.gitbook/assets/en-wallet-migrate-scan.png" alt=""><figcaption><p>Depois da varredura, confira a lista de ativos</p></figcaption></figure>

### 4. Confira a lista e migre

Confirme item por item o que vai ser migrado; tokens de alto risco ficam de fora por padrão, marque de volta só se tiver certeza. Depois de confirmar, assine conforme a página pede: primeiro os tokens, a moeda nativa por último.

## Resultado e cuidados

* Cada ativo é uma transação, e a taxa é cobrada por quantidade de tokens; a moeda nativa vai por último, para que todas as anteriores consigam pagar o Gas.
* A varredura lista os tokens com que o endereço já teve contato, e a lista é conferida item por item on-chain; o que faltar pode ser incluído manualmente pelo endereço do contrato.
* A chave privada só assina no navegador, localmente, e não é enviada; use carteiras dedicadas à migração e troque depois de terminar.
* Tokens de alto risco não são migrados por padrão; na dúvida, teste com um valor pequeno.

## Perguntas frequentes

### P: Como os ativos são descobertos?

**R:** Um serviço de indexação devolve os tokens com que o endereço já teve contato, e a lista é conferida item por item on-chain; o que faltar pode ser incluído colando o endereço do contrato.

### P: Posso escolher quais tokens migrar?

**R:** Pode, cada linha tem a sua caixa de seleção; tokens de alto risco ficam de fora por padrão e voltam se você marcar.

### P: É uma transação ou várias?

**R:** Uma por ativo, com taxa cobrada por quantidade de tokens; a moeda nativa vai por último.

### P: E se a carteira de origem não tiver BNB para o Gas?

**R:** Ative “Carteira pagadora adianta o Gas” e use uma carteira com saldo para adiantar à origem a quantidade exata de moeda nativa necessária.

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
