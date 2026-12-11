---
description: Creare un pool di liquidità su STON.fi per un token TON e impostare il prezzo iniziale.
---

# Creare liquidità TON

Lo strumento di creazione liquidità crea su STON.fi una coppia tra TON e un Jetton: scegli il token, inserisci le quantità sui due lati e la proporzione del primo deposito determina il prezzo iniziale; confermi la firma nel portafoglio e ottieni il pool insieme agli LP. È pensato per l'apertura del token subito dopo l'emissione.

La commissione di servizio è di **2 TON per operazione di portafoglio**, il gas on-chain è a parte; puoi collegare il portafoglio oppure importare chiave privata o frase di recupero e firmare in locale.

## Preparativi

1. Un portafoglio Tonkeeper ([Installare il portafoglio Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), oppure la chiave privata o la frase di recupero da importare.
2. TON e Jetton sufficienti nel portafoglio, con i due lati dimensionati sul prezzo di apertura che hai in mente.
3. L'indirizzo del contratto principale del Jetton di destinazione.
4. Commissione di servizio 2 TON per operazione di portafoglio, gas on-chain a parte; importando più portafogli si paga per ogni portafoglio.

## Procedura

### 1. Apri la pagina di creazione liquidità

Apri la pagina: [https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="Creazione liquidità"><figcaption><p>Pagina di creazione liquidità</p></figcaption></figure>

### 2. Prepara il portafoglio

* **Portafoglio collegato**: usi direttamente quello connesso in alto a destra, senza inserire chiavi;
* **Chiave privata / frase di recupero**: le importi nell'area portafoglio; servono solo alla firma locale e non vengono caricate.

Dopo l'importazione la pagina mostra indirizzo del portafoglio e saldo in TON.

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="Preparazione del portafoglio"><figcaption><p>Collega il portafoglio oppure importa chiave privata o frase di recupero</p></figcaption></figure>

### 3. Scegli il DEX

In "Scelta DEX" verifica **STON.fi**. Al momento è l'unico supportato, gli altri DEX sono in fase di integrazione.

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="Scelta del DEX"><figcaption><p>Riquadro rosso: scegli STON.fi</p></figcaption></figure>

### 4. Imposta Token A e Token B

* **Token A**: di default è il TON nativo; inserisci la quantità di TON da mettere nel pool;
* **Token B**: cerca o incolla l'indirizzo del contratto principale del Jetton e inserisci la quantità di token da mettere nel pool;
* la pagina calcola **prezzo iniziale stimato** e **LP stimati** in base alle due quantità.

La proporzione del primo deposito è il prezzo iniziale del pool. Per esempio, con 100 TON e 10.000 token il prezzo iniziale è 1 TON = 100 token.

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="Impostazione Token A e B"><figcaption><p>Riquadro rosso: scegli il Token B e compila le due quantità</p></figcaption></figure>

### 5. Controlla slippage e costi

* **Slippage (%)**: 1% per default; gli LP stimati vengono ridotti di questa percentuale, come minimo garantito;
* **Commissione**: 2 TON per operazione di portafoglio, più il gas on-chain;
* verifica che TON e Jetton nel portafoglio siano sufficienti.

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="Slippage e costi"><figcaption><p>Riquadro rosso: slippage; sotto la spiegazione della commissione</p></figcaption></figure>

### 6. Crea la liquidità

Clicca "Crea liquidità" e conferma la transazione nel portafoglio. Attesa la conferma on-chain, il pool compare su STON.fi e gli LP arrivano nel tuo portafoglio.

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="Pulsante di creazione liquidità"><figcaption><p>Riquadro rosso: crea liquidità; il pulsante si attiva dopo aver collegato il portafoglio e compilato i campi</p></figcaption></figure>

## Risultato e cose da sapere

* Dopo la conferma, se la pagina mostra i dati del pool e la quantità di LP, la creazione è riuscita; puoi verificare su STON.fi o su un explorer TON.
* Il prezzo iniziale dipende dalla proporzione del primo deposito; dopo la creazione sono aggiunte/rimozioni di liquidità e scambi a muovere la proporzione del pool, non un cambio diretto di prezzo.
* La commissione è di 2 TON per operazione di portafoglio, il gas on-chain è a parte; importando più portafogli si paga per ognuno.
* Controlla indirizzo del token e quantità prima di creare: dopo, gli asset nel pool sono vincolati in proporzione alla quota e si ritirano con la rimozione di liquidità.

## Domande frequenti

### D: Come si determina il prezzo iniziale?

**R:** Dalla proporzione delle due quantità del primo deposito. Con 100 TON e 10.000 token il prezzo iniziale è 1 TON = 100 token.

### D: Quanto costa creare un pool?

**R:** 2 TON per operazione di portafoglio di commissione di servizio più il gas on-chain; fa fede l'importo nella schermata di conferma del portafoglio.

### D: Che differenza c'è rispetto a creare il pool direttamente su STON.fi?

**R:** Qui scelta del token, quantità, calcolo del prezzo iniziale e degli LP stanno in un'unica pagina, con la possibilità di importare più portafogli e operare in blocco; la piattaforma applica 2 TON per operazione di portafoglio. Su STON.fi non c'è questa commissione, ma i passaggi sono di più.

### D: Dopo la creazione posso cambiare il prezzo iniziale?

**R:** Non direttamente. Il prezzo dipende dalla proporzione attuale dei due asset nel pool e in seguito cambia solo con aggiunte/rimozioni di liquidità e con gli scambi.

### D: Sono supportati altri DEX?

**R:** Al momento solo STON.fi, gli altri sono in fase di integrazione.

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
