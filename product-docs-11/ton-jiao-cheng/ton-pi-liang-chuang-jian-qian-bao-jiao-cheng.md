---
description: Genera in blocco indirizzi e chiavi private TON V4R2 nel browser ed esportali in Excel.
---

# Generare portafogli TON in blocco

Lo strumento di creazione in blocco genera più indirizzi e chiavi private TON in una volta: indichi la quantità, clicchi "Genera portafogli" e le coppie di chiavi nascono nel browser, con avanzamento in tempo reale, possibilità di fermarti quando vuoi ed esportazione completa in Excel. Comodo quando devi preparare portafogli secondari prima di un invio o di una raccolta.

Non c'è un tetto di 500 portafogli; una nuova generazione sostituisce la tabella attuale invece di sommarsi. Un portafoglio nuovo parte con 0 TON: per inviare transazioni va prima rifornito.

## Preparativi

1. Meglio scollegare la rete prima di generare, per ridurre il rischio di esposizione delle chiavi in un ambiente connesso.
2. Decidi la quantità: nessun limite fisso, ma conviene provare prima con numeri piccoli; per qualche migliaio di portafogli si possono fare più giri ed esportare ogni volta.
3. Prepara un supporto offline (chiavetta USB, computer non connesso...): l'Excel esportato è in chiaro.
4. Tieni presente che il file esportato equivale al controllo dei portafogli: chi lo ottiene può muovere gli asset di quegli indirizzi.

## Procedura

### 1. Apri la pagina di creazione in blocco

Apri la pagina: [https://ton.gtokentool.com/send?tab=2](https://ton.gtokentool.com/send?tab=2)

Non serve collegare il portafoglio: basta indicare la quantità.

<figure><img src="../.gitbook/assets/ton-batch-wallets-open-2026-12.png" alt="Generatore di portafogli"><figcaption><p>Voce del generatore di portafogli</p></figcaption></figure>

### 2. Indica la quantità

In "Inserisci quantità" scrivi quanti portafogli vuoi generare. Nessun tetto di 500; più è alto il numero, più tempo richiede.

<figure><img src="../.gitbook/assets/ton-batch-wallets-count-2026-12.png" alt="Inserimento della quantità"><figcaption><p>Scrivi la quantità nel campo (riquadro rosso)</p></figcaption></figure>

### 3. Clicca genera portafogli

Dopo il clic la pagina mostra "Generazione x / totale" e la barra di avanzamento, con la tabella aggiornata ogni 25 portafogli. Puoi fermarti quando vuoi con "Stop": i portafogli già creati restano.

<figure><img src="../.gitbook/assets/ton-batch-wallets-progress-2026-12.png" alt="Avanzamento della generazione"><figcaption><p>Riquadro rosso: avanzamento e pulsante "Stop"; sotto i portafogli già creati</p></figcaption></figure>

Al termine la tabella elenca indirizzo e chiave privata (frase di recupero) di ogni portafoglio: il passo successivo è l'esportazione in Excel.

### 4. Esporta in Excel e conserva offline

Clicca "Esporta Excel" per esportare tutti i portafogli generati. Il file contiene indirizzi e chiavi private in chiaro: mettilo in un luogo offline, non su servizi cloud, cronologia chat o repository pubblici.

Se devi generare un altro gruppo, esporta prima quello attuale: il nuovo gruppo sostituisce la tabella e non si somma.

<figure><img src="../.gitbook/assets/ton-batch-wallets-export-2026-12.png" alt="Esportazione in Excel"><figcaption><p>Riquadro rosso: al termine clicca "Esporta Excel"</p></figcaption></figure>

## Risultato e cose da sapere

* Se in tabella compaiono indirizzi e chiavi private e riesci a esportare l'Excel, la generazione è completata.
* Non c'è un limite fisso: una nuova generazione sostituisce la tabella senza sommarsi. Con numeri alti conviene fare più giri ed esportare ogni volta.
* Le chiavi private nascono e restano in locale e la pagina non le carica; resta consigliato generare offline e conservare il file su un dispositivo non connesso.
* I portafogli nuovi non hanno TON né un account on-chain: serve prima un rifornimento di TON per inviare transazioni o raccogliere asset.

## Domande frequenti

### D: I portafogli generati sono davvero miei?

**R:** Sì. Le chiavi private nascono nel browser e chi le possiede controlla il portafoglio; la piattaforma non conserva le tue chiavi.

### D: Se perdo il file esportato posso recuperarlo?

**R:** No. Il file è l'unica prova per recuperare questi portafogli: se lo perdi non c'è modo di riaverli, quindi fanne un backup offline.

### D: Quanti portafogli posso generare in una volta?

**R:** Non c'è un tetto di 500: il numero effettivo dipende da browser e dispositivo. Meglio provare con numeri piccoli; per qualche migliaio di portafogli si fanno più giri ed esportazioni separate.

### D: I portafogli nuovi hanno un saldo?

**R:** No. Partono da 0 TON e serve un trasferimento da un altro portafoglio per poter inviare transazioni.

### D: Le chiavi private vengono inviate al server?

**R:** No. La generazione avviene in locale nel browser e le chiavi non vengono caricate; il file esportato però è in chiaro, quindi custodiscilo con attenzione.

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
