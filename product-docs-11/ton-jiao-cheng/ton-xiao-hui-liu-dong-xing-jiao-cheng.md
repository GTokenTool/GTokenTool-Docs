---
description: Mandare i token LP a un indirizzo bruciato e bruciare per sempre quella liquidità.
---

# Bruciare liquidità TON

Lo strumento di burn della liquidità manda i token LP di STON.fi a un indirizzo bruciato, togliendoli per sempre dalla circolazione. Dopo il burn nessuno può riscattare quegli LP e la liquidità corrispondente nel pool resta bloccata per sempre: è un'operazione **irreversibile**.

La commissione di servizio è di **2 TON per operazione di portafoglio**, il gas on-chain è a parte; puoi collegare il portafoglio oppure importare chiave privata o frase di recupero e firmare in locale.

## Preparativi

1. Il portafoglio che detiene gli LP, oppure la chiave privata o la frase di recupero da importare.
2. La certezza che quegli LP non ti serviranno più: dopo il burn non si recuperano.
3. Commissione di servizio 2 TON per operazione di portafoglio, gas on-chain a parte.
4. Meglio provare prima con pochi LP e verificare che operazione e messaggi in pagina siano come previsto.

## Procedura

### 1. Apri la pagina di burn della liquidità

Apri la pagina: [https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn)

In alto puoi scegliere la modalità di operazione:

* **Operazione da portafoglio**: usi il portafoglio collegato e firmi a ogni passo;
* **Operazione da chiave privata**: importi chiave privata o frase di recupero e firmi in locale.

<figure><img src="../.gitbook/assets/ton-liq-burn-open-2026-12.png" alt="Burn della liquidità"><figcaption><p>Pagina di burn della liquidità</p></figcaption></figure>

### 2. Trova e seleziona la posizione LP

Dopo aver collegato o importato il portafoglio clicca "Aggiorna": la pagina elenca in "La mia liquidità" i pool dell'indirizzo con saldo LP e quota. Controlla il pool e clicca "Seleziona".

<figure><img src="../.gitbook/assets/ton-liq-burn-list-2026-12.png" alt="Posizioni LP"><figcaption><p>Riquadro rosso: seleziona la posizione LP da bruciare</p></figcaption></figure>

### 3. Inserisci la quantità e prendi atto dell'irreversibilità

Scegli il 25%, 50%, 75% o 100%, oppure inserisci una quantità di LP personalizzata. La pagina mostra gli LP da bruciare, il valore bloccato per sempre e l'avviso che il burn manda gli LP a un indirizzo bruciato da cui nessuno potrà più riprenderli.

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="Quantità da bruciare"><figcaption><p>Riquadro rosso: scegli 100% o inserisci la quantità; sotto l'avviso di irreversibilità</p></figcaption></figure>

### 4. Firma il burn

Controllati pool, quantità di LP e avviso sull'impermanent loss, clicca "Brucia LP da N portafogli" e conferma nel portafoglio. Alla fine verifica su un explorer TON: il saldo LP è diminuito.

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="Pulsante di burn"><figcaption><p>Riquadro rosso: controlla e clicca "Brucia LP da 1 portafoglio"</p></figcaption></figure>

## Risultato e cose da sapere

* A transazione riuscita i token LP finiscono all'indirizzo bruciato e quella liquidità resta nel pool per sempre, senza possibilità di riscatto.
* La commissione è di 2 TON per operazione di portafoglio, il gas on-chain è a parte; con più portafogli ognuno firma e paga per conto proprio.
* Il burn non brucia i token presenti nel pool: brucia solo i corrispondenti certificati LP. Gli asset nel pool restano, ma il controllo di quella quota viene ceduto per sempre.
* Il burn è irreversibile: prima di firmare valuta pool, quantità di LP e impatto sul progetto.

## Domande frequenti

### D: Bruciando gli LP si bruciano anche i token nel pool?

**R:** No. I token restano nel pool, ma i certificati LP della quota corrispondente vengono bruciati per sempre, quindi quella liquidità non è più riscattabile.

### D: Dopo il burn si può tornare indietro?

**R:** No. Gli LP vanno a un indirizzo bruciato da cui nessuno può riprenderli: l'operazione è irreversibile.

### D: Che differenza c'è tra burn e rimozione della liquidità?

**R:** La rimozione brucia gli LP e riscatta i due asset; il burn brucia solo gli LP e lascia quella liquidità bloccata nel pool per sempre.

### D: Quanto costa il burn?

**R:** 2 TON per operazione di portafoglio di commissione di servizio più il gas on-chain; fa fede l'importo nella schermata di conferma del portafoglio.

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
