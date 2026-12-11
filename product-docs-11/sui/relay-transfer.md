---
description: "Trasferimento intermedio su Sui: passaggi a più livelli per non collegare la sorgente alla destinazione."
---

# Trasferimento intermedio Sui

La modalità "trasferimento intermedio" della distribuzione in blocco di GTokenTool fa passare il SUI dal portafoglio di origine a quello finale attraverso **più portafogli nuovi a livelli successivi**, così l'indirizzo di destinazione non risulta collegato direttamente a quello di partenza. Il trasferimento intermedio funziona solo con SUI e il numero di passaggi va da 1 a 500.

La commissione dipende dagli indirizzi intermedi e dai passaggi (esempio in pagina: circa 10 SUI ogni 100 indirizzi intermedi) e a ogni passaggio va messo in conto il gas di rete; l'importo che arriva è quindi inferiore a quello inserito, fa fede la stima della pagina.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Installa Sui Wallet (oggi si chiama Slush): [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Il portafoglio di origine (collegato) oppure la sua chiave privata.
3. SUI a sufficienza: importo + commissione + gas per ogni passaggio.
4. L'indirizzo di destinazione finale.

## Procedura

### 1. Apri la pagina del trasferimento intermedio

Trasferimento intermedio: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay)

In alto a destra controlla che la rete sia "Mainnet"; puoi anche arrivare qui dal pannello "Questo modulo". La pagina procede in tre passi: "Genera → Ricontrolla → Trasferisci".

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Collegamento del portafoglio in alto a destra"><figcaption><p>In alto a destra controlla la Mainnet e clicca "Collega portafoglio"</p></figcaption></figure>

### 2. Scegli origine e token

* **Origine**: "Portafoglio" (collegato) oppure "Chiave privata";
* **Token**: il trasferimento intermedio funziona solo con SUI.

### 3. Inserisci importo e numero di passaggi

* **Importo**: quanto entra nel primo portafoglio intermedio;
* **Passaggi**: 10 / 50 / 100 / 200 / 500 oppure un valore personalizzato (1–500). Più passaggi significano più tempo e più gas.

### 4. Indica la destinazione finale e guarda la stima

Inserisci l'indirizzo finale (quello che riceve il SUI rimasto): la pagina mostra la stima.

<figure><img src="../.gitbook/assets/en-sui3-relay-settings.png" alt="Impostazioni e stima del trasferimento"><figcaption><p>Impostazioni: origine, importo, passaggi, destinazione e stima</p></figcaption></figure>

* **Commissione**: calcolata su indirizzi intermedi e passaggi;
* **Gas detratto**: il gas effettivamente consumato on-chain;
* **Importo massimo in arrivo**: quanto resta dopo il gas di ogni passaggio.

### 5. Genera gli indirizzi intermedi e procedi a livelli

Clicca "Genera indirizzi intermedi": il browser crea in locale i portafogli a più livelli. Prima di iniziare esporta e metti al sicuro le chiavi private di questi portafogli, poi firma passaggio per passaggio come indica la pagina.

## Risultato e cose da sapere

* Ogni passaggio consuma gas reale, quindi l'importo finale è inferiore a quello inserito: più passaggi, più gas.
* I portafogli intermedi nascono in locale: esporta e salva le chiavi private prima di iniziare, altrimenti non li recuperi più.
* La commissione dipende da indirizzi intermedi e passaggi (esempio in pagina: circa 10 SUI ogni 100 indirizzi intermedi); fa fede la stima della pagina.
* Funziona solo con SUI; se il portafoglio di origine non ha abbastanza fondi l'operazione può interrompersi a metà.

## Domande frequenti

### D: Come si paga il trasferimento intermedio?

**R:** In base a indirizzi intermedi e passaggi (circa 10 SUI ogni 100 indirizzi intermedi), più il gas di rete da mettere in conto a ogni passaggio: l'importo che arriva è inferiore a quello inserito.

### D: Devo salvare le chiavi private dei portafogli intermedi?

**R:** Sì. Nascono in locale nel browser: esportale e conservale prima di iniziare.

### D: Posso cambiare il numero di passaggi?

**R:** Sì, da 1 a 500; più passaggi significano più tempo e più gas.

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
