---
description: "Fai il deploy di una collezione NFT ERC-721: nome, simbolo, descrizione, quantità e copertina; dopo la creazione puoi continuare a coniare."
---

# Creare NFT

Creare un NFT significa fare il deploy di una collezione ERC-721 on-chain. Dopo la creazione puoi continuare a coniare verso qualsiasi indirizzo; nome, simbolo, descrizione e copertina si possono modificare in seguito dalla console.

Questa pagina serve solo a creare la collezione: non include vendita a pagamento né bonus invito. Se vuoi coniare a pagamento, vedi [Vendita NFT](nft-sale.md).



## Preparativi

1. Un portafoglio EVM ([Come installare il portafoglio MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), con moneta nativa per la commissione di deploy e il gas.
2. Nome, simbolo e descrizione dell'NFT.
3. Un'immagine di copertina. Puoi caricare un file oppure inserire un link `ipfs://` o `https://`.
4. Il tetto di emissione: la pagina ne supporta al massimo 7000.

## Passaggi

### 1. Connetti il portafoglio e scegli la rete

Apri [https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56) e connetti il portafoglio. La rete corrente deve avere già la factory delle collezioni NFT: la pagina te lo dice subito.

<figure><img src="../.gitbook/assets/en-ft-nft-collection-form.png" alt=""><figcaption><p>Compila i dati della collezione NFT</p></figcaption></figure>

### 2. Compila i dati della collezione

<figure><img src="../.gitbook/assets/en-ft-nft-fields.png" alt=""><figcaption><p>Inserisci nome, simbolo, quantità, indirizzo di proprietà e copertina</p></figcaption></figure>

* **Nome NFT**: nome della collezione, per esempio `G Token Pass`.
* **Simbolo NFT**: simbolo della collezione, per esempio `GTP`.
* **Descrizione NFT**: viene scritta nel contratto, può restare vuota.
* **Quantità NFT**: emissione massima della collezione, non oltre 7000.
* **Indirizzo di proprietà**: di default il portafoglio collegato, modificabile.
* **Logo Url**: carica la copertina oppure incolla il link dell'immagine.

La pagina calcola in anticipo l'indirizzo del contratto dopo il deploy: puoi controllarlo prima di creare.

### 3. Crea

Controllata la commissione di deploy, tocca `Crea NFT` e paga commissione e gas dal portafoglio. A creazione completata la pagina mostra l'indirizzo del contratto NFT.

<figure><img src="../.gitbook/assets/en-ft-nft-submit.png" alt=""><figcaption><p>Controlla la commissione di deploy e tocca «Crea NFT»</p></figcaption></figure>

## Risultati e cose da sapere

* In [I miei NFT](https://www.gtokentool.com/nft/mine?chainId=56) vedi tutte le collezioni che hai creato; tocca «Console» per gestirle.
* Dalla console puoi modificare nome e copertina e continuare a coniare verso qualsiasi indirizzo.
* Se ti servono prezzo, limiti d'acquisto e bonus invito, usa [Vendita NFT](nft-sale.md) e fai il deploy di un contratto di vendita separato.

## Domande frequenti

### D: Che differenza c'è tra creare NFT e vendita NFT?

**R:** Creare NFT fa solo il deploy di una collezione, poi coni quando serve; la vendita NFT fa il deploy di un contratto di vendita con prezzo, moneta di pagamento, limiti d'acquisto e bonus invito, adatto alla vendita pubblica.

### D: Quanti NFT può contenere una collezione?

**R:** La pagina ne consente al massimo 7000.

### D: Quali formati immagine sono supportati?

**R:** I più comuni: JPG, PNG, GIF, SVG e altri; puoi anche inserire un link `ipfs://` o `https://`.

### D: Dopo la creazione posso cambiare nome e copertina?

**R:** Sì. Nome, simbolo, descrizione e copertina si modificano dalla console.

### D: Su quale chain sta l'NFT creato?

**R:** Su quella che hai selezionato. Cambiando rete crei il contratto su un'altra chain.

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
