---
description: Comprare prima sulla curva di pump.fun, poi migrare su PumpSwap e continuare a comprare dal nuovo pool nello stesso Jito Bundle.
---

# Migrare e comprare su Pump

"Migra e compra Pump" compra su una curva pump.fun già completata, poi attiva la migrazione su PumpSwap e continua a comprare dal nuovo pool nello stesso Jito Bundle. Curva e pool esterno hanno due elenchi di portafogli separati. Un avviso giallo indica limiti di indirizzi e chi paga. Finché non sei connesso l'azione principale è **Connect** e non compaiono i pulsanti "Risultato della simulazione" e "Compra in bundle" (quei testi sono nell'avviso giallo e nella guida). In fondo la commissione indicata è **0.005 SOL** (per portafoglio); la guida dice che la commissione di servizio si calcola su tutti i portafogli e viene pagata in un'unica soluzione dal primo portafoglio esterno. Il modulo vuoto non ha il selettore DEX / PumpFun.

## Preparativi

1. Un computer o uno smartphone con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. L'indirizzo del contratto del token già presente sulla curva e pronto per la migrazione.
3. I portafogli che comprano sulla curva e quelli che comprano sul pool esterno, con i rispettivi importi; il primo portafoglio esterno deve poter pagare mancia Jito e commissione di servizio e firmare la migrazione.
4. **Costi e limiti**:
   * Testo dell'avviso giallo: sulla curva massimo **12** portafogli; il limite del pool esterno scende al crescere dei portafogli sulla curva (con 1–4 / 5–8 / 9–12 portafogli sulla curva, rispettivamente **6 / 4 / 2**). Mancia Jito e commissione di servizio di **0.005 SOL per portafoglio** sono pagate dal **primo portafoglio esterno**; ogni portafoglio deve comunque avere il proprio importo d'acquisto e le commissioni di rete.
   * Testo della guida: commissione di servizio **0.005 SOL × tutti i portafogli (curva + pool esterno, VIP 0.001)**, pagata in un'unica soluzione dal primo portafoglio esterno nella transazione di migrazione; la "Fee" in fondo alla pagina è il prezzo unitario.
   * Fasce di mancia **0.0001 / 0.0003 / 0.0008** SOL.

## Procedura

### 1. Apri la pagina "Migra e compra Pump"

Apri: [https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)

Il titolo della pagina è "Migra e compra Pump". Finché non sei connesso vedi **Connect**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="Pagina Migra e compra non connessa, vista intera"><figcaption><p>Pagina non connessa: token, portafogli della curva e del pool esterno, mancia di accelerazione e avviso giallo; l'azione principale è Connect</p></figcaption></figure>

### 2. Inserisci il token da comprare

In "01 Token da comprare" inserisci l'indirizzo del token. Il modulo vuoto di questa pagina non ha il selettore DEX / PumpFun (lo strumento è pensato per Pump).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="Campo token da comprare vuoto"><figcaption><p>Inserisci il token da migrare e comprare; nessun menu DEX</p></figcaption></figure>

### 3. Configura i portafogli che comprano sulla curva

In "02 Portafogli d'acquisto sulla curva" clicca "Importa portafoglio" e inserisci le quantità. Se l'elenco è vuoto la pagina avvisa che non ci sono portafogli importati e invita a cliccare "Importa portafoglio". Sono disponibili anche aggiorna, elimina tutto, trasferisci e raccogli.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="Elenco dei portafogli della curva vuoto"><figcaption><p>Con l'elenco vuoto importa i portafogli e compila le quantità; i limiti sono nell'avviso giallo</p></figcaption></figure>

### 4. Configura i portafogli che comprano sul pool esterno

In "03 Portafogli d'acquisto sul pool esterno" importa i portafogli e inserisci le quantità allo stesso modo. Il primo portafoglio esterno paga commissione di servizio e mancia Jito e firma la migrazione.

{% hint style="warning" %}
Assicurati che il primo portafoglio esterno abbia SOL a sufficienza. Importa le chiavi private solo nella pagina ufficiale e non inviarle a nessuno.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="Elenco dei portafogli del pool esterno vuoto"><figcaption><p>Elenco dei portafogli esterni; il primo sostiene commissione e mancia e avvia la migrazione</p></figcaption></figure>

### 5. Leggi l'avviso giallo e imposta la mancia

In "04 Mancia di accelerazione" scegli la fascia. Leggi per intero l'avviso giallo (punti principali del testo originale): acquisti sulla curva, migrazione e acquisti sul pool esterno sono firmati nello stesso Jito Bundle ed eseguiti in quest'ordine, quindi o vanno on-chain tutti insieme o falliscono tutti; sulla curva massimo 12 portafogli; sul pool esterno 6/4/2 in base ai portafogli sulla curva; mancia Jito e commissione di servizio di 0.005 SOL per portafoglio sono a carico del primo portafoglio esterno; "Risultato della simulazione" esegue solo una simulazione dell'intero bundle e non trasmette transazioni.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="Mancia di accelerazione e avviso giallo"><figcaption><p>Fasce di mancia, limiti di indirizzi e chi paga, secondo l'avviso giallo</p></figcaption></figure>

### 6. Dopo la connessione: simula e compra in bundle

Finché non sei connesso l'azione principale del modulo è **Connect**, non ancora cliccata, e non compaiono "Risultato della simulazione" né "Compra in bundle". La sezione "Come fare" della guida dice: prima clicca "Risultato della simulazione" per simulare l'intero bundle su mainnet (senza trasmettere), poi, verificato il risultato, clicca "Compra in bundle". Dopo aver collegato il portafoglio segui i pulsanti che compaiono davvero sullo schermo e conferma nel portafoglio. In fondo la commissione indicata è **0.005 SOL** (unitaria).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="Connect e costi con portafoglio non connesso"><figcaption><p>Non connesso si vedono solo Connect e la commissione di 0.005 SOL; i pulsanti di simulazione e acquisto in bundle compaiono dopo la connessione</p></figcaption></figure>

## Risultato e cose da sapere

* Acquisti sulla curva → migrazione → acquisti sul pool esterno stanno nello stesso bundle: tutti insieme o niente.
* Limiti di indirizzi e chi paga sono quelli dell'avviso giallo; la "Fee" in fondo è unitaria, il totale si stima con la formula della guida.
* Finché non sei connesso non compaiono i pulsanti "Risultato della simulazione" e "Compra in bundle".
* In questa guida non pubblichiamo risultati firmati o inviati.

## Domande frequenti

### D: Quanti portafogli posso usare sulla curva e sul pool esterno?

**R:** Avviso giallo: massimo 12 sulla curva; sul pool esterno 6 / 4 / 2 quando sulla curva ci sono 1–4 / 5–8 / 9–12 portafogli.

### D: Chi paga la commissione di servizio e come si calcola?

**R:** Avviso giallo: mancia Jito e commissione di 0.005 SOL per portafoglio sono a carico del primo portafoglio esterno. Guida: 0.005 SOL × tutti i portafogli (curva + pool esterno, VIP 0.001), pagati in un'unica soluzione nella transazione di migrazione; la "Fee" in fondo è unitaria.

### D: Perché non vedo "Risultato della simulazione"?

**R:** Con il portafoglio non collegato il modulo mostra solo Connect. I testi di simulazione e acquisto in bundle sono nell'avviso giallo e nella guida; dopo la connessione usa i pulsanti che compaiono in pagina.

### D: C'è la scelta del DEX?

**R:** Il modulo vuoto non ha il selettore DEX / PumpFun.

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
