---
description: Consultare i dati del token, trasferire, coniare, bruciare, aggiornare i metadati e rinunciare alla proprietà.
---

# Gestire il token TON (consultare, trasferire, coniare, bruciare, rinunciare alla proprietà)

La pagina di gestione token elenca i Jetton che il portafoglio possiede o amministra; entrando nel dettaglio vedi saldo, supply totale, amministratore e metadati. Da lì puoi anche trasferire, coniare, bruciare, aggiornare i metadati e rinunciare alla proprietà: conio e rinuncia costano 2 TON di commissione di servizio ciascuno, il gas è a parte.

## Preparativi

1. Un portafoglio Tonkeeper ([Installare il portafoglio Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Il portafoglio che possiede o amministra il token; per la sola consultazione non serve collegare nulla.
3. Nome, simbolo o indirizzo del contratto principale del Jetton.
4. Conio e rinuncia costano 2 TON di commissione ciascuno; trasferimento, burn e aggiornamento dei metadati richiedono solo il gas on-chain, fa fede la schermata di conferma del portafoglio.

## Procedura

### 1. Apri Gestione token e collega il portafoglio

Apri la pagina: [https://ton.gtokentool.com/management](https://ton.gtokentool.com/management)

Clicca "Collega portafoglio" in alto a destra, scegli Tonkeeper e conferma. Dopo il collegamento la pagina elenca i Jetton posseduti o amministrati dal portafoglio.

<figure><img src="../.gitbook/assets/ton-manage-list-2026-12.png" alt="Elenco dei token gestiti"><figcaption><p>Gestione token: elenco, ricerca e apertura del token</p></figcaption></figure>

### 2. Trova il token

* **Dall'elenco:** dopo aver collegato il portafoglio cerca il token per nome, simbolo o saldo nell'"Elenco dei token" e clicca per aprire il dettaglio.
* **Per indirizzo:** incolla l'indirizzo del contratto principale del Jetton nel campo di ricerca e clicca "Apri": puoi vedere i dati del token anche senza collegare il portafoglio.

### 3. Consulta i dati del token

La pagina di dettaglio mostra nome, simbolo, supply totale, numero di indirizzi possessori, decimali, indirizzo dell'amministratore e stato dei metadati. L'amministratore vede anche le voci "Conia", "Modifica token" e "Rinuncia alla proprietà"; il riquadro "Il mio portafoglio" a destra permette di trasferire direttamente.

<figure><img src="../.gitbook/assets/ton-manage-token-2026-12.png" alt="Pagina di dettaglio del token"><figcaption><p>Riquadro rosso: conia, modifica token, rinuncia alla proprietà</p></figcaption></figure>

### 4. Trasferisci

Nel riquadro "Il mio portafoglio" a destra compila:

* **Indirizzo del destinatario**: gli indirizzi TON hanno più versioni, controlla l'indirizzo completo;
* **Importo**: secondo i decimali del token; la pagina mostra il saldo disponibile.

Clicca "Trasferisci" e conferma in Tonkeeper. Il trasferimento costa solo il gas on-chain, la piattaforma non addebita nulla.

<figure><img src="../.gitbook/assets/ton-manage-transfer-2026-12.png" alt="Trasferimento del token"><figcaption><p>Riquadro rosso: destinatario e importo, poi confermi e clicchi "Trasferisci"</p></figcaption></figure>

### 5. Operazioni da amministratore

La pagina di dettaglio mostra solo le voci consentite dai permessi del portafoglio collegato. Se non sei amministratore, conio, modifica token e rinuncia alla proprietà non compaiono.

#### Coniare

Clicca "Conia" in alto e inserisci la quantità aggiuntiva: la pagina indica 2 TON di commissione di servizio, gas a parte. Clicca "Invia" e conferma nel portafoglio: la supply totale aumenta.

<figure><img src="../.gitbook/assets/ton-manage-mint-2026-12.png" alt="Conio di token"><figcaption><p>Conio: inserisci la quantità, 2 TON di commissione di servizio</p></figcaption></figure>

#### Aggiornare i metadati

Clicca "Modifica token" per sostituire il logo e cambiare nome completo, simbolo e descrizione. Controlla i dati, clicca "Salva" e conferma la transazione nel portafoglio.

<figure><img src="../.gitbook/assets/ton-manage-edit-2026-12.png" alt="Modifica del token"><figcaption><p>Modifica token: sostituisci il logo, cambia nome, simbolo e descrizione</p></figcaption></figure>

#### Rinunciare alla proprietà

Clicca "Rinuncia alla proprietà" accanto all'indirizzo dell'amministratore: la finestra elenca cosa non sarà più possibile fare, cioè modificare il logo, coniare altri token e cambiare nome e descrizione. Conferma e clicca "Rinuncia": 2 TON di commissione di servizio, gas a parte, operazione irreversibile.

<figure><img src="../.gitbook/assets/ton-manage-revoke-2026-12.png" alt="Rinuncia alla proprietà"><figcaption><p>Rinuncia alla proprietà: dopo la conferma non si torna indietro</p></figcaption></figure>

#### Bruciare

Il burn riduce la supply del token e costa solo il gas on-chain; controlla quantità e contratto del token prima di firmare.

## Risultato e cose da sapere

* A trasferimento o operazione riuscita si aggiornano saldo, supply totale e stato dell'amministratore nella pagina di dettaglio, e puoi verificare la transazione su un explorer TON.
* Conio e rinuncia alla proprietà costano 2 TON di commissione ciascuno; le altre operazioni solo il gas on-chain, fa fede la schermata di conferma del portafoglio.
* Dopo la rinuncia l'amministratore risulta "proprietà rinunciata" e non è più possibile coniare, modificare i dati o riprendere i permessi.
* Trasferimento, burn e rinuncia sono irreversibili: controlla indirizzo, quantità e contratto del token prima di firmare.

## Domande frequenti

### D: Nella pagina di gestione non vedo il token che ho creato?

**R:** Controlla di aver collegato il portafoglio che ha creato o possiede quel token; in alternativa incolla l'indirizzo del contratto principale del Jetton e clicca "Apri" per entrare nel dettaglio.

### D: Quanto costano conio e rinuncia alla proprietà?

**R:** 2 TON di commissione di servizio ciascuno, più il gas on-chain; fa fede l'importo nella schermata di conferma del portafoglio.

### D: Dopo aver rinunciato alla proprietà posso ancora modificare i dati del token?

**R:** No. La rinuncia è irreversibile: dopo non puoi più coniare né cambiare nome, simbolo, descrizione e logo.

### D: Il trasferimento ha una commissione di piattaforma?

**R:** No, la piattaforma addebita solo il gas on-chain. Controlla destinatario e quantità e conferma nel portafoglio.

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
