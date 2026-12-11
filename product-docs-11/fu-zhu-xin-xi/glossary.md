---
---

# Glossario dei termini

{% hint style="success" %}
**Nota:** gli esempi di questa pagina usano BNB Chain, ma valgono allo stesso modo per tutte le chain compatibili EVM, comprese Base, la mainnet ETH, X Layer, Polygon e le altre L2.

La logica di fondo e il modo di interagire con queste reti sono gli stessi: ti basta sostituire la configurazione di rete e la moneta nativa della chain che usi per leggere con questi criteri i concetti e le definizioni della pagina.
{% endhint %}

### Concetti di base

| Termine                        | Descrizione                                  |
| --------------------------- | ----------------------------------- |
| Transazione (Tx)                      | Operazione che modifica lo stato on-chain (trasferimento o chiamata a contratto).                 |
| **Hash della transazione (Tx Hash)**           | **Identificativo univoco della transazione, serve a controllarne lo stato.**                 |
| Nonce                       | Contatore delle transazioni già inviate da un account; puoi sostituire una transazione non confermata con lo stesso nonce e un gas più alto. |
| Gas / Gas Price / Gas Limit | Costo di esecuzione / prezzo unitario massimo; l'unità più usata è il Gwei.                |
| Unità di BNB                      | 1 BNB = 10^9 Gwei = 10^18 Wei.      |
| Nodo RPC                      | Punto di accesso per interagire con la chain (HTTP/WS).                   |
| Numero di conferme                        | Blocchi aggiunti dopo il tuo: più conferme, più sicurezza.                   |
| EOA / account contratto                  | L'account esterno è controllato da una chiave privata; l'account contratto è controllato dal codice.                |

### Token e standard

| Termine                 | Descrizione                                                |
| ------------------ | ------------------------------------------------- |
| **BEP-20**         | **Standard dei token fungibili su BSC (simile a ERC-20).**                       |
| **BEP-721 / 1155** | **Standard NFT e misti (simili a ERC-721/1155).**                   |
| BEP-2 (Beacon Chain)    | Standard dei token della BNB Beacon Chain (non EVM), incompatibile con BEP-20: serve un bridge per convertirli. |
| WBNB (Wrapped BNB)  | BNB nativo incapsulato come token BEP-20, comodo per interagire con i contratti.                     |
| Decimals (decimali)      | Precisione del token, di solito 18.                                       |
| Mint / Burn        | Emissione / distruzione di token.                                        |
| BEP-95 (burn delle fee)      | Il livello di rete brucia in tempo reale parte del gas, creando il meccanismo deflazionistico di BNB (non riguarda il contratto del token).          |
| Tokenomics         | Progettazione economica del token: aliquote, distribuzione, sblocchi.                                  |

### Transazioni e approvazioni

| Termine                         | Descrizione                          |
| -------------------------- | --------------------------- |
| Approve / Allowance (approvazione e limite) | Permette al contratto di spendere i tuoi token; puoi revocarla in qualsiasi momento con Revoke. |
| Permit (EIP-2612)           | Approvazione tramite firma: risparmi un'approve on-chain.        |
| Slippage (slittamento)               | Variazione di prezzo che accetti di tollerare.                 |
| Sostituzione della transazione (Speed Up/Cancel)      | Sovrascrive una transazione non confermata con gas più alto e lo stesso nonce.   |
| Revert (annullamento)                 | Esecuzione fallita che consuma comunque gas.               |
| Batch/Multicall (chiamata in blocco)      | Esegue più operazioni in un'unica transazione.                  |

### DEX e liquidità (AMM)

| Termine                    | Descrizione                             |
| --------------------- | ------------------------------ |
| AMM                   | Modello di market making automatico (per esempio a prodotto costante), senza order book.         |
| Pool di liquidità (LP Pool)         | Due asset depositati in proporzione, usati per gli scambi.               |
| Token LP                 | Rappresenta la tua quota del pool e il diritto alle fee.               |
| Router/Factory (router e factory) | Ingresso per gli swap e contratto che crea le coppie.                  |
| Multi-Hop (più pool)         | Passa da più pool per ottenere un prezzo migliore.                   |
| Price Impact (impatto sul prezzo)    | Effetto immediato della tua size sul prezzo del pool: più è alto, più l'esecuzione si allontana dal prezzo atteso. |
| Impermanent Loss (IL)              | Perdita potenziale del fare market making rispetto a tenere semplicemente gli asset.                   |

### Sicurezza: da leggere

| Termine                           | Descrizione                                            |
| ---------------------------- | --------------------------------------------- |
| **Frase seed / chiave privata**                   | **La radice delle credenziali sugli asset: mai fare screenshot, incollarla o caricarla.**                        |
| **Rischio delle approvazioni illimitate**                   | **Un'approvazione al massimo può essere sfruttata: meglio approvazioni mirate e Revoke periodici.**              |
| Limiti per transazione e per portafoglio (MaxTx / MaxWallet) | Alcuni token mettono un tetto a ogni singola transazione e al saldo per indirizzo; oltre il limite l'operazione fallisce o non riesci a vendere. Prima di comprare controlla sempre il valore attuale e il tetto. |
| Rug Pull                     | Ritiro della liquidità o emissione e vendita massiccia che fa crollare il prezzo.                                |
| Black list / aliquote / interruttore delle negoziazioni                  | L'amministratore può modificarli: controlla sempre i permessi del contratto.                                |
| Proxy aggiornabile                 | Consente di cambiare il contratto di logica: serve multisig più timelock.                              |
| Indirizzo di contratto falso                        | Fidati solo di fonti autorevoli e annunci ufficiali.                                  |
| MEV / sandwich                      | Vieni attaccato davanti e dietro per uno slippage troppo alto.                                   |
| Airdrop / dusting     | Token sconosciuti inviati in piccole quantità per indurti a interagire o ad approvare: non interagire e non approvare token di origine ignota.             |

{% hint style="info" %}
**Checklist minima:**

* Il contratto è verificato?

* I permessi possono modificare aliquote, black list, pausa o emissione?
* La liquidità (LP) è bloccata?
* Ci sono multisig e timelock?
{% endhint %}

## Connettiti a GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Community Telegram**: [Entra nel gruppo ufficiale](https://t.me/gtokentool)
* **Twitter (X)**: [Segui le novità](https://x.com/gtokentool)
* **Documentazione ufficiale**: [Consulta la documentazione GitBook](https://docs.gtokentool.com/)
* **Codice open source**: [Visita il repository GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorial**: [Iscriviti al canale YouTube](https://www.youtube.com/@GTokenTool)

> **Avviso sui rischi ed esclusione di responsabilità**
>
> GTokenTool si riserva il diritto di modificare, cambiare o annullare questo avviso in qualsiasi momento, a sua esclusiva discrezione e per qualsiasi motivo, senza preavviso.
>
> Le informazioni sopra riportate sono solo di riferimento; GTokenTool non fornisce alcuna raccomandazione o garanzia su asset virtuali, prodotti o promozioni su questa piattaforma. Il prezzo degli asset virtuali è molto volatile e investire o negoziare asset virtuali comporta rischi elevati. **Investi con prudenza.**
