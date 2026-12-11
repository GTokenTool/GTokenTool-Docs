---
description: Vendere insieme da più indirizzi un token del mercato interno di FOUR.MEME, con quantità separate per ogni indirizzo e tutto impacchettato nello stesso blocco, per non affondare il prezzo con un'unica vendita.
---

# Vendita con un clic su FOUR

**La vendita con un clic di GTokenTool** mette nella stessa batch le vendite dei token presenti in più portafogli: per ogni portafoglio indichi la quantità, e autorizzazione, vendita e commissione di servizio partono insieme, il più possibile nello stesso blocco. Qui l'esempio è un token del mercato interno di FOUR.MEME; se il token è già passato a PancakeSwap usa la [guida alla vendita con un clic su PancakeSwap V2](pancakeswap-v2-sell.md) o [su PancakeSwap V3](pancakeswap-v3-sell.md).

## Preparativi

1. Un computer o uno smartphone.
2. Un portafoglio BSC ([come installare MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. L'indirizzo del token FOUR.MEME da vendere, che deve essere ancora scambiato nel mercato interno.
4. La chiave privata dei portafogli che vendono e il BNB di gas da lasciare in ciascuno.

## Passaggi

### 1. Apri la pagina e controlla la rete

Vai su `https://www.gtokentool.com/FourSell?chainId=56` e verifica che in alto a destra la rete sia **BNB Chain**.

Questa pagina **non richiede la connessione del portafoglio**: i portafogli si aggiungono importando la chiave privata o generandoli, e le chiavi private restano sul tuo computer.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Pagina di vendita con un clic: controlla BNB Chain in alto a destra</p></figcaption></figure>

### 2. Inserisci l'indirizzo del token e scegli FOUR.MEME

In "Indirizzo del token" incolla l'indirizzo del contratto da vendere. Letto il contratto, sotto compaiono **nome, simbolo e decimali**, così controlli che sia proprio il token che vuoi vendere.

Poi in "Scelta del DEX" clicca **FOUR.MEME**. La pagina verifica se quel token ha ancora un pool interno attivo su FOUR.MEME: solo con "Pool trovato per questo token su FOUR.MEME" la strada è percorribile.

Se compare "Questo token ha già completato la graduation su FOUR.MEME", il mercato interno è chiuso: scegli **SWAP(V2)** o **SWAP(V3)**.

<figure><img src="../.gitbook/assets/kunbang-four-sell-01.png" alt=""><figcaption><p>Inserisci l'indirizzo, scegli FOUR.MEME e verifica che il pool sia disponibile</p></figcaption></figure>

### 3. Imposta lo slippage

"Impostazione slippage" è al 10% per impostazione predefinita e determina l'importo minimo accettato da ogni portafoglio: il sistema prende la quotazione scontata come importo minimo, e sotto quella cifra non esegue.

I meme coin sono molto volatili e uno slippage troppo basso fa fallire la vendita; non esagerare però portandolo vicino al 100%, altrimenti rischi di eseguire a un prezzo pessimo.

### 4. Importa o genera i portafogli

Clicca "Genera portafogli" o "Importa portafogli" per aprire la gestione portafogli.

* **Genera portafogli**: indica quanti ne servono e clicca "Genera": i nuovi portafogli vengono salvati cifrati nel browser del tuo computer. Esporta subito le chiavi private come backup: svuotando la cache, cambiando dispositivo o reinstallando il browser non si recuperano più.
* **Importa portafogli**: una chiave privata per riga, incollata nel campo "Importa chiavi private".

Chiuso il popup, i portafogli compaiono nella tabella sotto. Lascia un po' di BNB per il gas in ognuno, almeno 0,001 BNB.

<figure><img src="../.gitbook/assets/kunbang-four-sell-02.png" alt=""><figcaption><p>Gestione portafogli: puoi importare chiavi private o generare portafogli nuovi</p></figcaption></figure>

### 5. Compila le quantità da vendere, riga per riga

Nella colonna "Quantità da vendere (simbolo del token)" scrivi per ogni portafoglio la quantità da vendere.

* Se la quantità è uguale per tutti, scrivila in "Quantità unica" e clicca "Applica a tutti".
* Per svuotare un portafoglio clicca "Massimo" sulla riga: viene compilato il saldo attuale del token.
* Ogni riga va compilata; se ne lasci una vuota il sistema segnala quale portafoglio manca.

Sopra la tabella "Totale vendite" somma le quantità di tutti i portafogli: controlla che il totale sia giusto.

<figure><img src="../.gitbook/assets/kunbang-four-sell-03.png" alt=""><figcaption><p>Tre portafogli con quantità separate e commissione di servizio calcolata a scaglioni</p></figcaption></figure>

### 6. Clicca "Vendi con un clic"

Dopo il clic la pagina esegue in ordine:

1. **Quotazioni**: legge la quotazione attuale della quantità di ogni portafoglio, usata come importo minimo;
2. **Nonce**: legge il nonce della prossima transazione di ogni portafoglio;
3. **Simulazione dell'intero batch**: simula tutto e si ferma se una sola operazione non passa, senza spendere;
4. **Firma in locale**: firma ogni transazione sul tuo computer;
5. **Invio del bundle / attesa dell'inclusione**: consegna il batch al nodo di bundle e attende il blocco.

A operazione riuscita lo stato diventa **on-chain** e sotto compare ogni transazione del bundle (autorizzazione e vendita di ogni portafoglio, più la commissione pagata dal primo portafoglio); con "Block explorer" apri ogni hash.

<figure><img src="../.gitbook/assets/kunbang-four-sell-04.png" alt=""><figcaption><p>Vendita riuscita: autorizzazioni, vendite e commissione sono on-chain</p></figcaption></figure>

## Risultati e cose da sapere

* Vendere da più indirizzi nello stesso blocco riduce l'impatto sul prezzo di un'unica vendita grossa; lo riduce, non garantisce di vendere al massimo.
* La commissione di servizio è 0,008 BNB per indirizzo (fino a 10 indirizzi), oltre i 10 indirizzi 0,005 BNB per indirizzo, pagata dal primo portafoglio per tutti; ogni portafoglio tiene a parte circa 0,001 BNB di gas.
* Se la simulazione non passa non si va on-chain e la commissione non viene addebitata: correggi prima saldo, autorizzazioni o quotazione seguendo le indicazioni in pagina.
* Per i token del mercato interno FOUR usa la pagina FOUR; per quelli passati a PancakeSwap V2/V3 usa la vendita con un clic V2/V3 corrispondente.
* Le chiavi private firmano solo in locale: usa portafogli nuovi dedicati e cambiali subito dopo la vendita.

## Domande frequenti

### D: Devo connettere il portafoglio prima?

**R:** No. La vendita con un clic usa le chiavi private importate (o i portafogli generati sul tuo computer) e non dipende dalla connessione del portafoglio browser.

### D: Perché nell'elenco dei risultati compare anche un'"autorizzazione"?

**R:** Se un portafoglio non aveva ancora autorizzato quel token al contratto di vendita, il sistema invia prima un'autorizzazione e poi la vendita. Entrambe compaiono nei risultati: è il flusso normale.

### D: Come si calcola la commissione di servizio?

**R:** 0,008 BNB per indirizzo fino a 10 indirizzi, 0,005 BNB per indirizzo oltre i 10, pagata dal primo portafoglio per tutti. Ogni portafoglio deve comunque tenere circa 0,001 BNB di gas.

### D: Le chiavi private sono al sicuro?

**R:** Le chiavi private firmano solo nel browser, in locale, e non vengono caricate su nessun server. Meglio usare portafogli nuovi dedicati e cambiarli subito dopo la vendita, senza operare su portafogli dove tieni asset a lungo termine.

### D: Cosa faccio se compare "quotazione non leggibile"?

**R:** Prima controlla il DEX: per un token FOUR ancora nel mercato interno serve **FOUR.MEME**, per uno già passato **SWAP(V2)/(V3)**. Se il DEX è giusto, di solito è il pool troppo sottile o il nodo che non risponde: riprova più tardi.

### D: Quanti portafogli posso usare al massimo?

**R:** Fino a 46 portafogli. Più portafogli significa più transazioni in un solo batch: conviene fare prima una prova con un gruppo piccolo.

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
