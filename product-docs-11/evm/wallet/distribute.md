---
description: Distribuisci il capitale di partenza attraverso più portafogli di passaggio, a lotti e con intervalli casuali, per spezzare il collegamento diretto tra i trasferimenti.
---

# Trasferimento anonimo

Il trasferimento anonimo manda il capitale di partenza da un indirizzo fornito a un gruppo di portafogli nuovi, ma non con un trasferimento diretto dallo stesso indirizzo a ogni portafoglio: il denaro passa per diversi indirizzi intermedi, con importi e pause randomizzati e una transazione separata per ogni indirizzo, così cade l'evidenza immediata del "tutto arriva da un solo trasferimento".

Tre passaggi: generi i portafogli di passaggio → invii i fondi → controlli l'avanzamento.

## Preparativi

1. La pagina degli strumenti portafoglio: [https://www.gtokentool.com/wallet/distribute?chainId=56](https://www.gtokentool.com/wallet/distribute?chainId=56).
2. La chiave privata del portafoglio che paga, con BNB sufficiente per importo inviato, commissione di servizio e gas di ogni passaggio.
3. Gli indirizzi che devono ricevere il capitale di partenza.
4. Il numero di passaggi intermedi: di solito 1–5; con importi alti e più prudenza puoi aumentare, ma ogni passaggio in più costa gas e tempo.

## Passaggi

### 1. Genera i portafogli di passaggio

Nel passaggio 01 indica quanti passaggi intermedi servono e clicca "Genera 1 passaggio" o genera in base alla quantità. I portafogli di passaggio vengono creati in locale, non serve prepararli prima.

<figure><img src="../../.gitbook/assets/en-wallet-distribute-step1.png" alt=""><figcaption><p>Passaggio 01: indica la quantità e genera i portafogli di passaggio</p></figcaption></figure>

Dopo la generazione la pagina mostra la frase di recupero. Verifica di averla salvata offline, spunta "Ho salvato la frase di recupero" e passa al punto successivo.

<figure><img src="../../.gitbook/assets/en-wallet-distribute-generated.png" alt=""><figcaption><p>Salva la frase di recupero dopo aver generato i portafogli di passaggio</p></figcaption></figure>

### 2. Invia i fondi

Nel passaggio 02 compila:

* **Chiave privata del portafoglio che paga**: l'indirizzo che oggi tiene il denaro.
* **Importo da inviare**: quanto esce da quel portafoglio; con "Invia tutto" il portafoglio viene svuotato.
* **Indirizzo di arrivo**: il portafoglio o l'indirizzo di deposito dell'exchange che riceve i fondi alla fine.

La pagina mostra gas dei passaggi, commissione di servizio, gas del portafoglio che paga e importo stimato in arrivo.

<figure><img src="../../.gitbook/assets/wallet-distribute-step2.png" alt=""><figcaption><p>Passaggio 02: indica portafoglio che paga, importo e indirizzo di arrivo</p></figcaption></figure>

### 3. Controlla l'avanzamento

Clicca "Avvia l'invio" e conferma transazione per transazione come indicato in pagina. Nel passaggio 03 vedi l'avanzamento e lo stato di ogni passaggio.

## Risultati e cose da sapere

* Ogni indirizzo di passaggio in più costa 0,0001 BNB, più il gas di ogni passaggio; sulle altre chain la commissione è 0,0001 nella moneta principale.
* Più passaggi rendono più difficile ricostruire il percorso, ma tutto diventa più lento e più caro; di solito 1–5 bastano.
* Riduce solo il collegamento "trasferimento diretto": on-chain l'anonimato assoluto non esiste, e orari e abitudini sugli importi possono comunque essere analizzati.
* La frase di recupero dei passaggi va salvata offline; se la perdi un'interruzione può non essere recuperabile e i fondi possono restare fermi sugli indirizzi di passaggio.

## Domande frequenti

### D: Garantisce che non sia tracciabile?

**R:** No. Riduce il collegamento diretto più evidente, ma le analisi on-chain possono comunque raggruppare gli indirizzi usando altre caratteristiche.

### D: Quanti livelli di passaggio servono?

**R:** Di solito un livello basta: i fondi entrano nel passaggio e da lì vengono distribuiti. Più livelli significano più tempo e più costi.

### D: Come si calcola il costo?

**R:** 0,0001 BNB per ogni indirizzo di passaggio, più il gas di ogni passaggio; sulle altre chain 0,0001 nella moneta principale.

### D: Cosa succede se perdo la frase di recupero?

**R:** Dopo un'interruzione l'operazione può non proseguire e i fondi possono restare sugli indirizzi di passaggio. Salvala offline subito dopo la generazione, non lasciarla solo nel browser.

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
