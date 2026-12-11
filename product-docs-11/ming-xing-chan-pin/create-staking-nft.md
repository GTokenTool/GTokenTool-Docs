---
description: "Crea una pool di staking NFT: gli utenti depositano NFT della collezione indicata, maturano reward al secondo, con periodo di blocco e bonus referral."
---

# Creare staking NFT

Lo staking NFT mining mette gli NFT in una pool e produce token di reward nel tempo. Un utente può depositare più NFT in una volta, i reward maturano al secondo e si ritirano quando vuole, allo sblocco riprende gli stessi NFT.

Il flusso è quasi identico a [Creare staking mining](create-mining.md): cambia solo il collaterale, da ERC-20 a una collezione NFT.



## Preparativi

1. Un portafoglio EVM ([Come installare il portafoglio MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), con moneta nativa per la commissione di deploy e il gas.
2. L'**indirizzo del contratto NFT** da accettare. La pool accetta solo gli NFT di questa collezione: prima di depositare l'utente deve autorizzare l'NFT.
3. **Token di reward**: quello che gli utenti maturano, distribuito dal portafoglio del creatore. Preparane abbastanza per «reward giornaliero × giorni».
4. Decidi se impostare periodo di blocco e bonus referral.

## Passaggi

### 1. Connetti il portafoglio e scegli la rete

Apri [https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56), connetti il portafoglio e scegli la rete.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-form.png" alt=""><figcaption><p>Compila i parametri dello staking NFT</p></figcaption></figure>

### 2. Compila i parametri del mining

<figure><img src="../.gitbook/assets/en-ft-nftstaking-fields.png" alt=""><figcaption><p>Inserisci contratto NFT, token di reward e reward giornaliero</p></figcaption></figure>

* **Inizio**: gli interessi partono da quel momento.
* **Durata del mining (giorni)**: per quanti giorni gira la pool.
* **Indirizzo del contratto NFT**: accetta solo gli NFT di questa collezione.
* **Token di reward**: l'indirizzo del token che gli utenti maturano.
* **Indirizzo dell'owner**: amministratore della pool, può modificare i dati del progetto e la durata del blocco. Default: portafoglio collegato.
* **Reward giornaliero**: quanti token di reward al giorno, anche con decimali.

### 3. Limiti facoltativi

<figure><img src="../.gitbook/assets/en-ft-nftstaking-limits.png" alt=""><figcaption><p>Imposta periodo di blocco, limite per indirizzo e altri vincoli facoltativi</p></figcaption></figure>

Attivando i rispettivi interruttori puoi impostare:

* **Staking massimo / minimo**: quanto può depositare ogni indirizzo.
* **Bonus referral (%)**: l'invitante partecipa ai guadagni di mining dei livelli sotto di lui.
* **Periodo di blocco (giorni)**: dopo il deposito bisogna aspettare questi giorni per sbloccare; 0 significa nessun blocco.

La pagina calcola in tempo reale il totale dei reward: prima di inviare controlla il saldo dei token di reward.

### 4. Controlla i costi e crea

Controllati i parametri, tocca `Conferma creazione staking NFT`, completa l'autorizzazione del token di reward e paga commissione di deploy e gas dal portafoglio. A deploy completato la pool compare subito in [Elenco staking NFT](https://www.gtokentool.com/miningListnft).

<figure><img src="../.gitbook/assets/en-ft-nftstaking-submit.png" alt=""><figcaption><p>Controlla i costi e conferma la creazione dello staking NFT</p></figcaption></figure>

## Risultati e cose da sapere

* Gli utenti trovano la pool in [Elenco staking NFT](https://www.gtokentool.com/miningListnft): da lì depositano più NFT in una volta, sbloccano e ritirano i reward.
* La pagina della pool mostra partecipanti, staking totale, inizio e fine, totale distribuito, durata del blocco, collezione NFT accettata e token di reward.
* L'owner in [Gestione pool](https://www.gtokentool.com/mining/info?chainId=56) può modificare nome del progetto, descrizione, link social e durata del blocco; reward, durata e limiti non si modificano dopo la creazione.
* Durante lo staking gli NFT sono custoditi dalla pool; allo sblocco tornano gli stessi tokenId.

## Domande frequenti

### D: Quali NFT si possono mettere in staking?

**R:** Solo quelli della collezione indicata al deploy della pool. La pagina della pool mostra l'indirizzo della collezione: controllalo prima di depositare.

### D: Quanti NFT posso depositare in una volta?

**R:** Puoi selezionarne più di uno. Il limite in pagina dipende da quanti NFT di quella collezione possiedi; ogni indirizzo resta soggetto ai limiti di staking minimo e massimo.

### D: Allo sblocco riprendo gli stessi NFT?

**R:** Sì. Durante lo staking gli NFT sono custoditi dal contratto della pool e allo sblocco tornano gli stessi tokenId.

### D: Si può sbloccare durante il periodo di blocco?

**R:** No. Il periodo si conta dall'ultimo deposito e lo sblocco è possibile solo alla scadenza; durante il blocco puoi comunque ritirare i reward già maturati.

### D: Cosa succede se il montepremi dei reward si svuota?

**R:** Si può continuare a depositare ma non maturano nuovi reward: ripartono quando il progetto aggiunge token di reward.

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
