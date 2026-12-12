---
description: Raccogli in un clic BNB o token BEP20 da più portafogli su un unico indirizzo principale, per gestire gli asset in modo ordinato.
---

# Raccolta in blocco

**Lo strumento di raccolta in blocco di GTokenTool** serve a concentrare in un clic gli asset presenti su più portafogli. Supporta **raccolta per singolo asset, importazione delle chiavi private di più indirizzi ed esecuzione completamente automatica**: asset sparsi vengono riuniti in un attimo. Il vantaggio è una gestione dei fondi più semplice, con un'efficienza molto più alta e una soglia d'uso bassissima. È pensato per **investitori Web3, chi lavora con gli airdrop e team che gestiscono capitali** con molti portafogli secondari: lo strumento indispensabile per ottimizzare la matrice di portafogli e recuperare i fondi.

## Tutorial video

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## Preparativi

* Prepara le chiavi private dei portafogli di origine, una per riga.
* Prepara l'indirizzo di destinazione e l'asset da raccogliere.
* Lascia in ogni portafoglio di origine un po' di moneta nativa per il gas.

## Passaggi

### 1. Compila le impostazioni di raccolta

Apri [Raccolta in blocco](https://gtokentool.com/collection?chainId=56): con l'indirizzo del token vuoto si raccoglie la moneta nativa; inserisci l'indirizzo di destinazione in "Raccogli verso" e, se lasci vuoto "Quanto trasferire da ogni portafoglio", viene trasferito tutto lasciando il necessario per il gas.

<figure><img src="../.gitbook/assets/en-ft-sweep-settings.png" alt=""><figcaption><p>Indirizzo del token, destinazione della raccolta e quantità per portafoglio</p></figcaption></figure>

### 2. Importa i portafogli di origine

Una chiave privata per portafoglio, oppure separate da virgola o spazio. Le chiavi private restano solo nella memoria della pagina per la firma locale, non vengono caricate né salvate su disco; dopo l'importazione compaiono i portafogli riconosciuti e i saldi.

<figure><img src="../.gitbook/assets/en-ft-sweep-wallets.png" alt=""><figcaption><p>Dopo l'importazione compaiono i portafogli riconosciuti con i saldi</p></figcaption></figure>

### 3. Avvia la raccolta e conferma nel portafoglio

Controlla indirizzo di destinazione e numero di portafogli, poi clicca "Avvia la raccolta"; ogni portafoglio paga il proprio gas, e quelli con saldo insufficiente vengono saltati con il motivo indicato.

<figure><img src="../.gitbook/assets/en-ft-sweep-submit.png" alt=""><figcaption><p>Controlla e avvia la raccolta</p></figcaption></figure>

## Risultati e cose da sapere

* Lo strumento concentra su un unico indirizzo gli asset presenti su più portafogli di origine.
* Le chiavi private firmano solo in locale: usa portafogli secondari dedicati alla raccolta, non portafogli dove tieni asset a lungo termine.
* Prima di raccogliere fai una prova con importi piccoli per verificare asset e indirizzi.

## Domande frequenti

### D: Quali asset copre la raccolta in blocco?

**R:** Raccoglie BNB sulla chain BSC e qualsiasi token standard BEP20; per ogni operazione si sceglie un solo asset.

### D: Se sbaglio l'indirizzo posso recuperare gli asset?

**R:** Le transazioni on-chain sono irreversibili: una volta inviata, l'operazione non si annulla e non si modifica. Controlla con attenzione l'indirizzo di destinazione prima di procedere.

### D: Quanto costano le commissioni?

**R:** Sul sito EVM (BNB Chain, Ethereum, Base e altri) la raccolta in blocco non ha commissioni di servizio: paghi solo il gas on-chain di ogni portafoglio, quindi lascia un po' di moneta nativa in ognuno, altrimenti la transazione fallisce. Su Solana, TON, Sui e Tron la raccolta segue le tariffe dei rispettivi siti, vedi [Commissioni di servizio](../fu-wu-fei-yong.md).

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

