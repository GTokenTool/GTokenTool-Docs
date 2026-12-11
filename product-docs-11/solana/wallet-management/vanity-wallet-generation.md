---
description: Genera in locale indirizzi Solana vanity con prefisso o suffisso personalizzato, senza commissioni.
---

# Generare un portafoglio vanity Solana

Lo strumento **Genera indirizzo vanity** di GTokenTool cerca in locale un indirizzo Solana con il prefisso e/o il suffisso che scegli. Puoi decidere se distinguere maiuscole e minuscole e quanti thread usare: comodo per indirizzi di incasso legati al brand o per indirizzi facili da riconoscere a colpo d'occhio.

La commissione di servizio è **zero**. L'alfabeto è Base58 (58 caratteri) e **non comprende** `0`, `O`, `I`, `l`.

## Video tutorial

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## Preparativi

1. Un computer, meglio con browser desktop: più thread usi, più potenza richiede.
2. Facoltativo: un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) per importare poi la chiave privata generata.
3. Lo strumento **non richiede di collegare un portafoglio**. Basta scegliere la rete **Solana Mainnet**.
4. Prefisso e suffisso vanno tenuti corti: ogni carattere in più allunga i tempi in modo esponenziale.

## Procedura

### 1. Apri la pagina di generazione vanity

Apri: [https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)

Verifica in alto a destra la lingua e la rete **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-header.png" alt="Pagina di generazione indirizzo vanity"><figcaption><p>Generazione indirizzo vanity (Base58, 58 caratteri)</p></figcaption></figure>

### 2. Compila prefisso, suffisso e opzioni

* **Prefisso vanity** / **Suffisso vanity**: compila ciò che ti serve; puoi usarne uno solo o entrambi (se li compili entrambi, l'indirizzo deve corrispondere a tutti e due).
* **Distinguere maiuscole e minuscole**: di default è "No"; passa a "Sì" se ti serve la corrispondenza esatta.
* **Numero di thread**: 1 / 4 / 8 / 16, default 1. Se la macchina regge, aumentali per accelerare la ricerca.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-pattern.png" alt="Prefisso e suffisso"><figcaption><p>Inserimento di prefisso e suffisso</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-vanity-case-sensitive.png" alt="Attivare la distinzione tra maiuscole e minuscole"><figcaption><p>"Distinguere maiuscole e minuscole" impostato su "Sì"</p></figcaption></figure>

{% hint style="warning" %}
Non usare i caratteri esclusi da Base58: `0`, `O`, `I`, `l`. Con troppi caratteri personalizzati la ricerca può non trovare nulla per molto tempo.
{% endhint %}

### 3. Genera e salva la chiave privata

Clicca "Genera": la pagina mostra quante combinazioni ha provato, la velocità, la difficoltà e il tempo stimato. Quando trova una corrispondenza **salva subito la chiave privata**, poi importala in Phantom o in un altro portafoglio. Per interrompere clicca "Stop".

<figure><img src="../../.gitbook/assets/en-solwal-vanity-generate.png" alt="Generazione e interruzione"><figcaption><p>Numero di thread e pulsanti "Genera / Stop"</p></figcaption></figure>

{% hint style="danger" %}
La chiave privata è il controllo totale sugli asset. Fai un backup offline e non inviare screenshot nelle chat: se la perdi, non si recupera. Un indirizzo vanity attira più attenzione, quindi va custodito con ancora più cura.
{% endhint %}

## Risultato e cose da sapere

* Quando escono l'indirizzo scelto e la sua chiave privata, la generazione è riuscita.
* Non c'è commissione di servizio; dopo l'importazione nel portafoglio servono comunque SOL per le operazioni on-chain.
* La sicurezza crittografica è quella di un portafoglio normale, ma un vanity è un bersaglio più evidente per phishing e ingegneria sociale.

## Domande frequenti

### D: Un vanity è sicuro come un portafoglio normale?

**R:** L'algoritmo è lo stesso. Il vanity però è più riconoscibile, quindi custodisci la chiave privata con più rigore.

### D: Si paga qualcosa?

**R:** La generazione locale su GTokenTool è gratuita. Diffida dei servizi che promettono un vanity "in pochi secondi" a pagamento.

### D: Posso usare qualsiasi carattere?

**R:** No. Deve rispettare Base58, quindi niente `0`, `O`, `I`, `l`.

### D: Se perdo la chiave privata posso recuperarla?

**R:** No. Nessun servizio centrale conserva la tua chiave: se sparisce, è persa per sempre.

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
