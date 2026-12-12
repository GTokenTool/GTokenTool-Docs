---
description: Come creare un token standard passo per passo, dalla scelta della rete al deploy. Il contratto non ha imposte sulle transazioni e funziona su 14 reti EVM.
---

# Token standard

Il token standard è il tipo più usato: contratto pulito, senza imposte sulle transazioni né meccanismi aggiuntivi, e appena finito il deploy funziona subito in portafoglio, sui DEX e sui block explorer. È disponibile su 14 reti EVM: campi e passaggi sono identici ovunque, cambiano solo lo standard del token e la commissione di deploy della piattaforma.

## Tutorial video

{% embed url="https://youtu.be/vVjm0lt3CGU" %}

Se ti servono imposte o dividendi, parti da [Confrontare i tipi di token](dai-bi-lei-xing.md); l'elenco delle reti con i relativi costi è in [Supporto multi-chain](../evm/start/duo-lian-zhi-chi.md).

## Preparativi

1. Un portafoglio EVM: MetaMask (la volpe) o un qualsiasi portafoglio da browser che supporti la rete di destinazione. Per l'installazione vedi [Come installare il portafoglio MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. La moneta nativa della rete di destinazione, per pagare la commissione di deploy e il gas on-chain. Su BSC serve BNB, su Ethereum / Base / Arbitrum ETH, sulle altre reti la rispettiva moneta nativa.
3. I dati del token: nome, simbolo, decimali (da 0 a 18, predefinito 18) e offerta totale. Decimali e offerta, una volta on-chain, non si cambiano più.
4. Indirizzo del proprietario: di default è il portafoglio connesso, ma puoi indicarne un altro; quell'indirizzo diventerà il proprietario del token.
5. Indirizzo del contratto: la pagina lo mostra già prima del deploy; se ne vuoi uno più facile da ricordare, prima di distribuire puoi passare a un indirizzo vanity.

## Passaggi

### 1. Scegli la rete e connetti il portafoglio

Apri la [pagina di creazione](https://www.gtokentool.com/tokenfactory?chainId=56) e scegli la rete dal menu in alto; puoi anche aprire direttamente la rete che ti serve aggiungendo `?chainId=` nella barra degli indirizzi.

Clicca "Connetti portafoglio" in alto a destra, nella finestra scegli **Injected** (portafoglio come estensione del browser, MetaMask per esempio) e controlla che la rete del portafoglio sia la stessa della pagina.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Scegli la rete dal menu in alto</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Scegli Injected quando connetti il portafoglio</p></figcaption></figure>

### 2. Scegli il token standard e compila i dati

In "Scegli il tipo di token" clicca **Token standard** e compila i dati di base:

* **Nome del token**: il nome completo, quello che si vede in portafoglio e sui siti di quotazioni, per esempio `GToken esempio`.
* **Simbolo del token**: la sigla, per esempio `GTD`, di solito 3–5 lettere maiuscole.
* **Decimali**: le cifre dopo la virgola, predefinite 18; con 18 la compatibilità è massima.
* **Offerta totale**: la quantità coniata in un'unica soluzione all'indirizzo del proprietario al momento del deploy.
* **Indirizzo del proprietario**: di default il portafoglio connesso, ma puoi indicarne un altro.

<figure><img src="../.gitbook/assets/en-bsc-form-2026-12.png" alt=""><figcaption><p>Compila i dati del token</p></figcaption></figure>

### 3. Controlla i costi e fai il deploy

Scorri fino alla sezione "Deploy":

* **L'indirizzo del contratto** è già generato e puoi usarlo così com'è; se ne vuoi uno più facile da ricordare clicca "Vuoi un indirizzo vanity?" e cambialo.
* Verifica che la "commissione di servizio per questo deploy" corrisponda alla rete scelta: le commissioni di rete del portafoglio sono a parte e fanno fede al momento della firma.

Clicca "Crea token", controlla nel portafoglio rete, commissione della piattaforma e gas, poi conferma e aspetta che la transazione vada on-chain. Se il portafoglio non è ancora connesso, il pulsante ti invita a connetterlo.

<figure><img src="../.gitbook/assets/en-bsc-fee-2026-12.png" alt=""><figcaption><p>Controlla la commissione e clicca "Crea token"</p></figcaption></figure>

### 4. Dopo il deploy

Appena la transazione è confermata, la pagina mostra l'indirizzo del nuovo contratto e l'accesso a "Gestione token": rinomina, mint aggiuntivo e le altre operazioni di gestione si fanno da lì.

Copia l'indirizzo del contratto e cercalo sul block explorer della rete per vedere il token e la transazione di deploy. Il nuovo token non compare da solo tra gli asset del portafoglio: devi aggiungerlo a mano con "Aggiungi token / Importa token", incollando l'indirizzo del contratto.

## Risultato e cose da sapere

* Il deploy è andato a buon fine se la pagina mostra l'indirizzo del contratto e il block explorer della rete lo trova.
* La commissione di deploy dipende da rete e tipo di token, il gas on-chain è a parte; l'importo esatto è quello nella schermata di conferma del portafoglio.
* Nome, simbolo, decimali, offerta totale e indirizzo del contratto non si cambiano più una volta on-chain: controlla prima di compilare.
* Un deploy fallito non addebita la commissione della piattaforma: se un parametro non va, l'avviso arriva prima della firma e la transazione non parte.
* Emettere il token è solo il primo passo: per comprarlo e venderlo devi creare la pool e aggiungere liquidità.

## Domande frequenti

### D: Quanto costa emettere un token standard su BSC?

**R:** 0.05 BNB di commissione di deploy, gas on-chain a parte; il totale è quello nella schermata di conferma del portafoglio. Per le altre reti vedi [Supporto multi-chain](../evm/start/duo-lian-zhi-chi.md).

### D: Come compilo decimali e offerta totale?

**R:** Quasi tutti i token usano 18 decimali, compatibili con portafogli, DEX ed exchange; l'offerta la scegli tu in base al piano. Dopo il deploy non si cambia né l'una né gli altri.

### D: Se il deploy fallisce pago la commissione della piattaforma?

**R:** No. Se un parametro non va, l'avviso arriva prima della firma e la transazione non parte.

### D: Appena creato posso già fare trading?

**R:** No. Il token standard è solo distribuito: per scambiarlo serve una pool di liquidità su un DEX.

### D: E per il logo o per rendere il codice open source?

**R:** Per il logo vedi [Come aggiungere un logo al token](../dai-bi-zen-me-shang-tou-xiang-logo.md); per la verifica open source vedi [Codice sorgente aperto del contratto](open-source.md).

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

