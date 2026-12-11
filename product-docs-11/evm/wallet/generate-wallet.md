---
description: Genera più portafogli EVM nuovi (indirizzo + chiave privata) nel browser, sul tuo computer, e copiali o scaricali in CSV.
---

# Generare portafogli in blocco

La generazione in blocco ti dà in una volta una serie di indirizzi nuovi, ognuno con chiave privata e indirizzo indipendenti: puoi copiare tutto il gruppo oppure scaricarlo come foglio di calcolo e usarlo con calma. Tutto avviene nel tuo browser: nessun portafoglio da connettere, nessuna transazione on-chain, nessun costo. Il rovescio della medaglia è che le chiavi private nascono solo su questo dispositivo e la pagina non offre opzioni di cifratura: appena generati devi esportarli e salvarli.

## Preparativi

1. La pagina degli strumenti portafoglio: [https://www.gtokentool.com/wallet/generate?chainId=56](https://www.gtokentool.com/wallet/generate?chainId=56).
2. Decidi quanti generarne: sono accettati solo numeri interi da 1 in su e la pagina non pone limiti; con numeri enormi la tabella diventa lunghissima, meglio procedere a batch.
3. Prepara un posto sicuro e offline: una cartella locale o un gestore di password. Non passare mai le chiavi private da una chat.
4. Sono portafogli hot appena creati: mettici solo i fondi che ti servono subito; la generazione è gratuita, il gas serve quando invii qualcosa a quegli indirizzi.

## Passaggi

### 1. Inserisci la quantità

Apri la pagina e compila "Quantità da generare" nella scheda "Generare portafogli in blocco". Il campo accetta solo numeri interi, minimo 1; se lo lasci vuoto o metti 0 compare un avviso in rosso e anche "Genera" viene bloccato.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-form.png" alt=""><figcaption><p>Inserisci la quantità: prima della generazione "Copia tutto" e "Scarica la tabella delle chiavi" sono in grigio</p></figcaption></figure>

### 2. Clicca genera e prendi indirizzi e chiavi private

Clicca "Genera": il browser crea sul tuo computer il numero di portafogli richiesto, con indirizzo e chiave privata per ognuno e "Copia la chiave privata" a destra. Le chiavi private non passano da nessun server, quindi la velocità dipende solo dal tuo dispositivo.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-result.png" alt=""><figcaption><p>Risultato: un portafoglio per riga, indirizzo sopra e chiave privata sotto (nell'immagine le chiavi sono oscurate)</p></figcaption></figure>

### 3. Esporta e salva

Esporta subito dopo la generazione, in due modi:

* **Copia tutto**: copia tutti i portafogli negli appunti riga per riga nel formato "chiave privata,indirizzo".
* **Scarica la tabella delle chiavi**: scarica `wallets-N.csv`, con intestazione "chiave privata,indirizzo": aperto in Excel / WPS sono subito due colonne.

Dopo il clic la pagina conferma con un avviso che la copia o il download sono avvenuti. I risultati esistono solo nella pagina attuale: aggiornando o chiudendo la pagina la lista si svuota, quindi esporta prima di fare altro.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-toast.png" alt=""><figcaption><p>L'avviso che compare dopo "Copia tutto"</p></figcaption></figure>

In fondo alla pagina c'è anche un avviso di sicurezza che dice proprio questo: le chiavi private nascono solo sul tuo dispositivo e non vengono caricate, ma se restano su questo dispositivo restano su questo dispositivo.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-security.png" alt=""><figcaption><p>L'avviso di sicurezza in fondo alla pagina</p></figcaption></figure>

## Risultati e cose da sapere

* Le chiavi private esistono da subito e la piattaforma non le conserva: aggiornando o chiudendo la pagina la lista si svuota e non si recupera, quindi esporta sul momento.
* Non ci sono password né opzioni di cifratura: il testo copiato e il CSV scaricato sono in chiaro, non metterli su dischi sincronizzati né inviarli in chat.
* Nessun portafoglio da connettere, nessun costo, nessuna transazione on-chain; il gas serve solo quando invii fondi a questi indirizzi.
* Sono normali portafogli EVM: la stessa chiave privata vale su BNB Chain, Ethereum, Base, Arbitrum e tutte le chain EVM, e si importa direttamente in MetaMask.
* La quantità non ha limiti, ma generarli tutti insieme allunga molto la tabella: procedere a batch è più sicuro.
* Se i nuovi indirizzi servono per ricevere token o per un bot, fai prima una prova con importi piccoli e verifica che importazione e backup delle chiavi funzionino, poi aumenta gli importi.

## Domande frequenti

### D: Generare portafogli costa qualcosa?

**R:** No. Avviene nel browser, in locale: nessuna transazione on-chain e nessuna commissione di servizio.

### D: Le chiavi private vengono caricate su un server?

**R:** No. Le chiavi private vengono generate e mostrate solo sul tuo dispositivo, e anche il file di esportazione viene salvato dal browser direttamente sul tuo computer.

### D: I portafogli restano se aggiorno la pagina?

**R:** No. I risultati esistono solo nella pagina attuale: aggiornando o chiudendo la scheda si azzerano, quindi subito dopo la generazione clicca "Copia tutto" o "Scarica la tabella delle chiavi".

### D: I portafogli generati si possono importare in MetaMask?

**R:** Sì. Sono normali portafogli EVM: si importano con la chiave privata e non hanno nulla di diverso da un portafoglio creato a mano.

### D: Quali chain sono supportate?

**R:** La stessa chiave privata vale su tutte le chain EVM: BNB Chain, Ethereum, Base, Arbitrum, Polygon e altre. Non serve generare portafogli separati per ogni chain.

### D: Quanti se ne possono generare in una volta?

**R:** Il campo impone solo "almeno 1", senza limite massimo. In pratica più la tabella è lunga più è difficile controllarla: meglio qualche decina o qualche centinaio per batch, esporti un gruppo e generi il successivo.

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
