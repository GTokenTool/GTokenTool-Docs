---
description: "Vendita con un clic: come scegliere tra FOUR.MEME, PancakeSwap V2 e PancakeSwap V3, costi e sicurezza delle chiavi private."
---

# Vendita con un clic (FOUR / V2 / V3)

La vendita con un clic parte da un'unica pagina con tre DEX tra cui scegliere: **FOUR.MEME** (mercato interno), **SWAP(V2)** e **SWAP(V3)**. Importi i portafogli, per ognuno indichi la quantità da vendere e autorizzazione, vendita e commissione di servizio partono insieme, il più possibile nello stesso blocco, così eviti che un'unica vendita grossa affondi il prezzo.

Quale scegliere dipende da dove si trova ora la liquidità del token. I passaggi, divisi per DEX, sono nelle tre guide qui sotto:

* [Vendita con un clic su FOUR](../kun-bang-zhuan-qu/four-sell.md): il token è ancora nel mercato interno di FOUR.MEME.
* [Vendita con un clic su PancakeSwap V2](../kun-bang-zhuan-qu/pancakeswap-v2-sell.md): il token è su un pool standard V2.
* [Vendita con un clic su PancakeSwap V3](../kun-bang-zhuan-qu/pancakeswap-v3-sell.md): il token è su un pool V3 a liquidità concentrata e serve scegliere il fee tier.

## Preparativi

1. Un computer o uno smartphone.
2. Un portafoglio BSC ([come installare MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. L'indirizzo del token da vendere e il DEX su cui si trova: FOUR, V2 o V3.
4. Per V2/V3 serve la moneta di base; per V3 anche il livello di commissione (0,01% / 0,05% / 0,25% / 1%).
5. La chiave privata dei portafogli che vendono e circa 0,001 BNB di gas per ogni portafoglio.
6. Commissione di servizio: 0,008 BNB per indirizzo fino a 10 indirizzi, 0,005 BNB per indirizzo oltre i 10, pagata dal primo portafoglio per tutti.

## Passaggi

### 1. Prima capisci su quale pool sta il token

* Ancora nel mercato interno di FOUR.MEME: usa la vendita con un clic FOUR.
* Già passato a PancakeSwap V2 dopo la graduation: usa SWAP(V2).
* Su un pool V3 a liquidità concentrata: usa SWAP(V3) e controlla il fee tier.

Con il DEX sbagliato la quotazione non si legge.

### 2. Apri la pagina di vendita e scegli il DEX

Apri [https://www.gtokentool.com/FourSell?chainId=56](https://www.gtokentool.com/FourSell?chainId=56) e verifica che in alto a destra la rete sia **BNB Chain**. La pagina non richiede la connessione del portafoglio.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Pagina di vendita con un clic: controlla BNB Chain in alto a destra</p></figcaption></figure>

In "Scelta del DEX" clicca la voce giusta: FOUR.MEME, SWAP(V2) o SWAP(V3).

### 3. Inserisci token, moneta di base e slippage

* Inserisci l'indirizzo del contratto del token e controlla nome, simbolo e decimali.
* Per V2/V3 scegli la moneta di base; per V3 anche il fee tier.
* Imposta lo slippage: uno sconto sulla quotazione della quantità reale di ogni portafoglio, usato come importo minimo di esecuzione. Troppo basso e la vendita fallisce, troppo alto e rischi di accettare un prezzo peggiore.

### 4. Importa o genera i portafogli

Clicca "Genera portafogli" oppure "Importa portafogli":

* **Genera portafogli**: indica quanti ne servono e vengono creati e salvati cifrati nel browser del tuo computer; esporta subito le chiavi private come backup.
* **Importa portafogli**: incolla una chiave privata per riga.

Lascia almeno 0,001 BNB di gas in ogni portafoglio.

### 5. Compila le quantità da vendere, riga per riga

Nella colonna "Quantità da vendere" inserisci l'importo per ogni portafoglio:

* Stessa quantità per tutti: scrivila in "Quantità unica" e clicca "Applica a tutti".
* Vendere tutto: clicca "Massimo" sulla riga.
* Ogni riga va compilata: se ne lasci una vuota il sistema te la segnala.

### 6. Clicca "Vendi con un clic"

La pagina in sequenza: prende le quotazioni → prende i nonce → simula l'intero batch → firma in locale → invia il bundle → attende l'inclusione. Se una sola simulazione non passa, si ferma prima della firma e non spendi nulla.

A operazione riuscita lo stato diventa **on-chain** e sotto compaiono autorizzazione, vendita e commissione di servizio di ogni portafoglio; con "Block explorer" apri l'hash.

## Risultati e cose da sapere

* Vendere da più indirizzi nello stesso blocco riduce l'impatto sul prezzo di un'unica vendita grossa; lo riduce, non garantisce di vendere al massimo.
* La commissione di servizio è a scaglioni per indirizzo ed è pagata dal primo portafoglio per tutti; ogni portafoglio tiene a parte il proprio gas.
* Le chiavi private firmano solo in locale e non vengono caricate su nessun server; usa portafogli nuovi dedicati e cambiali dopo la vendita.
* Se la simulazione non passa non si va on-chain e non si paga la commissione: correggi prima saldo, autorizzazioni o quotazione seguendo le indicazioni in pagina.
* Si possono usare fino a 46 portafogli; la pagina funziona su mainnet e testnet, ma per le operazioni reali vale la mainnet.

## Domande frequenti

### D: FOUR, V2 o V3?

**R:** Guarda dove sta la liquidità del token: se è ancora nel mercato interno FOUR scegli FOUR; se è passato a PancakeSwap V2 scegli SWAP(V2); se è su un pool V3 a liquidità concentrata scegli SWAP(V3).

### D: Come trovo il fee tier di V3?

**R:** Apri il pool del token su PancakeSwap e leggi la percentuale di commissione (0,01% / 0,05% / 0,25% / 1%), poi seleziona lo stesso livello qui. Se sbagli, di solito la quotazione non si legge.

### D: Come si calcola la commissione di servizio?

**R:** 0,008 BNB per indirizzo fino a 10 indirizzi, 0,005 BNB per indirizzo oltre i 10, pagata dal primo portafoglio per tutti; ogni portafoglio tiene a parte circa 0,001 BNB di gas.

### D: Le chiavi private sono al sicuro?

**R:** Le chiavi private firmano solo in locale e non vengono caricate su nessun server. Meglio usare portafogli nuovi dedicati e cambiarli subito dopo la vendita.

### D: Perché compaiono transazioni di autorizzazione?

**R:** Se il portafoglio non aveva ancora autorizzato il token al router giusto, il sistema prima autorizza e poi vende; autorizzazione e vendita compaiono entrambe nell'elenco dei risultati.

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
