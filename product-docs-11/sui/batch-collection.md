---
description: "Raccolta in blocco su Sui: sposta gli asset di più portafogli su un unico indirizzo."
---

# Raccolta in blocco Sui

La modalità "molti-a-uno" della distribuzione in blocco di GTokenTool serve a raccogliere gli asset di **più portafogli** su **un unico indirizzo di destinazione**. Importi le chiavi private dei portafogli di origine, indichi dove raccogliere e l'operazione parte in blocco: comodo per recuperare SUI o token sparsi su vari portafogli.

La commissione di servizio è di **0,1 SUI per portafoglio di origine**, il gas di rete è a parte. Ogni portafoglio di origine deve avere almeno 0,102 SUI (0,1 di commissione + 0,002 di gas), altrimenti viene saltato.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Installa Sui Wallet (oggi si chiama Slush): [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Le chiavi private dei portafogli da raccogliere (una per riga).
3. L'indirizzo di destinazione della raccolta (tutti gli asset dei portafogli di origine arrivano lì).
4. Un po' di SUI su ogni portafoglio di origine per gas e commissione.

## Procedura

### 1. Apri la pagina molti-a-uno

Raccolta in blocco: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)

In alto a destra controlla che la rete sia "Mainnet"; puoi anche arrivare qui dalle altre modalità nel pannello "Questo modulo" a destra.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Collegamento del portafoglio in alto a destra"><figcaption><p>In alto a destra controlla la Mainnet e clicca "Collega portafoglio"</p></figcaption></figure>

### 2. Scegli il token e indica dove raccogliere

* **Token**: SUI oppure il token specifico da raccogliere;
* **Indirizzo di destinazione**: qui arrivano gli asset di tutti i portafogli;
* **Quantità per portafoglio**: se la lasci vuota viene raccolto tutto; con SUI nativo il gas viene prima dedotto.

<figure><img src="../.gitbook/assets/en-sui3-sweep-settings.png" alt="Impostazioni di raccolta"><figcaption><p>Impostazioni: token, indirizzo di destinazione e quantità per portafoglio</p></figcaption></figure>

### 3. Controlla la commissione

La commissione si paga per portafoglio di origine (0,1 SUI ciascuno) e viaggia insieme alla transazione di raccolta di quel portafoglio. La pagina mostra il totale previsto; i portafogli senza saldo sufficiente, saltati o falliti non vengono addebitati.

<figure><img src="../.gitbook/assets/en-sui3-sweep-fee.png" alt="Commissione di servizio"><figcaption><p>Commissione: 0,1 SUI per portafoglio di origine</p></figcaption></figure>

### 4. Importa i portafogli di origine

In "Importa portafogli di origine" incolla una chiave privata per riga, oppure carica un file; sono accettati formati `suiprivkey…`, Base64 e Hex. Le chiavi servono solo in memoria locale per firmare: non vengono caricate né salvate nella memoria del browser.

<figure><img src="../.gitbook/assets/en-sui3-sweep-import.png" alt="Importazione dei portafogli di origine"><figcaption><p>Portafogli di origine: le chiavi private si usano solo per la firma locale</p></figcaption></figure>

### 5. Avvia la raccolta

Clicca "Avvia raccolta": la firma e l'invio avvengono in locale, lotto per lotto. La pagina mostra quanti portafogli ha riconosciuto e l'esito dell'esecuzione.

## Risultato e cose da sapere

* A raccolta riuscita il saldo dell'indirizzo di destinazione aumenta e le transazioni si trovano su Suiscan.
* La commissione è di **0,1 SUI per portafoglio di origine**; ogni portafoglio deve avere almeno 0,102 SUI, altrimenti viene saltato.
* Con SUI nativo il gas viene simulato e sottratto con precisione, così il portafoglio di origine resta a zero.
* Pagano solo i portafogli per cui è partita davvero la transazione di raccolta: saldo insufficiente, portafogli saltati e fallimenti non costano nulla.
* Le chiavi private restano in locale, ma conviene comunque usare portafogli temporanei dedicati e fare prima una prova con importi piccoli.

## Domande frequenti

### D: Dopo la raccolta il portafoglio di origine resta a zero?

**R:** Con SUI nativo il gas viene simulato e sottratto con precisione: l'obiettivo è svuotare del tutto il portafoglio di origine.

### D: Perché alcuni portafogli vengono saltati?

**R:** Perché hanno meno di 0,102 SUI (commissione + gas). Ricarica il saldo e riprova.

### D: Le chiavi private vengono caricate?

**R:** No. Restano nella memoria di questa pagina e servono solo alla firma locale: non vengono inviate né salvate nella memoria del browser.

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
