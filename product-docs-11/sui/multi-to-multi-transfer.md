---
description: "Trasferimento molti-a-molti su Sui: portafogli di invio e indirizzi di ricezione si combinano liberamente."
---

# Trasferimento molti-a-molti Sui

La modalità "molti-a-molti" della distribuzione in blocco di GTokenTool combina **più portafogli di invio e più indirizzi di ricezione in modo libero**: puoi usare un importo unico, impostare un importo per ogni destinatario oppure far svuotare a ogni portafoglio l'intero saldo disponibile. È pensata per chi gestisce più gruppi di portafogli e indirizzi nello stesso momento.

La commissione di servizio è quella mostrata in pagina, il gas di rete è a parte.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Installa Sui Wallet (oggi si chiama Slush): [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Le chiavi private dei portafogli di invio (una per riga, solo chiavi private Sui Ed25519).
3. La lista degli indirizzi di ricezione (uno per riga, i duplicati vengono rimossi automaticamente).
4. Un po' di SUI su ogni portafoglio di invio per il gas.

## Procedura

### 1. Apri la pagina molti-a-molti

Trasferimento molti-a-molti: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)

In alto a destra controlla che la rete sia "Mainnet"; puoi anche arrivare qui dal pannello "Questo modulo". La pagina procede in tre passi: "Prepara → Conferma → Invia in blocco".

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Collegamento del portafoglio in alto a destra"><figcaption><p>In alto a destra controlla la Mainnet e clicca "Collega portafoglio"</p></figcaption></figure>

### 2. Scegli token e modalità di importo

* **Token**: SUI oppure il token specifico da inviare;
* **Modalità di importo**:
  * **Importo fisso**: ogni destinatario riceve la stessa quantità;
  * **Importo personalizzato**: imposti un importo per singolo destinatario;
  * **Usa tutto il saldo**: il portafoglio di invio trasferisce l'intero saldo disponibile.

### 3. Inserisci portafogli di invio e indirizzi di ricezione

* **Portafogli di invio (chiavi private)**: una chiave per riga oppure un file; sono accettate solo chiavi private Sui Ed25519;
* **Indirizzi di ricezione**: uno per riga oppure un file; i duplicati vengono rimossi automaticamente.

<figure><img src="../.gitbook/assets/en-sui3-multisender-setup.png" alt="Impostazioni molti-a-molti"><figcaption><p>Modalità di importo, portafogli di invio e indirizzi di ricezione</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-multisender-amounts.png" alt="Quantità e invio"><figcaption><p>Quantità per destinatario, controllo saldi e mappa invio-ricezione</p></figcaption></figure>

### 4. Imposta la quantità per destinatario

In "Quantità per ogni indirizzo di ricezione" scrivi quanto ogni portafoglio di invio manda a ciascun destinatario (nella modalità a importo fisso).

### 5. Controlla i saldi e invia

Clicca "Controlla saldi" per verificare saldi dei portafogli di invio e dettaglio dei movimenti, poi passa a "Conferma → Invia in blocco" e conferma ogni transazione nel portafoglio.

## Risultato e cose da sapere

* A invio completato puoi verificare ogni operazione su Suiscan; la pagina mostra la mappa invio-ricezione e i risultati.
* Le chiavi private servono solo alla firma locale in questo browser e non vengono caricate: esportale e mettile al sicuro prima di iniziare.
* Se un portafoglio di invio non ha abbastanza SUI per il gas, la sua transazione può fallire: ricarica e riprova.
* Commissione e modalità di raggruppamento sono quelle mostrate in pagina, il gas di rete è a parte.

## Domande frequenti

### D: Il numero di portafogli di invio e di indirizzi deve coincidere?

**R:** No. Le due liste si combinano liberamente e il rapporto di invio dipende dalla modalità di importo e dalla "Quantità per ogni indirizzo di ricezione".

### D: Quali formati di chiave privata sono supportati?

**R:** Solo chiavi private Sui Ed25519 (una per riga): le esporti dal portafoglio e le incolli oppure le carichi da file.

### D: Gli indirizzi possono essere duplicati?

**R:** I duplicati vengono rimossi automaticamente, non devi sistemarli a mano.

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
