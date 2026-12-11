---
description: "Crea una pool di staking mining: reward giornaliero, durata, periodo di blocco e bonus referral; gli utenti fanno staking e maturano reward al secondo."
---

# Creare staking mining

Lo staking mining consiste nel mettere token in una pool e ricevere nel tempo un altro token in modo continuo. Più si mette e più a lungo si tiene, più reward si accumulano; i reward maturano al secondo, si ritirano quando vuoi e allo sblocco riprendi i token depositati.

Lo strumento di GTokenTool crea la pool con un solo deploy: bastano inizio, durata del mining, reward giornaliero e periodo di blocco. Dopo la creazione gli utenti mettono in staking, sbloccano e ritirano dalla pagina della pool; il progetto può completare i dati e modificare la durata del blocco dalla pagina di gestione.



## Preparativi

1. Un portafoglio EVM ([Come installare il portafoglio MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), con moneta nativa per la commissione di deploy e il gas.
2. Servono due token:
   * **Token di staking**: quello che gli utenti depositano.
   * **Token di reward**: quello che gli utenti maturano, distribuito dal portafoglio del creatore.
3. I reward vanno preparati per intero: **reward totali = reward giornaliero × giorni di mining**. Al deploy il token viene prima autorizzato alla pool che stai creando, poi la pool lo preleva dal portafoglio del creatore.
4. Decidi se impostare staking minimo/massimo per indirizzo, bonus referral e periodo di blocco.

## Passaggi

### 1. Connetti il portafoglio e scegli la rete

Apri [https://www.gtokentool.com/mining?chainId=56](https://www.gtokentool.com/mining?chainId=56), connetti il portafoglio e scegli la rete. La commissione di deploy è mostrata in base alla rete corrente.

<figure><img src="../.gitbook/assets/en-ft-staking-form.png" alt=""><figcaption><p>Compila i parametri del mining</p></figcaption></figure>

### 2. Compila i parametri del mining

<figure><img src="../.gitbook/assets/en-ft-staking-tokens.png" alt=""><figcaption><p>Inserisci token di staking, token di reward e reward giornaliero</p></figcaption></figure>

* **Inizio**: gli interessi partono da quel momento, puoi impostarlo nel futuro.
* **Durata del mining (giorni)**: per quanti giorni gira la pool.
* **Token di staking**: l'indirizzo del token ERC-20 che gli utenti depositano.
* **Token di reward**: l'indirizzo del token che gli utenti maturano. La pagina legge nome e decimali da sola.
* **Indirizzo dell'owner**: amministratore della pool, può modificare i dati del progetto e la durata del blocco. Default: portafoglio collegato.
* **Reward giornaliero**: quanti token di reward al giorno, anche con decimali.

### 3. Limiti facoltativi

<figure><img src="../.gitbook/assets/en-ft-staking-limits.png" alt=""><figcaption><p>Imposta periodo di blocco, limite per indirizzo e altri vincoli facoltativi</p></figcaption></figure>

* **Staking massimo**: quanto può mettere al massimo ogni indirizzo.
* **Staking minimo**: quanto deve mettere almeno ogni indirizzo.
* **Bonus referral (%)**: l'invitante partecipa ai guadagni di mining dei livelli sotto di lui.
* **Periodo di blocco (giorni)**: dopo lo staking bisogna aspettare questi giorni per sbloccare; 0 significa nessun blocco.

La pagina calcola in tempo reale il «totale dei reward»: prima di inviare verifica che corrisponda al saldo di token di reward nel portafoglio.

### 4. Controlla i costi e crea

In fondo alla pagina vedi la commissione di deploy. Controllati i parametri, tocca `Conferma creazione staking mining`, completa l'autorizzazione del token di reward e paga commissione di deploy e gas dal portafoglio. Se l'autorizzazione è già sufficiente, viene saltata e la pool parte subito.

<figure><img src="../.gitbook/assets/en-ft-staking-submit.png" alt=""><figcaption><p>Controlla la commissione di deploy e crea la pool</p></figcaption></figure>

## Risultati e cose da sapere

* La pool compare in [Elenco staking mining](https://www.gtokentool.com/miningList): si cerca per indirizzo del token di staking e si entra nella pagina della pool.
* La pagina della pool mostra partecipanti, staking totale, inizio e fine, totale distribuito, durata del blocco e i token di staking e di reward. Da qui gli utenti mettono in staking, sbloccano e ritirano.

<figure><img src="../.gitbook/assets/en-ft-staking-pool-data.png" alt=""><figcaption><p>I dati on-chain mostrati nella pagina della pool</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ft-staking-pool-stake.png" alt=""><figcaption><p>Staking e ritiro dei reward da parte dell'utente</p></figcaption></figure>

* L'owner in [Gestione pool](https://www.gtokentool.com/mining/info?chainId=56) può:
  * modificare nome del progetto, descrizione, sito, Telegram, Twitter e YouTube: compaiono nella pagina di staking;
  * modificare la durata del blocco; il conteggio riparte dall'ultimo staking dell'utente;
  * vedere staking, saldo dei reward e altre informazioni on-chain.
* Oltre ai dati del progetto e alla durata del blocco, reward, durata e limiti non si possono modificare dopo la creazione.

<figure><img src="../.gitbook/assets/en-ft-staking-console.png" alt=""><figcaption><p>Pagina di gestione della pool</p></figcaption></figure>

## Domande frequenti

### D: Come si calcolano i reward?

**R:** Maturano al secondo. Il reward giornaliero della pool è fisso e ogni utente ne prende una parte in proporzione al proprio staking sul totale; il «da ritirare» mostrato in pagina è uno snapshot on-chain in tempo reale e si ritira quando vuoi.

### D: I token in staking degli utenti vengono presi?

**R:** No. Durante lo staking i token sono custoditi dal contratto della pool e allo sblocco tornano all'utente. Il creatore deve preparare i token di reward, non quelli di staking.

### D: Si può sbloccare durante il periodo di blocco?

**R:** No. Il periodo si conta dall'ultimo staking dell'utente e lo sblocco è possibile solo alla scadenza. Durante il blocco puoi comunque ritirare i reward già maturati.

### D: Dopo la creazione posso cambiare reward giornaliero o durata del mining?

**R:** No, sono scritti nel contratto. L'owner può modificare i dati del progetto e la durata del blocco; per gli altri parametri serve una nuova pool.

### D: Cosa succede quando il montepremi dei reward finisce?

**R:** La pool accetta ancora staking ma non produce nuovi reward: ripartono quando il progetto aggiunge token di reward.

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
