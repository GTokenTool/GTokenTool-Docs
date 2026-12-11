---
description: "Fai il deploy di un contratto di vendita NFT con coniazione a pagamento e fino a 8 livelli di bonus invito: prezzo, moneta di pagamento e limite per indirizzo."
---

# Vendita NFT

La vendita NFT fa il deploy on-chain di un contratto con coniazione a pagamento: gli utenti coniano al prezzo e con la moneta di pagamento che imposti, i referrer ricevono il bonus per livello. Prezzo, moneta di pagamento, quantità massima e limite per indirizzo si impostano alla creazione e si possono ritoccare dalla console.

Se ti serve solo una collezione NFT su cui continuare a coniare, senza prezzo né bonus, basta [Creare NFT](nft-minting.md).



## Preparativi

1. Un portafoglio EVM ([Come installare il portafoglio MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), con moneta nativa per la commissione di deploy e il gas.
2. Nome, simbolo e descrizione della vendita.
3. Un'immagine per l'NFT: puoi caricarla oppure inserire un link `ipfs://` o `https://`.
4. Prezzo di coniazione, moneta di pagamento, quantità massima e limite per indirizzo.
5. Se vuoi attivare il bonus invito, pianifica prima le percentuali dei livelli, che possono essere al massimo 8.

## Passaggi

### 1. Connetti il portafoglio e scegli la rete

Apri [https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56) e connetti il portafoglio. La pagina verifica se sulla rete corrente è già stata deployata la factory delle vendite NFT.

<figure><img src="../.gitbook/assets/en-ft-sale-form.png" alt=""><figcaption><p>Compila i parametri della vendita NFT</p></figcaption></figure>

### 2. Compila i dati di base

<figure><img src="../.gitbook/assets/en-ft-sale-basics.png" alt=""><figcaption><p>Inserisci nome della vendita, contratto NFT e moneta di pagamento</p></figcaption></figure>

* **Nome della vendita**: per esempio `G Token Pass`.
* **Simbolo della vendita**: per esempio `GTP`.
* **Descrizione della vendita**: compare nella pagina di coniazione.

### 3. Aggiungi i materiali visivi

<figure><img src="../.gitbook/assets/en-ft-sale-artwork.png" alt=""><figcaption><p>Carica copertina e materiali visivi</p></figcaption></figure>

* **Immagine NFT**: quella mostrata nella pagina di coniazione; puoi caricarla o incollare un link.
* **Link del gruppo**: link del gruppo Telegram, per esempio `https://t.me/gtoken`, mostrato ai partecipanti.

### 4. Imposta le regole di vendita

<figure><img src="../.gitbook/assets/en-ft-sale-rules.png" alt=""><figcaption><p>Imposta prezzo, limiti e tempi</p></figcaption></figure>

* **Prezzo di coniazione**: quanto paga l'utente per un NFT.
* **Moneta di pagamento**: puoi scegliere la moneta più usata su quella chain oppure inserire a mano un indirizzo ERC-20.
* **Quantità massima**: quanti NFT in questa tornata.
* **Indirizzo di incasso**: qui arrivano in tempo reale i pagamenti degli utenti, di default il portafoglio collegato.
* **Limite per indirizzo**: quanti NFT può coniare ogni indirizzo; vuoto significa nessun limite.

### 5. Imposta il bonus invito (facoltativo)

Fino a 8 livelli, ognuno restituisce al referrer di quel livello una percentuale dell'importo di coniazione. Tocca `Aggiungi un livello` per aggiungerne altri e `✕` a destra per eliminarli.

### 6. Controlla i costi e crea

In fondo alla pagina vedi:

* **Commissione di deploy**: nella moneta della chain corrente, fa fede quanto mostrato in pagina.
* **Commissione di piattaforma**: 2% sul volume di vendita degli NFT.

Se tutto torna, tocca `Crea vendita NFT` e paga commissione e gas dal portafoglio. A creazione completata la pagina mostra l'indirizzo del contratto di vendita.

<figure><img src="../.gitbook/assets/en-ft-sale-submit.png" alt=""><figcaption><p>Controlla i costi e crea la vendita</p></figcaption></figure>

## Risultati e cose da sapere

* In [Le mie vendite NFT](https://www.gtokentool.com/nft/sales?chainId=56) vedi tutti i contratti di vendita che hai creato; tocca «Console» per gestirli.
* Dalla console puoi modificare prezzo di coniazione, bonus invito e limiti, e continuare a coniare.
* Manda il link della vendita agli utenti: coniano secondo le regole che hai impostato.

## Domande frequenti

### D: Che differenza c'è tra vendita NFT e creare NFT?

**R:** Creare NFT fa solo il deploy di una collezione; la vendita NFT fa il deploy di un contratto di vendita con prezzo, moneta di pagamento, limiti d'acquisto e bonus invito, adatto alla vendita pubblica.

### D: Posso incassare nel mio token?

**R:** Sì. Come moneta di pagamento puoi usare quella più comune sulla chain oppure inserire a mano qualsiasi indirizzo ERC-20.

### D: Fino a quanti livelli arriva il bonus?

**R:** Fino a 8; ogni livello restituisce al referrer di quel livello una percentuale dell'importo di coniazione.

### D: Dopo la creazione posso cambiare prezzo e limiti?

**R:** Sì. Prezzo di coniazione, bonus invito e limiti si ritoccano dalla console.

### D: Come si paga la commissione di piattaforma?

**R:** Il 2% sul volume di vendita degli NFT viene regolato al pagamento della coniazione; al deploy si paga in più la commissione di deploy.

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
