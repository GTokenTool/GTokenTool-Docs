---
description: >-
  Trasferimento batch su Solana: una sola firma per inviare SOL o token SPL a
  più indirizzi.
icon: list
---

# Tutorial di trasferimento batch su Solana

Lo strumento di trasferimento batch di GTokenTool invia SOL o token SPL da **un wallet** a molti indirizzi: inserisci il token, incolla o carica destinatari e importi, conferma e firma a lotti. Utile per airdrop, reward e funding multi-wallet.

Commissioni piattaforma: **0,004 SOL per transazione**. SOL fino a **19** indirizzi/tx; SPL fino a **8**. Liste lunghe si dividono in più transazioni e richiedono più firme.

## Tutorial video

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Prerequisiti

1. Un wallet Solana ([Guida all'installazione del wallet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. I SOL o token SPL da inviare e l’elenco degli indirizzi destinatari.
3. Lascia abbastanza SOL: fee di servizio e di rete; i nuovi indirizzi che ricevono SOL richiedono circa **0,001 SOL** di rent.
4. Seleziona la rete **Mainnet (Main)**. Gli screenshot demo possono mostrare 「Connect」 senza connessione reale — collega il wallet e usa mainnet.

## Passaggi

### 1. Apri il trasferimento batch e collega il wallet

Apri: [https://sol.gtokentool.com/it/batchTool/batchTransfer](https://sol.gtokentool.com/it/batchTool/batchTransfer)

In alto a destra scegli **Solana Mainnet**, poi 「Connect」. Dopo la connessione il pannello di conferma mostra i saldi.

<figure><img src="../../.gitbook/assets/01-batch-transfer-form.png" alt="Modulo trasferimento batch (asset / destinatari / conferma)"><figcaption><p>Modulo trasferimento batch (asset / destinatari / conferma)</p></figcaption></figure>

### 2. Scegli l’asset da inviare

In 「Trasferisci asset」 incolla l’indirizzo Mint; **Lascia vuoto per inviare SOL**. Dopo l’inserimento compare il saldo. Supportati i token fee SPL Token-2022.

Un nuovo indirizzo al primo ricevimento di SOL richiede \~**0,001 SOL** di rent; verso un nuovo indirizzo conviene > **0,002 SOL**.

### 3. Inserisci indirizzi e importi

Nell’editor 「Destinatario」, una riga per destinatario:

```
indirizzo,importo
```

Puoi anche incollare solo indirizzi e cliccare 「Compila automaticamente l'importo」.

* **Carica file**: importa indirizzi o elenchi `indirizzo,importo`
* **Cancella**: svuota l’editor
* **+ Indirizzo casuale**: genera indirizzi casuali di esempio (sostituiscili prima dell’invio reale)

Vengono deduplicati e compare 「Wallet totali」. Il pannello 「Conferma」 riepiloga totale, saldo e numero di indirizzi.

### 4. Compila automaticamente gli importi (opzionale)

Clicca 「Compila automaticamente l'importo」 e scegli:

* **Stesso importo per tutti**: stesso importo per tutti gli indirizzi
* **Casuale nell'intervallo**: importo casuale tra min e max per ogni indirizzo

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-modal.png" alt="Compilazione automatica: stesso importo"><figcaption><p>Compilazione automatica: stesso importo</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-random-range.png" alt="Compilazione automatica: casuale nell’intervallo"><figcaption><p>Compilazione automatica: casuale nell’intervallo</p></figcaption></figure>

### 5. Controlla e invia

Verifica il riepilogo a destra e clicca il pulsante di invio accanto a 「Connect」. Approva ogni lotto nel wallet.

* SOL: fino a 19 indirizzi per transazione
* SPL: fino a 8 indirizzi per transazione

Oltre il limite firma più volte. Al termine la pagina mostra il risultato.

{% hint style="info" %}
Chiavi private e firme restano nel browser; la piattaforma non memorizza la tua chiave privata. Se preferisci, usa un wallet nuovo con poco saldo.
{% endhint %}

## Risultati e note

* Successo in pagina e record su [Solscan](https://solscan.io) (hash o destinatario) = lotto on-chain.
* Fee e limiti secondo il footer (ora 0,004 SOL/tx; SOL 19, SPL 8).
* I nuovi destinatari SOL pagano rent; importi troppo piccoli possono rendere l’indirizzo quasi inutilizzabile.

## FAQ

### Q: Ogni indirizzo può ricevere un importo diverso?

**A:** Sì. Usa `indirizzo,importo` per riga oppure 「Casuale nell'intervallo」.

### Q: Come importo i destinatari?

**A:** Incolla manualmente o carica un file. Supportati elenchi di soli indirizzi e `indirizzo,importo`.

### Q: Indirizzo e saldo corretti — perché fallisce?

**A:** Spesso nodo/rete. Cambia RPC, aggiorna e riprova; verifica SOL per fee di servizio e di rete.

## Collegati a GTokenTool

* **Telegram**: [Unisciti al gruppo ufficiale](https://t.me/gtokentool)
* **Twitter (X)**: [Segui gli aggiornamenti](https://x.com/gtokentool)
* **Docs**: [Documentazione GitBook](https://docs.gtokentool.com/)
* **GitHub**: [Repo GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [Iscriviti su YouTube](https://www.youtube.com/@GTokenTool)

> **Avviso sui rischi e disclaimer**
>
> GTokenTool può modificare, cambiare o annullare questo avviso in qualsiasi momento senza preavviso.
>
> Informazioni solo di riferimento. GTokenTool non raccomanda né garantisce alcun asset virtuale, prodotto o promozione. I prezzi sono molto volatili e il rischio è elevato. **Investi con cautela.**
