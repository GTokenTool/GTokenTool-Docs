---
description: >-
  Envio em lote na Solana: assine uma vez para enviar SOL ou tokens SPL para
  vários endereços.
icon: list
---

# Tutorial de envio em lote na Solana

A ferramenta de envio em lote do GTokenTool envia SOL ou tokens SPL a partir de **uma carteira** para muitos endereços: indique o token, cole ou carregue destinatários e quantias, confirme e assine por lotes. Útil para airdrops, recompensas e funding multi-carteira.

Taxa da plataforma: **0.004 SOL por transação**. SOL até **19** endereços/tx; SPL até **8**. Listas maiores dividem-se em várias transações e precisam de várias assinaturas.

## Tutorial em vídeo

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Preparativos

1. Uma carteira Solana ([Guia de instalação da carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. O SOL ou tokens SPL a enviar e a lista de endereços de destino.
3. Deixe SOL suficiente: além da taxa de serviço, cubra as taxas de rede; endereços novos a receber SOL precisam de cerca de **0.001 SOL** de rent.
4. Escolha a rede **Mainnet (Main)**. Capturas de demo podem mostrar 「Connect」 sem ligação real — ligue a carteira e use mainnet.

## Passos

### 1. Abra o envio em lote e ligue a carteira

Abra: [https://sol.gtokentool.com/pt/batchTool/batchTransfer](https://sol.gtokentool.com/pt/batchTool/batchTransfer)

No canto superior direito escolha **Solana Mainnet** e clique em 「Connect」. Depois de ligar, o painel de confirmação mostra saldos.

<figure><img src="../../.gitbook/assets/01-batch-transfer-form.png" alt="Formulário de envio em lote (ativo / destinatários / confirmação)"><figcaption><p>Formulário de envio em lote (ativo / destinatários / confirmação)</p></figcaption></figure>

### 2. Escolha o ativo a enviar

Em 「Transferir ativo」, cole o endereço Mint do token; **Deixe em branco para enviar SOL**. Após preencher, vê o saldo. Suporta tokens SPL Token-2022 com fee.

Um endereço novo que recebe SOL pela primeira vez precisa de \~**0.001 SOL** de rent; ao enviar SOL para um endereço novo, use mais de **0.002 SOL**.

### 3. Introduza endereços e quantias

No editor 「Destinatário」, uma linha por destinatário:

```
endereço,quantidade
```

Também pode colar só endereços e clicar em 「Preencher valor automaticamente」.

* **Carregar ficheiro**: importar endereços ou listas `endereço,quantidade`
* **Limpar**: limpar o editor
* **+ Endereço aleatório**: gerar endereços aleatórios de exemplo (substitua por reais antes de enviar)

Há deduplicação e mostra 「Total de carteiras」. O painel 「Confirmar」 resume total, saldo e número de endereços.

### 4. Preencher quantias automaticamente (opcional)

Clique em 「Preencher valor automaticamente」 e escolha:

* **Mesmo valor para todos**: a mesma quantia para todos
* **Aleatório dentro do intervalo**: quantia aleatória entre mín./máx. por endereço

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-modal.png" alt="Preenchimento automático: mesma quantia"><figcaption><p>Preenchimento automático: mesma quantia</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-random-range.png" alt="Preenchimento automático: aleatório no intervalo"><figcaption><p>Preenchimento automático: aleatório no intervalo</p></figcaption></figure>

### 5. Reveja e envie

Confirme o resumo à direita e clique no botão de envio junto a 「Connect」. Aprove cada lote na carteira.

* SOL: até 19 endereços por transação
* SPL: até 8 endereços por transação

Se ultrapassar o limite, assine várias vezes. No fim, a página mostra o resultado.

{% hint style="info" %}
Chaves privadas e assinaturas ficam no browser; a plataforma não guarda a sua chave privada. Se preferir, use uma carteira nova com pouco saldo.
{% endhint %}

## Resultados e notas

* Sucesso na página e registo no [Solscan](https://solscan.io) (hash ou destinatário) confirmam que o lote está on-chain.
* Taxas e limites seguem o rodapé (atualmente 0.004 SOL/tx; SOL 19, SPL 8).
* Novos destinatários de SOL pagam rent; montantes muito pequenos podem deixar o endereço quase inutilizável.

## Perguntas frequentes

### Q: Cada endereço pode receber uma quantia diferente?

**A:** Sim. Use `endereço,quantidade` por linha ou 「Aleatório dentro do intervalo」.

### Q: Como importo destinatários?

**A:** Cole manualmente ou carregue um ficheiro. Listas só de endereços e `endereço,quantidade` são aceites.

### Q: Endereço e saldo corretos — porque falhou?

**A:** Muitas vezes nó/rede. Mude de RPC, atualize e tente de novo; confirme SOL para taxa de serviço e rede.

## Ligue-se ao GTokenTool

* **Telegram**: [Entrar no grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [Seguir novidades](https://x.com/gtokentool)
* **Docs**: [Abrir documentação GitBook](https://docs.gtokentool.com/)
* **GitHub**: [Repositório GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [Subscrever no YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de risco e isenção**
>
> A GTokenTool pode modificar, alterar ou cancelar este aviso a qualquer momento sem aviso prévio.
>
> A informação é apenas de referência. A GTokenTool não recomenda nem garante qualquer ativo virtual, produto ou promoção. Os preços são muito voláteis e o risco é elevado. **Invista com cuidado.**
