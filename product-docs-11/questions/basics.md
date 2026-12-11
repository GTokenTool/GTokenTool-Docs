---
description: "Cosa significa creare un token, quale chain scegliere, se serve scrivere codice: i concetti da chiarire prima della prima emissione."
---

# Concetti di base

Cosa significa creare un token, quale chain scegliere, se serve scrivere codice: i concetti da chiarire prima del primo token. Per i passaggi operativi, vedi i tutorial delle singole funzioni.

## Tutorial correlati

- [Panoramica delle funzioni](../functions.md)
- [Supporto multi-chain](../evm/start/duo-lian-zhi-chi.md)
- [Confrontare i tipi di token](../chuang-jian-dai-bi/dai-bi-lei-xing.md)

Questa sezione si concentra sui concetti chiave e sulla logica di fondo dell'emissione, per aiutare chi parte da zero a costruirsi un quadro corretto ed evitare gli errori che nascono dalla confusione tra i termini. Le domande principali sono:

### 1. Quando parliamo di "creare un token", cosa intendiamo esattamente?

* **Creare un token:** significa creare un Token su una blockchain. Il nome e la quantità li decidi tu: sei tu il fondatore di quella moneta.

### 2. Su quale chain conviene iniziare?

* **Idoneità tecnica per i principianti:** considerando barriera tecnica e costi, **BNB Smart Chain (BSC) e Solana** sono le più adatte per i primi esperimenti, e GTokenTool supporta diverse delle chain principali.

### 3. Come si fa a creare un token?

* Normalmente serve un programmatore che scriva il codice e poi lo distribuisca sulla blockchain. Se non sai programmare, puoi appoggiarti a una piattaforma di emissione con un clic come GTokenTool: paghi una piccola commissione di servizio e il token è creato.

### 4. Le piattaforme di emissione hanno backdoor?

* La piattaforma guadagna sulla commissione di servizio, cioè sul costo di creazione: a ogni token creato GTokenTool applica la sua commissione. I contratti di GTokenTool sono open source e verificabili sul block explorer; se hai dubbi, puoi controllare tu stesso il codice del contratto.

### 5. Quanto costa la commissione di servizio?

* Il costo cambia da blockchain a blockchain e di solito si paga nella valuta nativa di quella chain. Per esempio, sulla BNB Chain incassiamo BNB; su Solana incassiamo SOL. Per l'importo di ogni chain vedi la [pagina delle commissioni](https://docs.gtokentool.com/fu-wu-fei-yong).

### 6. Dopo aver creato il token si può già scambiare?

* Sì, basta creare un pool di liquidità (Liquidity Pool) per il token e diventa scambiabile.

### 7. Il token che creo può essere quotato su Binance o OKX?

* In teoria no: serve il via libera dell'exchange.

### 8. Il token può mostrare un prezzo?

* Alcune piattaforme lo supportano (Ave, GMGN, Dextool), altre no: in quel caso conviene chiedere all'assistenza della piattaforma in questione.

### 9. Del token creato si vedono foto e descrizione?

* Dipende dalle regole di ogni piattaforma e portafoglio: alcune le mostrano subito, alcune le mostrano a pagamento, altre non le supportano.

### 10. Il token che ho creato può comparire su GMGN o su Eagle?

* Certamente: basta creare la liquidità e avviare le negoziazioni, e piattaforme come GMGN, Ave, Dextool e DexScreener (Eagle) lo mostrano.

### 11. Il mio token avrà tutti i semafori verdi nel controllo rischi? O rischia di essere segnalato come alto rischio?

* Il rischio varia da blockchain a blockchain e da funzione a funzione. Se il tema rischio ti preoccupa, non creare un token con funzioni: scegli un token standard, che passa tutti i controlli con il massimo. Infatti, appena aggiungi una funzione, un rischio può esserci.

### 12. Cos'è il mercato interno? Che differenza c'è con l'emissione con un clic?

<table><thead><tr><th width="101.99996948242188">Tipo</th><th>Richiede un pool</th><th>A chi vanno i token</th><th>Meccaniche</th><th>Controllo del progetto</th></tr></thead><tbody><tr><td>Emissione nel mercato interno</td><td>Non serve creare un pool</td><td>Bisogna comprarli, non ci sono token iniziali</td><td>Nessuna funzione</td><td>Praticamente nessun controllo</td></tr><tr><td>Emissione con un clic</td><td>Bisogna creare il pool a mano</td><td>Finiscono tutti nel tuo portafoglio</td><td>Si possono creare più funzioni</td><td>Controllo maggiore</td></tr></tbody></table>

* Emissione nel mercato interno: dopo la creazione non serve creare un pool, ma non hai token in mano e devi comprarli. Inoltre il token non ha alcuna funzione, quindi il progetto non ha praticamente controllo.
* Emissione con un clic: i token finiscono tutti nel tuo indirizzo, ma devi creare il pool a mano. Il progetto ha più controllo e può creare token con funzioni diverse.

Oggi GTokenTool, oltre all'[emissione con un clic](https://sol.gtokentool.com/zh-CN/Token/createToken), supporta anche l'[emissione nel mercato interno di Pump](https://sol.gtokentool.com/zh-CN/pump/bundle) e l'[emissione su LetsBonk](https://sol.gtokentool.com/zh-CN/LetsBonk/createToken), con diversi strumenti di trading in bundle che rendono le operazioni più efficienti.

### 13. Di chi sono le autorità del token? Come si cambiano le funzioni?

* Alcuni token hanno autorità, altri no (per esempio il token standard). Se il token che crei ha autorità, per impostazione predefinita vanno al portafoglio che ha pagato la commissione di emissione. Dalla nostra console o dagli strumenti di gestione delle autorità puoi usare queste autorità, oppure rinunciarci.
* [Gestione token Solana](https://sol.gtokentool.com/), [console multi-chain dei token su BSC](https://www.gtokentool.com/managetokens).

<figure><img src="../.gitbook/assets/Snipaste_2026-12-01_14-17-34.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2026-12-01_14-20-46.png" alt=""><figcaption></figcaption></figure>

### 14. Che portafoglio serve per creare un token?

* **Portafoglio (software/estensione):** da computer serve Chrome e un'estensione di portafoglio; consigliamo MetaMask e l'estensione OKX Web3 Wallet. Da telefono consigliamo l'app OKX Wallet, l'app TokenPocket e l'app MetaMask.
* **Asset (token):** il portafoglio genera un indirizzo, e su quell'indirizzo devono esserci gli asset necessari a pagare la commissione di emissione. Per esempio, se crei un token sulla BSC, nel portafoglio servono almeno 0.05 BNB.
