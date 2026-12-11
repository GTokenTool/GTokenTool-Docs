# Raccolta in blocco Tron

Lo strumento di raccolta in blocco di GTokenTool porta TRX o asset TRC-20 da più portafogli a un unico indirizzo: incolli le chiavi private dei portafogli di origine, imposti destinazione e importi e lo strumento firma e invia una transazione alla volta.

La commissione di servizio è di **2 TRX per ogni indirizzo raccolto**, l'energia di rete è a parte; se l'indirizzo di origine non ha energia, lo strumento ne noleggia prima **65.000**. Le chiavi private servono solo in memoria su questa pagina per la firma locale.

## Video tutorial

{% embed url="https://youtu.be/yYtEoT5L_wA" %}

## Preparativi

1. Un indirizzo di destinazione che riceve gli asset.
2. L'elenco delle chiavi private dei portafogli di origine, una per riga; meglio usare solo portafogli temporanei dedicati alla raccolta e non incollare la chiave del portafoglio principale.
3. Ogni portafoglio di origine paga da sé le spese di rete; gli indirizzi senza saldo sufficiente per la commissione vengono segnalati come anomali.
4. Per raccogliere TRC-20 serve l'indirizzo del contratto del token; per raccogliere TRX il campo va lasciato vuoto.

## Procedura

### 1. Apri la pagina di raccolta

Apri la pagina: [https://tron.gtokentool.com/collect](https://tron.gtokentool.com/collect)

La raccolta in blocco non richiede di collegare il portafoglio principale: gli asset arrivano dalle chiavi private che incolli e l'indirizzo di destinazione si compila a parte.

### 2. Imposta l'obiettivo della raccolta

* **Indirizzo del contratto del token**: vuoto per raccogliere TRX; con l'indirizzo del contratto TRC-20 raccogli quel token. Raccogliendo TRC-20 i TRX nel portafoglio non vengono toccati.
* **Raccogli verso**: l'indirizzo che riceve gli asset, dove arrivano tutti i portafogli di origine.
* **Quanto trasferire per portafoglio**: vuoto significa raccogliere **tutto il saldo** dell'asset; oppure indichi una quantità fissa.

Raccogliendo TRX, commissione di servizio e costo di banda vengono detratti dal portafoglio di origine.

<figure><img src="../.gitbook/assets/en-tron2-collect-target.png" alt="Impostazione della raccolta"><figcaption><p>Inserisci l'indirizzo di raccolta e quanto trasferire per portafoglio</p></figcaption></figure>

### 3. Importa i portafogli di origine

Nel campo delle chiavi private incolla le chiavi, una per riga; sono accettati anche separatori come virgola o spazio.

Le chiavi private restano in memoria su questa pagina e servono solo alla firma locale: non vengono caricate, non finiscono nella memoria del browser e non vengono inviate a nessun server. Inserisci solo portafogli temporanei dedicati alla raccolta, mai la chiave del portafoglio principale.

<figure><img src="../.gitbook/assets/en-tron2-collect-import.png" alt="Importazione dei portafogli di origine"><figcaption><p>Una chiave privata per riga: la firma avviene solo in locale</p></figcaption></figure>

### 4. Controlla costi e indirizzi anomali

* **Commissione di servizio**: 2 TRX per ogni indirizzo raccolto, con totale riassunto in pagina.
* **Energia di rete**: a parte. Se l'indirizzo di origine non ha energia, lo strumento ne noleggia prima 65.000; raccogliendo TRX questo costo viene addebitato al portafoglio di origine.

Gli indirizzi senza saldo sufficiente per la commissione vengono elencati come anomali e non vengono firmati.

<figure><img src="../.gitbook/assets/en-tron2-collect-fee.png" alt="Controllo dei costi"><figcaption><p>Controlla la commissione di 2 TRX per indirizzo e clicca "Avvia raccolta"</p></figcaption></figure>

### 5. Avvia la raccolta

Clicca "Avvia raccolta" e conferma come indicato. Le transazioni partono a gruppi di 5 e il controllo dei saldi avviene su 4 indirizzi in parallelo.

Con "Quanto trasferire per portafoglio" vuoto viene raccolto tutto il saldo; con una quantità fissa ogni portafoglio trasferisce solo quella e il resto rimane dov'è.

{% hint style="warning" %}
Se lasci vuoto l'importo, lo strumento porta via tutto quello che c'è nel portafoglio. Al primo utilizzo conviene provare con un portafoglio piccolo, verificare che destinazione e importi siano corretti, e solo dopo passare alla lista intera.
{% endhint %}

## Risultato e cose da sapere

* La commissione è di 2 TRX per ogni indirizzo raccolto, l'energia di rete è a parte.
* Raccogliendo TRC-20 i TRX nel portafoglio non vengono toccati; raccogliendo TRX si pagano commissione e costo di banda.
* "Quanto trasferire per portafoglio" vuoto significa tutto il saldo; con una quantità fissa il resto rimane sul portafoglio di origine.
* Se l'indirizzo di origine non ha energia lo strumento ne noleggia prima 65.000; raccogliendo TRX questo costo viene detratto dal portafoglio di origine.
* Le chiavi private restano in memoria su questa pagina e servono alla firma: non vengono inviate al server né salvate nella memoria del browser.

## Domande frequenti

### D: Le chiavi private vengono caricate?

**R:** No. Esistono solo nella memoria della pagina, la transazione viene costruita e firmata nel browser e in rete viaggia solo la transazione firmata.

### D: Perché conviene provare prima con un indirizzo piccolo?

**R:** Perché la raccolta muove asset reali con le chiavi che incolli. Una prova con un solo indirizzo piccolo serve a verificare destinazione e importi prima di lanciare l'intera lista.

### D: I 2 TRX a cosa servono?

**R:** Sono la commissione di servizio per raccogliere un indirizzo. L'energia di rete necessaria al trasferimento è un'altra voce, noleggiata al momento se l'indirizzo di origine non ne ha.

### D: Posso lasciare un po' di saldo?

**R:** Sì. In "Quanto trasferire per portafoglio" inserisci una quantità fissa: il resto rimane sul portafoglio di origine.

### D: Raccogliendo TRC-20 i TRX vengono trasferiti?

**R:** No. Raccogliendo TRC-20 si muove solo quel token; sono i TRX a essere toccati quando raccogli TRX.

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
