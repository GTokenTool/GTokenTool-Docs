---
description: "Bot di capitalizzazione su Sui: portafogli in blocco che comprano, vendono e generano volume."
---

# Bot volume Sui

Il bot di capitalizzazione di GTokenTool per Sui usa portafogli in blocco per comprare, vendere o generare volume a intervalli prestabiliti, con tre modalità: spinta del prezzo, pressione in vendita e volume. Si importano i portafogli, si scelgono token base e token obiettivo, si impostano i parametri e si avvia.

La commissione di servizio è di **0,02 SUI per ogni transazione on-chain**, il gas di rete è a parte.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Un computer o uno smartphone.
2. Installa Sui Wallet (oggi si chiama Slush): [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
3. Le chiavi private dei portafogli che faranno le operazioni in blocco.
4. I token necessari alle operazioni in blocco.
5. SUI e token di base sufficienti nei portafogli: se mancano, le transazioni falliscono.

## Procedura

### 1. Apri il bot e collega il portafoglio

Bot di capitalizzazione: [https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

Entrato in pagina, controlla in alto a destra che la rete sia "Mainnet" e clicca "Collega portafoglio"; meglio usare Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Collegamento del portafoglio in alto a destra"><figcaption><p>In alto a destra controlla la Mainnet e clicca "Collega portafoglio"</p></figcaption></figure>

### 2. Scegli la coppia di token

<figure><img src="../.gitbook/assets/en-sui3-volume-pair.png" alt="Coppia di token"><figcaption><p>Coppia: token base e token obiettivo</p></figcaption></figure>

**Token base (di valore):** clicca l'area del token base e nella finestra scegli SUI, USDC o USDT:

<figure><img src="../.gitbook/assets/en-sui3-volume-base-token.png" alt="Scelta del token base"><figcaption><p>Token base: SUI / USDC / USDT</p></figcaption></figure>

**Token obiettivo:** clicca l'area del token obiettivo e inserisci nella finestra il tipo completo del token Sui (formato `0x…::module::SIMBOLO`, per esempio `0x0eab…369c::echo::ECHO`), poi cerca e seleziona. Per cercare i token on-chain devi prima collegare il portafoglio.

<figure><img src="../.gitbook/assets/en-sui3-volume-target-token.png" alt="Scelta del token obiettivo"><figcaption><p>Token obiettivo: inserisci il tipo completo e cerca</p></figcaption></figure>

### 3. Scegli la modalità e imposta i parametri

* **Acquisto (spinta del prezzo):** il prezzo obiettivo deve essere più alto di quello attuale; l'importo è la quantità di SUI da spendere.
* **Vendita (pressione in vendita):** il prezzo obiettivo deve essere più basso di quello attuale; l'importo è la quantità di token da vendere.
* **Volume:** acquisti e vendite casuali, con probabilità di acquisto/vendita, importi e soglia minima impostabili.

<figure><img src="../.gitbook/assets/en-sui3-volume-sell-mode.png" alt="Parametri della modalità di vendita"><figcaption><p>Parametri della modalità vendita (pressione in vendita)</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-volume-wash-mode.png" alt="Parametri della modalità volume"><figcaption><p>Parametri della modalità volume</p></figcaption></figure>

Parametri di esecuzione:

* **Intervallo di esecuzione:** secondi tra un acquisto o una vendita e il successivo.
* **Slippage:** la perdita massima accettata per transazione; per i token appena lanciati conviene alzarlo un po'.
* **Scelta del DEX:** indica il tipo di pool corretto, altrimenti la transazione può fallire.
* **GAS:** circa 0,01 SUI in default, circa 0,02 SUI in modalità veloce, oppure personalizzato.
* **Impostazioni avanzate:** multithread (portafogli in competizione, con qualche possibile fallimento), limite massimo di acquisto, numero di round di volume e altro, da aprire all'occorrenza.

### 4. Importa i portafogli del bot

Clicca la scheda "Portafogli del bot" a destra (oppure "Gestisci portafogli") e poi "Importa portafoglio":

* importi le chiavi private di portafogli esistenti oppure generi un gruppo di portafogli nuovi;
* dopo l'importazione puoi usare "Aggiorna portafogli" per i saldi e "Elimina tutto" per svuotare;
* partecipano alle operazioni solo i portafogli spuntati.

<figure><img src="../.gitbook/assets/en-sui3-volume-bot-wallets.png" alt="Portafogli del bot"><figcaption><p>Portafogli del bot: importa e spunta quelli che operano</p></figcaption></figure>

### 5. Avvia

Torna alla scheda "Bot di capitalizzazione", spunta i portafogli e clicca "Avvia": il log si aggiorna in tempo reale. Per fermarti clicca "Stop". Ogni esecuzione salva un record.

<figure><img src="../.gitbook/assets/en-sui3-volume-run-log.png" alt="Log di esecuzione"><figcaption><p>Log: avvio / stop, messaggi e prezzo attuale</p></figcaption></figure>

## Risultato e cose da sapere

* Se il log segnala successo e la transazione si trova su Suiscan, l'operazione è on-chain.
* Slippage, prezzo obiettivo, gas e multithread influenzano il tasso di successo: con token appena lanciati conviene provare con importi piccoli.
* Le chiavi private si usano solo per la firma nel frontend e la piattaforma non le conserva; dopo l'uso è meglio cambiare portafogli.
* La commissione è di **0,02 SUI per operazione**, il gas di rete è a parte; fa fede quanto mostra la pagina.
* Passare a un'altra scheda del browser, minimizzare la finestra, sospendere o bloccare il computer può ritardare l'esecuzione; chiudendo la pagina le operazioni successive si fermano.

## Domande frequenti

### D: Perché non trovo il token obiettivo?

**R:** Serve il tipo completo del token Sui (`0x…::module::SIMBOLO`), non solo l'indirizzo, e bisogna prima collegare il portafoglio per poter cercare.

### D: Perché le transazioni continuano a fallire?

**R:** Le cause più comuni sono slippage troppo basso, gas insufficiente, pool DEX sbagliato o saldo insufficiente nel portafoglio: alza slippage e gas e riprova.

### D: Le chiavi private sono al sicuro?

**R:** Le chiavi partecipano alla firma solo in locale e la piattaforma non le carica; resta consigliato usare portafogli dedicati con pochi fondi e cambiarli alla fine.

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
