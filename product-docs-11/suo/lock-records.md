---
description: "Consulta i blocchi token e LP creati con il portafoglio: sblocco, proroga della durata e aggiunta di quantità."
---

# I miei blocchi: sblocco, proroga e nuovi blocchi

I blocchi token e i blocchi LP, una volta creati, finiscono tutti in "I miei blocchi". Qui trovi il riepilogo per portafoglio di tutto quello che hai creato: quantità bloccata, quantità già sbloccata, data di sblocco e stato vengono letti direttamente dal contratto on-chain.

## Preparativi

1. Un portafoglio EVM ([come installare MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
2. Lo stesso portafoglio con cui hai creato il blocco, impostato sulla rete giusta.
3. I blocchi sono conteggiati per portafoglio e per chain: cambiando portafoglio o rete non li vedi.

## Passaggi

### 1. Apri la pagina e connetti il portafoglio

Apri [https://www.gtokentool.com/lockrecords?chainId=56](https://www.gtokentool.com/lockrecords?chainId=56), connetti il portafoglio con cui hai creato i blocchi e scegli la rete corrispondente.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>I miei blocchi: token e LP sono elencati insieme</p></figcaption></figure>

L'elenco mostra sia i blocchi token sia quelli LP, con numero della voce, tipo, indirizzo del token o degli LP, nome del blocco, quantità bloccata, quantità sbloccata, data di sblocco e stato.

Se l'elenco è vuoto, controlla di aver connesso il portafoglio con cui hai creato il blocco e che la rete in alto a destra sia quella giusta.

### 2. Cerca una voce

Scrivi nel campo di ricerca l'indirizzo completo del token o degli LP e clicca `Cerca` per vedere solo i blocchi di quel token o di quegli LP. Con `Torna a tutti` ripristini l'elenco completo.

### 3. Sblocca

Raggiunta la data di sblocco lo stato diventa sbloccabile. Clicca `Sblocca` sulla riga e conferma la transazione nel portafoglio: i token o gli LP bloccati tornano al portafoglio attuale.

Prima della scadenza il pulsante di sblocco non compare e il contratto non permette lo sblocco anticipato.

### 4. Proroga la durata

<figure><img src="../.gitbook/assets/en-lock-records-extend.png" alt=""><figcaption><p>Dopo "Proroga la durata" inserisci una data di sblocco successiva</p></figcaption></figure>


A destra della voce clicca `Proroga la durata` e scegli una data successiva a quella attuale. Dopo la conferma la quantità resta invariata e cambia solo la data di sblocco.

### 5. Aggiungi quantità

A destra della voce clicca `Aggiungi quantità` e inserisci il nuovo totale da bloccare. La parte aggiuntiva va prima autorizzata, poi si esegue il blocco. Dopo la conferma la data di sblocco resta invariata e cresce solo la quantità.

Il contratto permette di aumentare la quantità, mai di ridurla: un valore inferiore a quello attuale viene rifiutato.

## Risultati e cose da sapere

* Sbloccato un blocco token, i token tornano nel portafoglio e puoi trasferirli o scambiarli normalmente.
* Sbloccato un blocco LP, riprendi i token LP: per ritirare il pool devi comunque passare dal DEX corrispondente.
* Proroga e aggiunta di quantità possono solo aumentare: non si sblocca in anticipo né si riduce la quantità bloccata.
* Ogni passaggio costa gas; stato e quantità fanno fede a quanto letto dal contratto on-chain.

## Domande frequenti

### D: Perché non vedo il token che ho bloccato?

**R:** Controlla di aver connesso il portafoglio con cui hai creato il blocco e che la rete sia corretta. I blocchi sono conteggiati per portafoglio e per chain: cambiando portafoglio o rete non compaiono.

### D: Posso sbloccare in anticipo?

**R:** No. La data di sblocco è scritta nel contratto di lock e prima della scadenza non si può ritirare nulla.

### D: Dopo lo sblocco posso vendere subito?

**R:** Sbloccato un blocco token, i token tornano nel portafoglio e puoi trasferirli o scambiarli normalmente; sbloccato un blocco LP riprendi i token LP, ma per ritirare il pool devi passare dal DEX corrispondente.

### D: Posso ridurre la quantità bloccata?

**R:** No. Il contratto di lock permette solo di aggiungere, mai di ridurre; anche la proroga può solo spostare la data più avanti.

### D: Come dimostro alla community che la liquidità è bloccata?

**R:** Condividi con la community l'indirizzo del contratto di lock o l'hash della transazione: data di sblocco e quantità sono verificabili pubblicamente su un block explorer.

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
