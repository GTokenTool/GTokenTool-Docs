---
description: Ritirare liquidità da un pool STON.fi e riscattare i due asset in base alla quota di LP.
---

# Rimuovere liquidità TON

Lo strumento di rimozione liquidità ritira i fondi da un pool STON.fi: scegli la posizione LP che hai nel portafoglio, imposti la percentuale di ritiro e il pool ti restituisce token base e di quotazione in base alla tua quota di LP. Funziona con un singolo portafoglio ma anche con più portafogli importati, in blocco.

La commissione di servizio è di **2 TON per operazione di portafoglio**, il gas on-chain è a parte.

## Preparativi

1. Il portafoglio che detiene gli LP, oppure la chiave privata o la frase di recupero da importare.
2. Il pool e la quantità di LP da ritirare; gli LP si vedono nell'elenco dei token o su STON.fi.
3. Commissione di servizio 2 TON per operazione di portafoglio, gas on-chain a parte.
4. Il ritiro restituisce i due asset secondo lo stato del pool al momento dell'esecuzione on-chain: le quantità reali possono differire un po' dall'anteprima.

## Procedura

### 1. Apri la pagina di rimozione liquidità

Apri la pagina: [https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove)

In alto puoi scegliere la modalità di operazione:

* **Operazione da portafoglio**: usi il portafoglio collegato e firmi una volta per ogni passo;
* **Operazione da chiave privata**: importi chiave privata o frase di recupero e firmi in locale, comodo per ritirare da più portafogli in blocco.

<figure><img src="../.gitbook/assets/ton-liq-remove-open-2026-12.png" alt="Rimozione liquidità"><figcaption><p>Pagina di rimozione liquidità</p></figcaption></figure>

### 2. Trova e seleziona la posizione LP

Dopo aver collegato o importato il portafoglio clicca "Aggiorna": la pagina elenca in "La mia liquidità" i pool dell'indirizzo con saldo LP, quota di LP e valutazione. Controlla il pool e clicca "Seleziona".

<figure><img src="../.gitbook/assets/ton-liq-remove-list-2026-12.png" alt="Posizioni LP"><figcaption><p>Riquadro rosso: seleziona la posizione LP da ritirare</p></figcaption></figure>

### 3. Imposta la percentuale di ritiro

Puoi scegliere **25%, 50%, 75%, 100%** oppure inserire una quantità di LP personalizzata. La pagina mostra le quantità stimate di token base e di quotazione che riceverai.

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="Percentuale di ritiro"><figcaption><p>Riquadro rosso: scegli 100% o inserisci una percentuale personalizzata</p></figcaption></figure>

### 4. Firma e verifica

Clicca "Ritira da N portafogli" e conferma la transazione nel portafoglio. Alla fine controlla i saldi dei due token nel portafoglio e verifica l'esito su un explorer TON.

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="Pulsante di ritiro"><figcaption><p>Riquadro rosso: controlla e clicca "Ritira da 1 portafoglio"</p></figcaption></figure>

## Risultato e cose da sapere

* Dopo la conferma gli LP vengono bruciati e il pool restituisce i due asset secondo le riserve attuali e la tua quota: il ritiro è completato.
* La commissione è di 2 TON per operazione di portafoglio, il gas on-chain è a parte; con più portafogli ognuno firma e paga per conto proprio.
* Le quantità effettive dipendono dallo stato del pool al momento dell'esecuzione on-chain, con possibili differenze rispetto all'anteprima e impermanent loss compreso.
* Il ritiro non si annulla: controlla pool, quantità di LP e percentuale prima di firmare.

## Domande frequenti

### D: Il ritiro restituisce entrambi i token?

**R:** Sì. Bruciati gli LP, il pool restituisce token base e token di quotazione secondo le riserve attuali e la tua quota; le quantità reali sono quelle dell'esecuzione on-chain.

### D: Il ritiro comporta rischi di prezzo aggiuntivi?

**R:** Sì. La proporzione del pool cambia con gli scambi e il ritiro viene regolato sulla proporzione del momento, con possibile impermanent loss; l'anteprima è solo una stima.

### D: Come si ritira da più portafogli?

**R:** Passa a "Operazione da chiave privata", importa chiavi private o frasi di recupero dei portafogli, scegli la percentuale e firma uno alla volta; ogni portafoglio paga la propria commissione.

### D: Quanto costa il ritiro?

**R:** 2 TON per operazione di portafoglio di commissione di servizio più il gas on-chain; fa fede l'importo nella schermata di conferma del portafoglio.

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
