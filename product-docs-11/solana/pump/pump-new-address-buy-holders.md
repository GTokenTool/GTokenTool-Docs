---
description: Stesso strumento di acquisto con nuovi indirizzi; con "Ricompria sul portafoglio principale" spento i token restano sui nuovi indirizzi e aumentano i possessori.
---

# Comprare con nuovi indirizzi su Pump (↑Holders)

Questa pagina spiega come usare lo strumento con "Ricompria sul portafoglio principale" **spento**: i token acquistati restano sui nuovi indirizzi, così aumentano l'attività di scambio e gli acquisti da indirizzi distinti, oltre al numero di possessori. Per l'uso con la raccolta attiva (default ON) vedi "Comprare con nuovi indirizzi su Pump (↑Makers)". Puoi aprire [Acquisto con nuovi indirizzi](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers). In fondo alla pagina la commissione indicata è **0.001 SOL**; la guida parla di **0.001 SOL per nuovo portafoglio**.

## Preparativi

1. Un computer o uno smartphone con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. La chiave privata del portafoglio di finanziamento (solo nella pagina ufficiale).
3. L'indirizzo del contratto del token da comprare.
4. Il portafoglio di finanziamento deve coprire margine di ricarica, importi d'acquisto, mancia, commissione di servizio e commissioni di rete; con la raccolta spenta il sistema riserva anche un po' di SOL sui nuovi indirizzi.
5. **Costi**: **0.001 SOL**; guida "0.001 SOL per nuovo portafoglio". Fasce di mancia **0.0001 / 0.0003 / 0.0008** SOL.

## Procedura

### 1. Apri l'acquisto con nuovi indirizzi

Apri: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

Il titolo della pagina è "Acquisto con nuovi indirizzi". Basta spegnere "Ricompria sul portafoglio principale" per entrare nella situazione descritta qui.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="Pagina Acquisto con nuovi indirizzi (raccolta spenta)"><figcaption><p>Qui "Ricompria sul portafoglio principale" è spento: i token resteranno sui nuovi indirizzi</p></figcaption></figure>

### 2. Scegli token e DEX

In "01 Token da comprare" inserisci l'indirizzo del token; il DEX predefinito è **Pump**. Questi controlli non cambiano con l'interruttore della raccolta.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="Token da comprare e DEX"><figcaption><p>Inserisci il token da comprare; il DEX è impostato su Pump</p></figcaption></figure>

### 3. Inserisci il portafoglio di finanziamento

In "02 Portafoglio" inserisci la "Chiave privata" e, se vuoi, controlla con "Aggiorna saldo".

{% hint style="warning" %}
Inserisci la chiave privata solo nella pagina ufficiale. Con la raccolta spenta i nuovi indirizzi trattengono token e SOL riservati: conserva con ancora più attenzione la tabella che può essere scaricata al primo "Avvia".
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="Campo del portafoglio di finanziamento vuoto"><figcaption><p>Campo della chiave privata del portafoglio di finanziamento; con i campi vuoti indirizzo e saldo restano a --</p></figcaption></figure>

### 4. Spegni la raccolta e imposta i parametri

In "03 Parametri d'acquisto" imposta numero di indirizzi e importo, e porta "Ricompria sul portafoglio principale" su **spento**. La nota dello stato spento dice (testo originale): i token acquistati restano sui nuovi indirizzi, il che aumenta l'attività di scambio e gli acquisti da indirizzi distinti insieme al numero di possessori; il sistema riserva un po' di SOL per le transazioni successive o per la raccolta. Scegli poi la fascia di mancia.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="Parametri d'acquisto con raccolta spenta"><figcaption><p>"Ricompria sul portafoglio principale" spento; controlla importo d'acquisto e mancia</p></figcaption></figure>

### 5. Genera e conferma le transazioni con "Avvia"

Sul sito attuale **non** esiste un pulsante "Genera portafoglio". Il comando equivalente è "Avvia", non ancora cliccato. La nota accanto dice (testo originale): il primo clic genera i nuovi portafogli e scarica una tabella, il secondo clic conferma e solo allora partono le transazioni. Costo **0.001 SOL**.

Le FAQ in pagina aggiungono: le chiavi private dei nuovi portafogli vengono salvate? No. I nuovi portafogli vengono generati al momento nella pagina e il log mostra solo indirizzi e hash, senza esportare file di chiavi private. La nota accanto al pulsante dice invece che al primo clic viene scaricata una tabella.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="Pulsante Avvia non cliccato e nota sul download della tabella"><figcaption><p>"Avvia" non cliccato e nota "al primo clic genera i nuovi portafogli e scarica una tabella"; in questa guida il pulsante non è stato cliccato</p></figcaption></figure>

## Risultato e cose da sapere

* La differenza rispetto alla guida Makers sta nell'interruttore "Ricompria sul portafoglio principale".
* Con la raccolta spenta aumentano i possessori e i nuovi indirizzi devono trattenere un po' di SOL per le transazioni successive o la raccolta.
* Le FAQ in pagina dicono che non viene esportato alcun file di chiavi private, mentre la nota del pulsante dice che al primo clic viene scaricata una tabella: conserva tu i download in locale.

## Domande frequenti

### D: In cosa differisce dalla guida Makers?

**R:** Solo nell'interruttore della raccolta: in Makers è attivo (i token tornano al portafoglio principale), qui è spento (i token restano sui nuovi indirizzi). Costi, DEX e logica del pulsante di avvio sono identici. Dettagli nella guida Makers.

### D: Esiste un "Genera portafoglio"?

**R:** No. Usa "Avvia": il primo clic genera e scarica la tabella, il secondo conferma e fa partire le transazioni.

### D: Alla fine le chiavi private vengono esportate o no?

**R:** Le FAQ dicono che non viene esportato alcun file di chiavi private; la nota del pulsante dice che al primo clic viene scaricata una tabella. Conserva tu i file scaricati in locale.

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
