---
description: "Come aggiungere o ritirare liquidità V2 su GTokenTool: se il pool non esiste viene creato rispettando il rapporto depositato."
---

# Aggiungere / ritirare liquidità V2

Lo strumento V2 di GTokenTool tiene "crea pool" e "ritira pool" sulla stessa pagina: inserisci l'indirizzo del token della piattaforma e la pagina legge da sola la moneta di base e il router, poi basta compilare le quantità dei due lati per aggiungere liquidità; da lì puoi anche ritirare gli LP. Se il pool non esiste, l'aggiunta crea la coppia con il rapporto che hai depositato.

## Tutorial video

{% embed url="https://youtu.be/eJKsIdWNktY" %}

## Preparativi

1. Un portafoglio EVM ([come installare MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), con la moneta nativa per la commissione di piattaforma e il gas.
2. L'indirizzo del contratto del token già distribuito.
3. La moneta di base: meglio USDT, USDC o WBNB, cioè token standard senza imposte.
4. Le quantità dei due token. Il pool V2 prezza in proporzione: al primo deposito il rapporto tra i due è il prezzo iniziale.
5. La commissione di piattaforma (fa fede quella mostrata in pagina): su BSC 0,01 BNB per aggiungere; il ritiro è gratuito, si paga solo il gas.

{% hint style="warning" %}
I token con imposta sul trasferimento, callback, dividendi o limite di possesso per indirizzo possono far fallire l'aggiunta, i rimborsi o la distribuzione dei dividendi. Non scegliere questi token come moneta di base; se il token della piattaforma ha meccanismi particolari, fai prima una prova con importi piccoli.
{% endhint %}

## Passaggi

### 1. Apri la pagina e connetti il portafoglio

Apri [https://www.gtokentool.com/addliquidity?chainId=56](https://www.gtokentool.com/addliquidity?chainId=56).

Connetti il portafoglio in alto a destra e controlla che la rete sia quella su cui vuoi creare il pool. In cima alla pagina ci sono due schede: "Aggiungi liquidità" e "Ritira liquidità".

### 2. Inserisci l'indirizzo del token e leggi moneta di base / router

In "Indirizzo del token" incolla l'indirizzo del tuo ERC-20 e clicca `Leggi moneta di base / router`.

* Se il token standard creato dalla piattaforma ha una moneta di base registrata, moneta di base e router vengono compilati da soli.
* Se non c'è una moneta di base registrata, la pagina ti chiede di sceglierla insieme al router.
* Se la coppia esiste già viene mostrato subito l'indirizzo della coppia; altrimenti viene creata al momento dell'aggiunta, rispettando le proporzioni.

<figure><img src="../.gitbook/assets/en-evm-addliquidity-form.png" alt=""><figcaption><p>Aggiunta liquidità V2: indirizzo del token, router, quantità dei due lati e commissione di piattaforma</p></figcaption></figure>

### 3. Scegli la moneta di base, inserisci quantità e slippage

* **Indirizzo della moneta di base**: scegli una valuta comune dal menu oppure incolla direttamente l'indirizzo del contratto ERC-20.
* **Quantità di token / quantità di moneta di base**: inserisci quanto vuoi depositare sui due lati. Se il pool esiste già, cambiando un lato l'altro viene calcolato dalle riserve on-chain.
* **Slippage (%)**: lasciato vuoto o a 0 non imposta quantità minime; di solito basta 1.

La pagina mostra il prezzo attuale e gli LP che dovresti ricevere.

### 4. Autorizza e aggiungi liquidità

La prima volta che aggiungi liquidità per un ERC-20 serve l'autorizzazione; il lato in moneta nativa non va autorizzato, viene pagato direttamente con la transazione. Finita l'autorizzazione clicca `Aggiungi liquidità` e conferma nel portafoglio. A operazione riuscita i token LP arrivano nel tuo portafoglio.

### 5. Ritira la liquidità (facoltativo)

Passa alla scheda "Ritira liquidità":

1. Inserisci l'indirizzo degli LP (la coppia) e clicca `Leggi pool`: la pagina mostra i due token, il tuo saldo LP e quanto riprenderesti in proporzione.
2. Inserisci la quantità di LP da ritirare; con `Tutto` ritiri l'intero importo.
3. Al primo ritiro devi autorizzare i token LP, poi clicca `Ritira liquidità` e conferma nel portafoglio.

Il lato in moneta nativa viene riconvertito dal router e restituito come BNB.

<figure><img src="../.gitbook/assets/en-evm-removeliquidity-form.png" alt=""><figcaption><p>Ritiro liquidità V2: letti gli LP, i due asset tornano in proporzione</p></figcaption></figure>

## Risultati e cose da sapere

* Aggiunta la liquidità ricevi i token LP, che rappresentano la tua quota nel pool; al ritiro gli LP vengono bruciati e riprendi i due token secondo il rapporto attuale.
* Se il pool non esiste, l'aggiunta crea la coppia: il rapporto del primo deposito fissa il prezzo iniziale, ricontrollalo prima di inviare.
* Su BSC la commissione di piattaforma per aggiungere è 0,01 BNB; sulle altre chain vale quella mostrata in pagina, mentre il ritiro è senza commissione di piattaforma.
* Le quantità che riprendi al ritiro cambiano con il prezzo e con le commissioni del pool: il valore resta più o meno lo stesso, ma può esserci perdita impermanente.
* Ogni passaggio costa gas; con token a imposta o con dividendi, verifica prima che la moneta di base sia standard, per evitare aggiunte fallite o dividendi anomali.

## Domande frequenti

### D: Quanti token dei due lati servono per aggiungere liquidità?

**R:** Se il pool esiste già, i due lati si allineano alle riserve on-chain; se è nuovo, vengono creati con il rapporto che inserisci. La pagina suggerisce le quantità attese: basta seguire il suo calcolo.

### D: Posso ritirare subito dopo aver aggiunto?

**R:** Sì, il ritiro non ha commissioni di piattaforma, paghi solo il gas. Riprendi i due token nel rapporto del momento, quindi le quantità possono essere diverse da quelle depositate.

### D: Perché come moneta di base si consigliano USDT, USDC e WBNB?

**R:** Sono token standard senza imposte, i più stabili per l'aggiunta e per gli scambi successivi. I token con imposta sul trasferimento, callback o limiti per indirizzo possono far fallire aggiunta, rimborsi o dividendi.

### D: Dopo l'aggiunta il token ha un prezzo automatico?

**R:** Sì. Il pool V2 prezza in base alle riserve dei due token: il rapporto del primo deposito è il prezzo di apertura. Più il pool è profondo, minore è lo slippage.

### D: Commissione di piattaforma e gas sono la stessa cosa?

**R:** No. La commissione di piattaforma è il costo di servizio che GTokenTool chiede per l'aggiunta, il gas è la commissione di rete per includere la transazione nel blocco: servono entrambi.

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

