---
description: Cancella i dati di un singolo sito in Chrome per risolvere problemi di cache su GTokenTool o sull'estensione del portafoglio.
---

# Pulire la cache di Chrome

Se la pagina resta bianca, vedi una vecchia interfaccia o il portafoglio non si collega, puoi cancellare i dati del sito **sol.gtokentool.com** (o del sito interessato) e poi forzare l'aggiornamento. Non serve svuotare tutta la cronologia del browser.

## Preparativi

1. Usa Google Chrome (con Edge i passaggi sono simili).
2. Individua il dominio da pulire (per esempio `sol.gtokentool.com`).
3. Prima di pulire, salva eventuali moduli non inviati; i dati dell'estensione del portafoglio di solito non sono toccati dalla cancellazione dei dati di un singolo sito, ma verifica comunque di avere il backup del portafoglio.

## Procedura

### 1. Apri Impostazioni → Privacy e sicurezza

Menu di Chrome → **Impostazioni** → **Privacy e sicurezza**.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-27-55.png" alt="" width="238"><figcaption></figcaption></figure>

### 2. Vai alle impostazioni dei siti / cookie

Apri **Impostazioni siti** (o "Cookie e dati dei siti").

<figure><img src="../../.gitbook/assets/en-solaux-chrome-settings-sidebar.png" alt="" width="218"><figcaption></figcaption></figure>

### 3. Consulta permessi e dati per sito

Entra nell'elenco "Visualizza autorizzazioni e dati memorizzati sui siti".

<figure><img src="../../.gitbook/assets/en-solaux-chrome-privacy-and-security.png" alt=""><figcaption></figcaption></figure>

### 4. Cerca ed elimina il sito interessato

Cerca `gtokentool` o il dominio preciso → apri quel sito → **Elimina dati**.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-site-settings.png" alt=""><figcaption></figcaption></figure>

### 5. Torna al sito e forza l'aggiornamento

Riapri GTokenTool e premi `Ctrl+Shift+R` (su macOS `Cmd+Shift+R`) per ricaricare da zero, poi riprova a collegare il portafoglio.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-all-sites-gtokentool.png" alt=""><figcaption></figcaption></figure>

## Risultato e cose da sapere

* Puoi anche usare l'icona del lucchetto nella barra degli indirizzi → impostazioni del sito → cancella dati; il percorso cambia un po' con la versione di Chrome.
* Se il problema è l'estensione del portafoglio, apri `chrome://extensions` e verifica che Phantom sia attiva e sia l'estensione ufficiale; se serve, reimposta solo le autorizzazioni di quel sito, senza "resettare il portafoglio" alla leggera.

## Domande frequenti

### D: Svuotando la cache perdo la frase di recupero?

**R:** Cancellare cookie e memoria locale del sito di solito non elimina il portafoglio dentro l'estensione Phantom; la frase di recupero resta quella del tuo backup offline. Se hai usato la sincronizzazione del browser, valuta a parte i rischi che comporta.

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
