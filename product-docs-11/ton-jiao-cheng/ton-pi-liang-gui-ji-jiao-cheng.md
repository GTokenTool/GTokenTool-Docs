---
description: Raccogliere in un unico indirizzo il TON o i Jetton presenti su più portafogli TON.
---

# Raccolta in blocco TON

Lo strumento di raccolta in blocco porta il TON o i Jetton di più portafogli su un unico indirizzo di incasso: incolli frasi di recupero o chiavi private dei portafogli di origine, imposti destinazione e importi e lo strumento firma e invia in locale, un portafoglio alla volta. Comodo per riportare sul portafoglio principale i saldi dei portafogli secondari.

Ogni pagina gestisce fino a **200** portafogli; ogni portafoglio raccolto con successo costa **0,02 TON** di commissione di servizio e il budget per le spese di rete è di circa **0,001 TON per portafoglio**. Le chiavi private restano nella memoria della pagina per la firma locale e non vengono caricate.

## Preparativi

1. Un indirizzo TON che riceve gli asset.
2. Frasi di recupero o chiavi private dei portafogli di origine, una per riga; meglio usare solo portafogli temporanei dedicati alla raccolta e non incollare la chiave del portafoglio principale.
3. Un po' di TON su ogni portafoglio di origine per le spese di rete; raccogliendo TON lo strumento lascia da parte automaticamente un po' di gas.
4. Per raccogliere Jetton serve l'indirizzo del contratto principale del token; per raccogliere TON si lascia vuoto.

## Procedura

### 1. Apri la pagina di raccolta in blocco

Apri la pagina: [https://ton.gtokentool.com/collection](https://ton.gtokentool.com/collection)

La raccolta in blocco non richiede di collegare il portafoglio principale: gli asset arrivano dai portafogli che incolli e l'indirizzo di destinazione si compila a parte.

<figure><img src="../.gitbook/assets/ton-batch-collect-open-2026-12.png" alt="Impostazioni di raccolta"><figcaption><p>Voce delle impostazioni di raccolta</p></figcaption></figure>

### 2. Imposta l'obiettivo della raccolta

* **Indirizzo del contratto del token**: vuoto per raccogliere TON; con l'indirizzo del contratto principale del Jetton raccogli quel token.
* **Raccogli verso**: l'indirizzo che riceve gli asset, dove arrivano tutti i portafogli di origine selezionati.
* **Quanto trasferire per portafoglio**: vuoto significa raccogliere **tutto il saldo** dell'asset; in alternativa indichi una quantità fissa.
* **Asset da raccogliere**: la pagina mostra se stai raccogliendo TON o un Jetton e la commissione prevista.

Raccogliendo TON, commissione di servizio e gas di rete vengono detratti dal portafoglio di origine; con la raccolta totale l'ultima transazione porta via il saldo residuo, così il portafoglio di origine resta a zero.

<figure><img src="../.gitbook/assets/ton-batch-collect-target-2026-12.png" alt="Impostazione della raccolta"><figcaption><p>Riquadro rosso: inserisci l'indirizzo di raccolta</p></figcaption></figure>

### 3. Importa i portafogli di origine

In "Importa portafogli di origine" incolla frasi di recupero o chiavi private, una per riga. Le chiavi restano nella memoria della pagina e servono alla firma locale: non vengono caricate, non finiscono su disco e non vengono inviate a nessun server.

Dopo l'importazione la pagina mostra "N portafogli riconosciuti" e "N portafogli eseguibili", con l'elenco di indirizzo, versione del portafoglio e saldo. Nelle immagini sono visibili solo il risultato del riconoscimento e l'elenco, mai le frasi di recupero.

I portafogli nuovi possono risultare "non attivati": la prima raccolta li deploya e li attiva, quindi serve TON sufficiente per il primo deploy e per il gas, e la pagina indica il saldo minimo.

<figure><img src="../.gitbook/assets/ton-batch-collect-wallets-2026-12.png" alt="Importazione dei portafogli di origine"><figcaption><p>Riquadro rosso: portafogli riconosciuti ed eseguibili; sotto l'elenco</p></figcaption></figure>

### 4. Controlla i costi e avvia la raccolta

* **Commissione di servizio**: 0,02 TON per portafoglio raccolto con successo;
* **Budget spese di rete**: circa 0,001 TON per portafoglio;
* La commissione si applica solo ai portafogli raccolti davvero; gli indirizzi anomali non vengono addebitati.

Verificati indirizzo di destinazione, numero di portafogli eseguibili e totale commissioni, clicca "Avvia raccolta": lo strumento firma e invia portafoglio per portafoglio e alla fine mostra il risultato di ognuno.

<figure><img src="../.gitbook/assets/ton-batch-collect-ready-2026-12.png" alt="Avvio della raccolta"><figcaption><p>Riquadro rosso: controlla i costi sopra e clicca "Avvia raccolta"</p></figcaption></figure>

## Risultato e cose da sapere

* Se la pagina segnala successo e il saldo dell'indirizzo di destinazione aumenta, la raccolta di quel portafoglio è completata.
* Ogni pagina gestisce fino a 200 portafogli; oltre conviene procedere a più riprese.
* Ogni portafoglio raccolto con successo costa 0,02 TON di commissione, il gas di rete è a parte; i portafogli falliti non pagano la commissione.
* Con la raccolta totale del TON il portafoglio di origine resta a zero; se vuoi conservare un po' di gas inserisci una quantità fissa in "Quanto trasferire per portafoglio".
* Le chiavi private restano in locale, ma è comunque meglio usare portafogli temporanei dedicati e fare prima una prova su pochi portafogli.

## Domande frequenti

### D: Le chiavi private vengono caricate?

**R:** No. Restano nella memoria della pagina e servono solo alla firma locale: non vengono caricate, non finiscono su disco e non vengono inviate al server.

### D: Perché alcuni portafogli non vengono raccolti?

**R:** Le cause più comuni sono saldo insufficiente per commissione e gas, indirizzo o chiave in formato errato e congestione della rete. Sistema gli indirizzi anomali e riprova.

### D: I 0,02 TON a cosa servono?

**R:** Sono la commissione di servizio per ogni portafoglio raccolto con successo; il gas di rete è a parte e i portafogli falliti non pagano nulla.

### D: Posso lasciare un po' di saldo sul portafoglio di origine?

**R:** Sì. In "Quanto trasferire per portafoglio" inserisci una quantità fissa: lo strumento trasferisce solo quella e il resto resta sul portafoglio di origine.

### D: Raccogliendo Jetton il TON viene trasferito?

**R:** Il TON non viene movimentato, ma ogni portafoglio di origine ne ha comunque bisogno per pagare il gas di rete.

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
