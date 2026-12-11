---
description: "Sposta in un colpo monete native e token da più portafogli vecchi a un indirizzo nuovo: prima i token, la moneta principale alla fine."
---

# Migrare gli asset del portafoglio

La migrazione sposta su un indirizzo nuovo i token e la moneta principale dei portafogli vecchi: prima scansiona gli asset, controlla la lista e poi conferma i trasferimenti. La moneta principale si sposta per ultima, lasciando il gas necessario.

## Preparativi

1. La pagina degli strumenti portafoglio: [https://www.gtokentool.com/wallet/migrate?chainId=56](https://www.gtokentool.com/wallet/migrate?chainId=56).
2. Le chiavi private dei portafogli di origine, una per riga: puoi migrare più portafogli vecchi in una volta.
3. L'indirizzo di destinazione: tutti gli asset dei portafogli di origine finiscono qui.
4. Se un portafoglio di origine ha solo token e nessuna moneta principale, un portafoglio che anticipi il gas.
5. Commissione di servizio: 0,0001 BNB per ogni token, più il gas on-chain.

## Passaggi

### 1. Inserisci le chiavi private di origine e l'indirizzo di destinazione

In "Chiavi private dei portafogli di origine" metti una chiave privata per riga; in "Indirizzo di destinazione" l'indirizzo del portafoglio nuovo. Un indirizzo copiato dalla pagina di prelievo di Binance senza `0x` si può incollare così com'è.

<figure><img src="../../.gitbook/assets/en-wallet-migrate-form.png" alt=""><figcaption><p>Inserisci chiavi private di origine e indirizzo di destinazione</p></figcaption></figure>

### 2. Attiva, se serve, il gas anticipato

Se un portafoglio di origine ha solo token e non ha moneta principale per il gas, attiva "Anticipa il gas da un portafoglio esterno". Il portafoglio che anticipa manda all'origine solo la moneta principale necessaria, l'origine firma da sé le transazioni e la chiave privata non passa a chi anticipa.

### 3. Imposta i criteri di scansione e scansiona

* **Migra solo valore ≥ (U)**: 0 significa tutto; i token senza quotazione non entrano nel filtro.
* **Quanto BNB lasciare al portafoglio di origine**: 0 significa niente; se vuoi lasciare un po' di spiccioli, compila.
* **Token aggiuntivi**: quelli sfuggiti alla scansione si aggiungono incollando l'indirizzo del contratto.
* **Includi i token ad alto rischio**: per impostazione predefinita airdrop spazzatura e honeypot non vengono migrati; attivando l'opzione si sposta tutto.

Clicca "Scansiona gli asset": la pagina elenca token, saldi, decimali e commissione di servizio.

<figure><img src="../../.gitbook/assets/en-wallet-migrate-scan.png" alt=""><figcaption><p>Dopo la scansione controlla la lista degli asset</p></figcaption></figure>

### 4. Controlla la lista e migra

Verifica voce per voce gli asset da spostare; i token ad alto rischio sono esclusi per impostazione predefinita, rimettili solo dopo averli controllati. Confermato tutto, firma come indicato in pagina: prima i token, la moneta principale per ultima.

## Risultati e cose da sapere

* Ogni asset costa una transazione e la commissione di servizio si paga sul numero di token; la moneta nativa si trasferisce per ultima, così le transazioni precedenti hanno sempre gas a sufficienza.
* La scansione elenca i token con cui l'indirizzo è entrato in contatto e la lista viene poi verificata on-chain voce per voce; quelli mancanti si aggiungono a mano con l'indirizzo del contratto.
* Le chiavi private firmano solo nel browser, in locale, e non vengono caricate; usa portafogli dedicati alla migrazione e cambiali subito dopo.
* I token ad alto rischio non vengono migrati per impostazione predefinita: con quelli dubbi fai prima una prova con importi piccoli.

## Domande frequenti

### D: Come vengono trovati gli asset?

**R:** Un servizio di indicizzazione restituisce i token con cui l'indirizzo è entrato in contatto e la lista viene poi verificata on-chain voce per voce; quelli mancanti si aggiungono incollando l'indirizzo del contratto.

### D: Posso scegliere quali token migrare?

**R:** Sì, ogni riga si può spuntare; i token ad alto rischio sono esclusi per impostazione predefinita e si rimettono solo dopo averli controllati.

### D: È una transazione o più di una?

**R:** Una per asset, con commissione di servizio sul numero di token; la moneta nativa si trasferisce per ultima.

### D: Il portafoglio di origine non ha BNB per il gas, cosa faccio?

**R:** Attiva "Anticipa il gas da un portafoglio esterno" e usa un portafoglio fornito per anticipare all'origine solo la moneta principale necessaria.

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
