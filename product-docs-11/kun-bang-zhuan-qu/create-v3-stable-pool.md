---
description: "Creare un pool per coppie di stablecoin su PancakeSwap V3 depositando solo il token del progetto: scegli la moneta di base, inserisci prezzo e quantità e il pool nasce in un'unica transazione."
---

# Creare un pool stabile V3

Il pool stabile V3 di GTokenTool deposita solo il token del progetto e, al prezzo che inserisci, concentra la liquidità in un intervallo stretto sul lato "token del progetto × stablecoin". Funziona su PancakeSwap V3 con livello di commissione fisso allo 0,01%, quindi è adatto a stablecoin e asset con prezzo poco volatile.

Il pool stabile accetta solo **token standard**; i token con imposte o altri meccanismi vanno su un pool V2.

## Preparativi

1. Un computer o uno smartphone.
2. Un portafoglio BSC ([come installare MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. L'indirizzo del token del progetto con cui creare il pool, che deve essere un token standard (senza imposte né meccanismi di trasferimento).
4. Nel portafoglio: il token del progetto + 0,02 BNB di commissione + gas.
5. La moneta di base: una stablecoin come USDT / USDC / DAI, in base al menu della pagina.

## Passaggi

### 1. Connetti il portafoglio e controlla la rete

Vai su [https://www.gtokentool.com/stableSwap?chainId=56](https://www.gtokentool.com/stableSwap?chainId=56), clicca "Connetti portafoglio" in alto a destra, scegli un portafoglio da browser (Injected / MetaMask per esempio) e passa a **BNB Chain**.

A connessione riuscita in alto a destra compare l'indirizzo del portafoglio.

<figure><img src="../.gitbook/assets/en-bz-stable-page.png" alt=""><figcaption><p>La pagina di creazione del pool stabile V3</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-stable-connect-modal.png" alt=""><figcaption><p>Connetti il portafoglio: scegli quello del browser e passa a BNB Chain</p></figcaption></figure>

### 2. Scegli la moneta di base

"Exchange" è fisso su **PancakeSwap V3**; in "Moneta di base" scegli USDT, USDC o DAI (in base al menu della pagina).

La moneta di base è la stablecoin sull'altro lato del pool: i prezzi che inserisci dopo sono espressi in quella valuta.

<figure><img src="../.gitbook/assets/en-bz-stable-base-asset.png" alt=""><figcaption><p>Scegli exchange e moneta di base</p></figcaption></figure>

### 3. Inserisci l'indirizzo del token del progetto

Incolla l'indirizzo del contratto del token in "Indirizzo del token". Letto il contratto, sotto compaiono "simbolo · decimali" e il saldo del portafoglio.

{% hint style="info" %}
Il pool stabile accetta solo token standard. Per i token con imposte, commissioni sul trasferimento o altri meccanismi crea un pool V2, non usare il pool stabile.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-stable-token-address.png" alt=""><figcaption><p>Inserisci l'indirizzo del token del progetto e controlla simbolo, decimali e saldo</p></figcaption></figure>

### 4. Inserisci prezzo di scambio e quantità da depositare

* **Prezzo di scambio**: `1 token del progetto = ? moneta di base`. Se inserisci 1, un token del progetto vale 1 USDT.
* **Quantità da depositare**: quanti token del progetto mettere nel pool; con "Tutto" viene compilato il saldo attuale.

Con la commissione allo 0,01% la pagina mette la liquidità solo sul lato del token del progetto: se il token è token0 l'intervallo parte sopra il prezzo attuale, se è token1 parte sotto. Prima di inserire il prezzo controlla l'ordinamento tra token del progetto e moneta di base, per non aprire l'intervallo dalla parte sbagliata.

<figure><img src="../.gitbook/assets/en-bz-stable-full-card.png" alt=""><figcaption><p>Scegli la moneta di base e inserisci indirizzo del token, prezzo e quantità</p></figcaption></figure>

### 5. Clicca "Crea il pool ora"

Controlla "Commissione: 0,02 BNB" e la quantità da depositare, poi clicca "Crea il pool ora".

La prima volta che usi quel token devi autorizzarlo al router di creazione del pool: il portafoglio chiederà due conferme, **autorizzazione** e **creazione del pool**. A transazione riuscita la pagina mostra "Pool creato" e l'hash della transazione.

<figure><img src="../.gitbook/assets/en-bz-stable-pool-created.png" alt=""><figcaption><p>Pool creato: compare l'hash della transazione</p></figcaption></figure>

## Risultati e cose da sapere

* A pool creato hai una posizione V3 con il prezzo dentro l'intervallo stretto che hai impostato; l'ordinamento tra token del progetto e stablecoin decide la direzione dell'intervallo.
* Il pool stabile accetta solo token standard: quelli con imposte o altri meccanismi vanno su V2, non forzare il pool stabile.
* Un prezzo sbagliato apre l'intervallo dall'altra parte rispetto al prezzo attuale e devi ritirare tutto e rifare: ricontrolla direzione e quantità prima di inviare.
* Il livello di commissione è fisso allo 0,01%; quando il prezzo esce dall'intervallo le commissioni si fermano, quindi è adatto solo ad asset poco volatili.
* La commissione di piattaforma è 0,02 BNB, più il gas di autorizzazione e creazione; la riga "Commissione" della pagina mostra il costo attuale.

## Domande frequenti

### D: Cos'è un pool stabile V3 a moneta singola?

**R:** È un pool a liquidità concentrata di PancakeSwap V3 in cui depositi solo il lato del token del progetto e concentri la liquidità in un intervallo di prezzo stretto della coppia con la stablecoin. L'efficienza del capitale è più alta di V2 e lo slippage più basso.

### D: Va bene solo per le stablecoin?

**R:** Il pool stabile è pensato per coppie di asset ancorati con prezzo vicino a 1:1; per i token volatili è meglio V2 o un pool V3 a intervallo normale.

### D: Servono due valute per creare il pool?

**R:** No. La pagina chiede solo il token del progetto e converte l'altro lato al prezzo che inserisci; la moneta di base serve come unità di prezzo e come controparte della coppia.

### D: Un token con imposte può avere un pool stabile?

**R:** No. Il pool stabile accetta solo token standard; per i token con imposte o altri meccanismi crea un pool di liquidità V2.

### D: Cosa significa inserire prezzo 1?

**R:** Che 1 token del progetto vale 1 moneta di base. Il prezzo determina la posizione dell'intervallo di liquidità: con la direzione sbagliata l'intervallo si apre dall'altra parte rispetto al prezzo attuale e devi ritirare tutto e rifare.

### D: Quanto costa?

**R:** La creazione del pool costa 0,02 BNB, più il gas di autorizzazione e creazione. La riga "Commissione" della pagina mostra il costo attuale.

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
