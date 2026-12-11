---
description: "Generatore di indirizzi vanity per contratti: scansiona i salt CREATE2 per ottenere prefissi e suffissi su misura e vedere il risultato prima del deploy."
---

# Indirizzo vanity per contratti

Nota: installa prima l'estensione del portafoglio MetaMask, guida: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

## Preparativi

* Prepara l'indirizzo del portafoglio che farà il deploy e i parametri della factory (fa fede quanto mostrato in pagina).
* Decidi il prefisso o il suffisso che vuoi nell'indirizzo.
* La scansione degli indirizzi vanity avviene in locale ed è gratuita.

## Passaggi

### 1. Apri lo strumento e connetti il portafoglio

Apri lo [strumento di indirizzi vanity per contratti](https://gtokentool.com/tool/vanity?chainId=56), connetti il portafoglio e controlla la rete.

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>Dopo la connessione entri nello strumento di indirizzi vanity per contratti</p></figcaption></figure>

### 2. Imposta prefisso e suffisso e avvia la scansione

Inserisci il prefisso o il suffisso desiderato e clicca per avviare la scansione: il calcolo avviene in locale ed è gratuito.

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption><p>undefined</p></figcaption></figure>

### 3. Copia il bytecode e fai il deploy

Trovato un indirizzo che ti piace, copia il bytecode mostrato dalla pagina e usalo nello strumento di deploy (il deploy richiede comunque il gas).

## Risultati e cose da sapere

* Lo strumento scansiona i salt CREATE2 e genera un indirizzo di contratto con il prefisso o suffisso scelto; cambia solo l'indirizzo, non la logica del contratto.
* La scansione è locale e non ha commissioni di piattaforma; più lunga è la condizione, più tempo richiede.
* Trovato il risultato, riporta salt e indirizzo nella pagina di creazione del contratto e fai il deploy.
* Se la condizione è troppo lunga e non trova nulla, accorcia prefisso o suffisso oppure prova un'altra combinazione.

## Domande frequenti

### D: Lo strumento vanity è a pagamento?

**R:** È gratuito, consuma solo calcolo locale.

### D: Posso impostare sia prefisso sia suffisso?

**R:** Dipende dai campi supportati dalla pagina; più lunga è la condizione, più la scansione dura.

### D: Come lo uso dopo averlo generato?

**R:** Riporta salt e indirizzo nella pagina di creazione del contratto corrispondente.

### D: Trova sempre un indirizzo?

**R:** Più lunga è la condizione, più è difficile: se non trova nulla puoi accorciare prefisso o suffisso o cambiare condizione.
