# Generare portafogli Tron in blocco

Lo strumento di GTokenTool crea in una volta più indirizzi e chiavi private TRON: indichi la quantità, clicchi "Genera" e le coppie di chiavi nascono nel browser; la tabella elenca indirizzi e chiavi e puoi esportare tutto in XLSX. Comodo quando devi preparare portafogli secondari prima di un invio o di una raccolta in blocco.

Non c'è un limite al numero di portafogli per singola generazione; più è alto il numero, più tempo richiede. Un portafoglio nuovo parte con **0 TRX e 0 energia**: per poter inviare transazioni va prima rifornito di TRX.

## Preparativi

1. Meglio scollegare la rete prima di generare, per ridurre il rischio di esposizione delle chiavi in un ambiente connesso.
2. Decidi la quantità: nessun limite per singola operazione, ma con numeri alti il tempo cresce e se la pagina si blocca conviene procedere a lotti.
3. Prepara un supporto offline (chiavetta USB, computer non connesso...): il file esportato è in chiaro.
4. Tieni presente che il file esportato equivale al controllo dei portafogli: chi lo ottiene può muovere gli asset di quegli indirizzi.

## Procedura

### 1. Apri la pagina di generazione

Apri la pagina: [https://tron.gtokentool.com/wallet](https://tron.gtokentool.com/wallet)

Non serve collegare il portafoglio: basta indicare la quantità e generare.

<figure><img src="../.gitbook/assets/en-tron2-wallet-page.png" alt="Generazione portafogli in blocco"><figcaption><p>Generazione portafogli in blocco</p></figcaption></figure>

### 2. Indica la quantità

In "Numero di portafogli da generare" scrivi quanti portafogli vuoi: nessun limite per singola operazione.

### 3. Clicca genera

Clicca "Genera": le coppie di chiavi vengono create in pagina con numeri casuali locali, sullo stesso percorso secp256k1 di TronWeb, senza essere inviate a un server. Durante la generazione vedi "Generazione… x / totale" e la barra di avanzamento; con numeri alti puoi fermarti quando vuoi con "Stop" e i portafogli già creati restano. Al termine la tabella elenca indirizzo e chiave privata di ogni portafoglio.

<figure><img src="../.gitbook/assets/en-tron2-wallet-result.png" alt="Risultato della generazione"><figcaption><p>Risultato (nell'immagine le chiavi private sono mascherate)</p></figcaption></figure>

### 4. Esporta o copia

* **Download**: clicca "Download" per esportare tutto in XLSX, con le due colonne indirizzo e chiave privata.
* **Copia un singolo indirizzo**: clicca la cella dell'indirizzo in una riga e copi solo quello.

### 5. Conserva offline

Il contenuto esportato è in chiaro: trattalo come contanti. Tienilo su un dispositivo offline, non mandarlo in chat o su servizi cloud, e importa negli strumenti solo i portafogli che ti servono subito.

{% hint style="warning" %}
Il server non conserva alcuna informazione su questi portafogli. Se il file esportato si perde o viene esposto non c'è modo di recuperarlo o annullarlo: fai sempre il backup prima di usare i portafogli.
{% endhint %}

## Risultato e cose da sapere

* Indirizzi e chiavi private nascono nel tuo browser: la piattaforma non riceve le chiavi.
* L'XLSX esportato è in chiaro e contiene indirizzo e chiave privata: averlo equivale a controllare gli asset di quegli indirizzi.
* Un portafoglio nuovo parte da 0 TRX e 0 energia: prima di inviare o pagare commissioni va rifornito di TRX.
* Nessun limite per singola operazione; con numeri alti la generazione rallenta e occupa più memoria, quindi se la pagina si blocca conviene procedere a lotti.
* Durante la generazione vedi l'avanzamento e puoi fermarti quando vuoi: i portafogli già creati restano e si possono esportare.
* Meglio lavorare offline e mettere al sicuro il file esportato subito dopo.

## Domande frequenti

### D: I portafogli generati sono davvero miei?

**R:** Sì. Le coppie di chiavi vengono create nel tuo browser e non escono mai: chi ha il file esportato controlla gli asset di quegli indirizzi.

### D: Se perdo il file esportato posso recuperarlo?

**R:** No. Il server non conserva alcuna informazione su questi portafogli: perso il file, persi i portafogli.

### D: I portafogli nuovi hanno un saldo?

**R:** No. Partono da 0 TRX e 0 energia e serve prima un trasferimento di TRX per poter inviare.

### D: Quanti portafogli posso generare in una volta?

**R:** Non c'è un limite per singola operazione. Più il numero è alto, più la generazione è lenta e più memoria occupa: se la pagina si blocca conviene procedere a lotti.

### D: Le chiavi private vengono inviate al server?

**R:** No. Le coppie di chiavi nascono in locale nella pagina, il server della piattaforma non partecipa e non conserva chiavi private.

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
