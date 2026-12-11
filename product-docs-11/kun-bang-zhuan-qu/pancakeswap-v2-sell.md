---
description: Vendere insieme da più indirizzi un token del pool PancakeSwap V2, con quantità separate per ogni indirizzo e tutto impacchettato nello stesso blocco, per non affondare il prezzo con un'unica vendita.
---

# Vendita con un clic su PancakeSwap V2

**La vendita con un clic di GTokenTool** supporta i pool di liquidità PancakeSwap V2: importi più portafogli, indichi per ognuno la quantità da vendere e autorizzazione, vendita e commissione di servizio partono insieme, il più possibile nello stesso blocco.

È la scelta giusta per i token già passati a PancakeSwap V2 dopo la graduation o scambiati da sempre su un pool V2. Se il token è ancora nel mercato interno di FOUR.MEME usa la [guida alla vendita con un clic su FOUR](four-sell.md); se è su un pool V3 a liquidità concentrata usa la [guida alla vendita con un clic su PancakeSwap V3](pancakeswap-v3-sell.md).

## Preparativi

1. Un computer o uno smartphone.
2. Un portafoglio BSC ([come installare MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. L'indirizzo del token da vendere e la sua moneta di base su PancakeSwap V2 (di solito WBNB o USDT).
4. La chiave privata dei portafogli che vendono e il BNB di gas da lasciare in ciascuno.

## Passaggi

### 1. Apri la pagina e controlla la rete

Vai su `https://www.gtokentool.com/FourSell?chainId=56` e verifica che in alto a destra la rete sia **BNB Chain**.

La pagina non richiede la connessione del portafoglio: i portafogli si aggiungono importando la chiave privata o generandoli.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Pagina di vendita con un clic: controlla BNB Chain in alto a destra</p></figcaption></figure>

### 2. Inserisci l'indirizzo del token e scegli SWAP(V2)

Incolla l'indirizzo del contratto del token e controlla che nome, simbolo e decimali mostrati sotto siano corretti, poi in "Scelta del DEX" clicca **SWAP(V2)**.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-01.png" alt=""><figcaption><p>Scegli SWAP(V2) e inserisci indirizzo del token e moneta di base</p></figcaption></figure>

### 3. Scegli la moneta di base

"Moneta di base" è WBNB per impostazione predefinita; dal menu puoi scegliere una valuta comune oppure incollare l'indirizzo del contratto.

Con la moneta di base sbagliata il pool non si legge e la pagina mostra "quotazione non leggibile". In quel caso controlla con quale valuta il token forma davvero il pool su PancakeSwap V2 (WBNB, USDT, BUSD e così via) e correggi. Solo con "Pool trovato per questo token su SWAP(V2)" la strada è percorribile.

### 4. Imposta lo slippage

"Impostazione slippage" è al 10%: è lo sconto sulla quotazione della quantità reale di ogni portafoglio, usato come importo minimo. Troppo basso e la vendita fallisce, troppo alto e rischi di accettare un prezzo peggiore.

### 5. Importa o genera i portafogli

Clicca "Genera portafogli" o "Importa portafogli" per aprire la gestione:

* **Genera portafogli**: indica quanti ne servono e clicca "Genera": vengono salvati cifrati nel browser del tuo computer; esporta subito le chiavi private come backup.
* **Importa portafogli**: incolla una chiave privata per riga.

Lascia almeno 0,001 BNB di gas in ogni portafoglio.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-02.png" alt=""><figcaption><p>Gestione portafogli: importa chiavi private o genera portafogli nuovi</p></figcaption></figure>

### 6. Compila le quantità da vendere, riga per riga

Nella colonna "Quantità da vendere (simbolo del token)" scrivi la quantità di ogni portafoglio:

* se è uguale per tutti, scrivila in "Quantità unica" e clicca "Applica a tutti";
* per vendere tutto clicca "Massimo" sulla riga;
* ogni riga va compilata: se ne lasci una vuota il sistema te la segnala.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-03.png" alt=""><figcaption><p>Tre portafogli con quantità separate e commissione di servizio a scaglioni</p></figcaption></figure>

### 7. Clicca "Vendi con un clic"

Dopo il clic la pagina in sequenza **prende le quotazioni → prende i nonce → simula l'intero batch → firma in locale → invia il bundle → attende l'inclusione**. Se una simulazione non passa ci si ferma prima della firma, senza spendere.

A operazione riuscita lo stato è **on-chain** e sotto compaiono autorizzazione e vendita di ogni portafoglio più la commissione pagata dal primo portafoglio; con "Block explorer" apri l'hash.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-04.png" alt=""><figcaption><p>Vendita riuscita: autorizzazioni, vendite e commissione sono on-chain</p></figcaption></figure>

## Risultati e cose da sapere

* Vendere da più indirizzi nello stesso blocco riduce l'impatto sul prezzo di un'unica vendita grossa; il prezzo massimo non è garantito.
* La commissione di servizio è 0,008 BNB per indirizzo (fino a 10 indirizzi), oltre i 10 indirizzi 0,005 BNB per indirizzo, pagata dal primo portafoglio per tutti; ogni portafoglio tiene a parte circa 0,001 BNB di gas.
* La moneta di base deve coincidere con quella del pool V2 del token, altrimenti la quotazione non si legge; V2 è un pool standard a commissione fissa.
* Se la simulazione non passa non si va on-chain e la commissione non viene addebitata: correggi prima saldo, autorizzazioni o quotazione.
* Le chiavi private firmano solo in locale: usa portafogli nuovi dedicati e cambiali subito dopo la vendita.

## Domande frequenti

### D: Meglio V2 o V3?

**R:** Dipende da dove sta la liquidità del token. PancakeSwap V2 è il pool standard a commissione fissa, V3 è a liquidità concentrata e diviso per livelli di commissione; con il DEX sbagliato non si legge la quotazione.

### D: Cosa metto come moneta di base?

**R:** L'altra valuta con cui il token forma la coppia nel pool V2. Quasi sempre WBNB, ma può essere USDT, BUSD e simili; se hai dubbi guarda la coppia sulla pagina del token su PancakeSwap.

### D: Perché c'è una transazione di autorizzazione?

**R:** Se il portafoglio non aveva ancora autorizzato il token al router V2, il sistema prima autorizza e poi vende; autorizzazione e vendita compaiono entrambe nei risultati.

### D: Come si calcola la commissione di servizio?

**R:** 0,008 BNB per indirizzo fino a 10 indirizzi, 0,005 BNB per indirizzo oltre i 10, pagata dal primo portafoglio per tutti; ogni portafoglio tiene a parte circa 0,001 BNB di gas.

### D: Le chiavi private sono al sicuro?

**R:** Le chiavi private firmano solo in locale e non vengono caricate su nessun server. Meglio usare portafogli nuovi dedicati e cambiarli subito dopo la vendita.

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
