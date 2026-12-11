---
description: Vendere insieme da più indirizzi un token del pool a liquidità concentrata PancakeSwap V3, con quantità separate per ogni indirizzo e tutto impacchettato nello stesso blocco, per non affondare il prezzo con un'unica vendita.
---

# Vendita con un clic su PancakeSwap V3

**La vendita con un clic di GTokenTool** supporta i pool a liquidità concentrata PancakeSwap V3: importi più portafogli, indichi per ognuno la quantità da vendere e autorizzazione, vendita e commissione di servizio partono insieme, il più possibile nello stesso blocco.

La differenza rispetto a V2 è che **la stessa coppia può avere più livelli di commissione** (0,01%, 0,05%, 0,25%, 1%): per vendere devi scegliere il fee tier del pool reale, altrimenti la quotazione non si legge. Se il token è ancora nel mercato interno di FOUR.MEME usa la [guida alla vendita con un clic su FOUR](four-sell.md); per un pool standard V2 usa la [guida alla vendita con un clic su PancakeSwap V2](pancakeswap-v2-sell.md).

## Preparativi

1. Un computer o uno smartphone.
2. Un portafoglio BSC ([come installare MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. L'indirizzo del token da vendere, la moneta di base e il livello di commissione del pool V3 in cui si trova.
4. La chiave privata dei portafogli che vendono e il BNB di gas da lasciare in ciascuno.

## Passaggi

### 1. Apri la pagina e controlla la rete

Vai su `https://www.gtokentool.com/FourSell?chainId=56` e verifica che in alto a destra la rete sia **BNB Chain**. La pagina non richiede la connessione del portafoglio.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Pagina di vendita con un clic: controlla BNB Chain in alto a destra</p></figcaption></figure>

### 2. Inserisci l'indirizzo del token e scegli SWAP(V3)

Incolla l'indirizzo del contratto e controlla nome, simbolo e decimali del token; poi in "Scelta del DEX" clicca **SWAP(V3)**.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-01.png" alt=""><figcaption><p>Scegli SWAP(V3), poi moneta di base e fee tier</p></figcaption></figure>

### 3. Scegli la moneta di base

"Moneta di base" è WBNB per impostazione predefinita; dal menu puoi scegliere una valuta comune oppure incollare l'indirizzo.

La moneta di base deve coincidere con quella del pool V3 in cui il token si trova davvero; se sbagli la pagina segnala che la quotazione non si legge.

### 4. Scegli il fee tier

In "Fee tier" scegli il livello di commissione del pool: **0,01% / 0,05% / 0,25% / 1%**.

La stessa coppia può avere pool su più livelli, ma la liquidità di solito si concentra in uno solo. Con il livello sbagliato la quotazione non si legge; solo con "Pool trovato per questo token su SWAP(V3)" la strada è percorribile.

Se non sai quale sia il livello giusto, guarda la percentuale di commissione del pool sulla pagina del token su PancakeSwap.

### 5. Imposta lo slippage

"Impostazione slippage" è al 10%: è lo sconto sulla quotazione della quantità reale di ogni portafoglio, usato come importo minimo. Nei pool V3 a liquidità concentrata il prezzo può muoversi più in fretta, quindi con pool sottili conviene allargarlo un po'; non portarlo però a valori estremi solo per far passare l'ordine.

### 6. Importa o genera i portafogli

Clicca "Genera portafogli" o "Importa portafogli":

* **Genera portafogli**: indica quanti ne servono e clicca "Genera": vengono salvati cifrati sul tuo computer; esporta subito le chiavi private come backup;
* **Importa portafogli**: una chiave privata per riga.

Lascia almeno 0,001 BNB di gas in ogni portafoglio.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-02.png" alt=""><figcaption><p>Gestione portafogli: importa chiavi private o genera portafogli nuovi</p></figcaption></figure>

### 7. Compila le quantità da vendere, riga per riga

Nella colonna "Quantità da vendere (simbolo del token)" scrivi la quantità di ogni portafoglio; se è uguale per tutti usa "Applica a tutti", per svuotare un portafoglio clicca "Massimo" sulla riga. Ogni riga va compilata.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-03.png" alt=""><figcaption><p>Tre portafogli con quantità separate e commissione di servizio a scaglioni</p></figcaption></figure>

### 8. Clicca "Vendi con un clic"

Dopo il clic la pagina in sequenza **prende le quotazioni → prende i nonce → simula l'intero batch → firma in locale → invia il bundle → attende l'inclusione**. Se la simulazione non passa ci si ferma prima della firma, senza spendere.

A operazione riuscita lo stato è **on-chain** e sotto compaiono autorizzazione e vendita di ogni portafoglio più la commissione pagata dal primo portafoglio.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-04.png" alt=""><figcaption><p>Vendita riuscita: autorizzazioni, vendite e commissione sono on-chain</p></figcaption></figure>

## Risultati e cose da sapere

* Vendere da più indirizzi nello stesso blocco riduce l'impatto sul prezzo di un'unica vendita grossa; il prezzo massimo non è garantito.
* La commissione di servizio è 0,008 BNB per indirizzo (fino a 10 indirizzi), oltre i 10 indirizzi 0,005 BNB per indirizzo, pagata dal primo portafoglio per tutti; ogni portafoglio tiene a parte circa 0,001 BNB di gas.
* Su V3 il fee tier va scelto giusto (0,01% / 0,05% / 0,25% / 1%), altrimenti la quotazione non si legge.
* Se la simulazione non passa non si va on-chain e la commissione non viene addebitata; con pool sottili allarga un po' lo slippage, senza esagerare.
* Le chiavi private firmano solo in locale: usa portafogli nuovi dedicati e cambiali subito dopo la vendita.

## Domande frequenti

### D: Come trovo il fee tier?

**R:** Apri la pagina del pool di quel token su PancakeSwap e leggi la percentuale di commissione (0,01%, 0,05%, 0,25% o 1%), poi seleziona lo stesso livello qui. Se sbagli, di solito vedi "quotazione non leggibile".

### D: Meglio V3 o V2?

**R:** Dipende da dove sta la liquidità del token. V3 è a liquidità concentrata e diviso per livelli di commissione, V2 è il pool standard a commissione fissa. Con il DEX sbagliato non si legge la quotazione.

### D: Perché c'è una transazione di autorizzazione?

**R:** Se il portafoglio non aveva ancora autorizzato il token al router V3, il sistema prima autorizza e poi vende; autorizzazione e vendita compaiono entrambe nei risultati.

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
