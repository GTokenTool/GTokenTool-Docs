---
description: Carica prima il logo su Four.meme o su un altro spazio pubblicamente accessibile, prendi il link static e inseriscilo nell'area Four di GTokenTool.
---

# Caricare il logo su FOURMEME

L'area Four di GTokenTool non conserva le immagini. Il logo va prima caricato su Four.meme (o su un altro spazio immagini pubblicamente accessibile), si prende il link del tipo `https://static.four.meme/...` e poi lo si incolla nel campo Logo URL dell'area Four.

## Preparativi

1. Un'immagine per il logo: JPG / PNG / GIF / SVG, meglio sotto 1 MB.
2. Un browser da cui aprire la pagina di creazione di Four.meme.
3. Un portafoglio BSC ([come installare MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
4. L'area Four di GTokenTool: [https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle).

## Passaggi

### 1. Carica l'immagine su Four.meme e copia il link static

Apri la pagina di creazione di Four.meme e carica il logo, poi premi F12 per aprire gli strumenti per sviluppatori del browser, vai al pannello Network, filtra per `static.four.meme` e copia l'indirizzo dell'immagine restituito dopo l'upload.

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>Dopo l'upload su Four.meme, trova il link static.four.meme nel pannello Network</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>Copia il link dell'immagine</p></figcaption></figure>

La pagina di Four.meme può cambiare nel tempo; l'importante è ottenere un link immagine che si apra direttamente in una finestra in incognito.

### 2. Incolla il link nell'area Four e continua la creazione

Apri l'[area Four](https://www.gtokentool.com/bundle) e, in "Dati del token → Logo URL", incolla il link nel campo "Incolla il link dell'immagine".

Quando l'anteprima a sinistra è corretta, compila nome, simbolo e descrizione del token e completa la creazione seguendo la [guida per creare su FOUR e comprare in bundle](four-create-and-buy.md).

<figure><img src="../.gitbook/assets/en-bz-bundle-logo-url.png" alt=""><figcaption><p>Incolla il link static.four.meme nel Logo URL dell'area Four</p></figcaption></figure>

## Risultati e cose da sapere

* L'immagine resta su Four.meme o sullo spazio che scegli, non passa da GTokenTool; GTokenTool porta solo il link nei parametri di creazione.
* Il link deve essere un indirizzo `https://` accessibile pubblicamente: `blob:`, percorsi di file locali o link che richiedono il login non funzionano.
* I link `static.four.meme` sono i più affidabili; con altri spazi immagini controlla prima che si aprano in una finestra in incognito.
* Meglio un'immagine sotto 1 MB; i formati supportati sono JPG / PNG / GIF / SVG.
* Ricontrolla l'anteprima prima di inviare; dopo la creazione la modifica del logo può essere limitata dalle regole di Four.meme.

## Domande frequenti

### D: Dove carico il logo?

**R:** Nella pagina di creazione di Four.meme, seguendo il punto 1 di questa guida per ottenere il link `static.four.meme`; in alternativa puoi usare un altro spazio immagini pubblico e prendere il link diretto all'immagine.

### D: Che formato deve avere il link?

**R:** Meglio `https://static.four.meme/...`; anche altri link immagine `https://` vanno bene, ma devono essere accessibili pubblicamente.

### D: Dopo aver incollato il link l'anteprima non compare?

**R:** Verifica che il link si apra davvero in una finestra in incognito e che non sia un `blob:` o un percorso locale; se non si apre, ricarica l'immagine e copia di nuovo il link.

### D: Che dimensioni va bene l'immagine?

**R:** Meglio sotto 1 MB, e un'immagine quadrata rende al meglio; i formati supportati sono JPG / PNG / GIF / SVG.

### D: Posso cambiare il logo dopo la creazione?

**R:** Dipende dalle regole di Four.meme e dal fatto che il contratto del token permetta l'aggiornamento dei metadati. Controlla l'anteprima prima di inviare, per non doverlo cambiare dopo.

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
