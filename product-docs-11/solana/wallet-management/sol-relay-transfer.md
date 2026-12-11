---
description: Invia SOL attraverso più indirizzi di trasferimento intermedio generati in locale; 0.0001 SOL per indirizzo intermedio.
---

# Trasferimento intermedio SOL

Il **trasferimento intermedio** di GTokenTool (nella barra laterale sta sotto **Strumenti in blocco**) manda SOL dal portafoglio pagatore all'indirizzo finale passando per diversi indirizzi intermedi generati in locale. È pensato per quei percorsi di trasferimento in cui vuoi ridurre il collegamento diretto tra mittente e destinatario.

La commissione è di **0.0001 SOL per indirizzo intermedio**. A questa si aggiungono circa **0.000005 SOL** di commissione di rete per ogni passaggio e, se vuoi, una mancia Jito (0.0001 di default, oppure 0.0003 veloce, 0.0008 ultra o un valore personalizzato). L'importo che arriva è più o meno: importo inserito − commissione × numero di passaggi − commissione di rete per passaggio − mancia Jito per passaggio.

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) oppure la chiave privata del pagatore.
2. L'indirizzo finale di ricezione (ricontrollalo più volte; non copiarlo da "trasferimenti recenti" sconosciuti).
3. SOL sufficienti sul portafoglio pagatore: capitale, commissione di servizio, commissioni di rete e mancia Jito.
4. Rete **Solana Mainnet**. Negli screenshot può non esserci una connessione reale: nell'uso vero scegli la mainnet.

## Procedura

### 1. Apri il trasferimento intermedio e scegli chi paga

Apri: [https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)

Il portafoglio pagatore può essere un **portafoglio** o una **chiave privata**. Dopo il collegamento o l'importazione puoi cliccare "Aggiorna".

<figure><img src="../../.gitbook/assets/en-solwal-relay-source.png" alt="Origine del pagamento"><figcaption><p>Chi paga: portafoglio o chiave privata; a destra il percorso del trasferimento</p></figcaption></figure>

### 2. Indica importo, numero di passaggi e indirizzo finale

* **Importo**: per esempio 0.1 SOL, come nel valore predefinito.
* **Portafoglio finale**: l'indirizzo di arrivo.
* **Numero di trasferimenti**: scorciatoie 10 / 50 / 100 / 200 / 500 oppure un valore personalizzato (è il numero di indirizzi intermedi).

Sotto vedi il GAS stimato, la commissione di servizio stimata e l'importo che dovrebbe arrivare. Assicurati che l'importo finale sia sufficiente: se è troppo piccolo la transazione può fallire.

<figure><img src="../../.gitbook/assets/en-solwal-relay-params.png" alt="Parametri del trasferimento"><figcaption><p>Importo, portafoglio finale e numero di trasferimenti</p></figcaption></figure>

### 3. Imposta la mancia Jito e il rollback (facoltativo)

Come mancia puoi scegliere 0.0001 (default), 0.0003 veloce, 0.0008 ultra o un valore tuo. Il "rollback della transazione" è disattivato per impostazione predefinita; attivandolo, in caso di fallimento non paghi il gas ma serve una mancia Jito più alta (la pagina indica almeno circa 0.0008 SOL dai test), quindi in genere conviene lasciarlo spento.

<figure><img src="../../.gitbook/assets/en-solwal-relay-tip.png" alt="Impostazioni avanzate"><figcaption><p>Rollback della transazione e mancia</p></figcaption></figure>

### 4. Genera i portafogli intermedi e salva la frase di recupero

Clicca "Genera portafogli intermedi": il percorso viene creato **in locale**.

{% hint style="danger" %}
Appena generati, scarica e salva offline la frase di recupero dei portafogli intermedi. La frase vale quanto la chiave privata. Se prosegui senza salvarla e il processo si interrompe, i fondi possono restare bloccati su un indirizzo intermedio e diventare difficili da recuperare. In caso di interruzione puoi anche usare "Hai già la frase di recupero? Riprendi operazione".
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solwal-relay-generate.png" alt="Generazione dei portafogli intermedi"><figcaption><p>Genera i portafogli intermedi; "Riprendi operazione" serve per i trasferimenti interrotti</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-relay-restore-modal.png" alt="Riprendere un'operazione interrotta"><figcaption><p>Riprendi un'operazione interrotta: incolla le 12/24 parole</p></figcaption></figure>

### 5. Controlla il percorso e avvia il trasferimento

Lo schema è: partenza → N indirizzi intermedi → arrivo. Verifica ancora che la frase di recupero sia salvata e che l'indirizzo di arrivo sia corretto, poi avvia e firma nel portafoglio. Riga dei costi: **0.0001 SOL per indirizzo**.

<figure><img src="../../.gitbook/assets/en-solwal-relay-path.png" alt="Percorso e stima dei costi"><figcaption><p>Percorso del trasferimento e stima dei costi</p></figcaption></figure>

{% hint style="info" %}
Lo strumento funziona in locale. Conserva offline la frase di recupero degli indirizzi intermedi: la piattaforma non ne tiene copia.
{% endhint %}

## Risultato e cose da sapere

* L'indirizzo finale riceve all'incirca la cifra stimata e su [Solscan](https://solscan.io) puoi seguire il percorso: l'operazione è conclusa.
* Le commissioni di rete effettive possono variare un po'.
* Se perdi la frase di recupero e l'operazione si interrompe, può non essere possibile riprendere né recuperare i fondi rimasti in mezzo.

## Domande frequenti

### D: In cosa è diverso da un trasferimento normale?

**R:** Un trasferimento normale va da A a B diretto; quello intermedio passa per più indirizzi generati in locale prima di arrivare a destinazione.

### D: Devo caricare SOL su ogni indirizzo intermedio?

**R:** No. Ci pensa lo strumento seguendo il percorso; assicurati solo che il portafoglio pagatore copra capitale e tutte le commissioni.

### D: E se si interrompe a metà?

**R:** Se hai salvato la frase di recupero puoi riprendere con "Hai già la frase di recupero? Riprendi operazione". Senza frase salvata il rischio è molto alto.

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
