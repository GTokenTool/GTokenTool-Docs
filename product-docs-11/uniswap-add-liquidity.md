---
description: Aggiungere liquidità a un pool Uniswap V2.
icon: droplet
---

# Aggiungere liquidità su Uniswap

Uniswap è lo exchange decentralizzato più usato su Ethereum. I passaggi seguenti descrivono la procedura standard per aggiungere liquidità a un pool V2. Uniswap non offre un’interfaccia in italiano; le schermate mostrano quindi l’interfaccia in inglese. Le etichette corrispondono all’UI inglese. Le catture sono state effettuate senza collegare un wallet e senza firmare né inviare transazioni.

## Aggiungere liquidità su Uniswap

### **1. Apri la pagina Uniswap per creare una posizione e fai clic su Get started in alto a destra**

Apri la pagina per aggiungere liquidità: [Uniswap](https://app.uniswap.org/positions/create/v2)

![Pagina Uniswap per una nuova posizione con Get started in alto a destra](.gitbook/assets/uniswap-connect-en.png)

Il pulsante in alto a destra è **Get started**. Uniswap non ha un’interfaccia in italiano; le schermate mostrano l’UI inglese.

![Pannello di connessione del wallet su Uniswap](.gitbook/assets/uniswap-wallet-picker-en.png)

Il titolo del pannello è **Connect a wallet**.

### **2. Scegli v2 position (la versione precedente di Uniswap, e l’opzione più semplice)**

![Create Pool e v2 position](.gitbook/assets/uniswap-v2-create-en.png)

La schermata mostra **Create Pool** e **v2 position**.

### **3. Inserisci gli indirizzi della coppia di token**

![Select pair: ETH è selezionato, il secondo token mostra ancora Choose token](.gitbook/assets/uniswap-pair-en.png)

**Select pair** (ETH è selezionato; il secondo token mostra ancora **Choose token**).

### **4. Inserisci gli importi da depositare**

![Inserimento degli importi di deposito (100 USDC / 0.058885660213750224 ETH)](.gitbook/assets/uniswap-amounts-en.png)

Esempio di importi (100 USDC / 0.058885660213750224 ETH).

### **5. Dopo aver inserito gli importi, il pulsante principale è Connect wallet**

Senza un wallet collegato, Review e Create non vengono mostrati. Dopo aver collegato il wallet, puoi rivedere la posizione e confermare nel wallet.

![Passaggio Enter deposit amounts con Connect wallet come pulsante principale](.gitbook/assets/uniswap-review-en.png)

Dopo aver inserito gli importi, il pulsante principale è **Connect wallet** (senza wallet non compaiono Review né Create).

## FAQ

### **Q: Che succede ai miei asset dopo aver aggiunto liquidità?**

**A:** Ricevi token LP e guadagni una quota delle commissioni di trading di quella coppia (in genere lo 0,3%). Le commissioni si accumulano nel pool e vengono incluse al momento del prelievo.

### **Q: Perché il pulsante per aggiungere liquidità è disattivato?**

**A:** Cause comuni:

* Il wallet non è collegato (ad esempio MetaMask).
* Il saldo dei token è insufficiente.
* Il contratto non è stato autorizzato a spendere i token.
* L’importo è 0 o non valido.

### **Q: Perché al prelievo ho ricevuto meno token di quelli depositati?**

**A:** L’impermanent loss o i movimenti di prezzo possono modificare il rapporto. Se un token è salito molto, in genere prelevi di più del token rimasto indietro e di meno di quello che ha performato meglio.

### **Q: Posso uscire in qualsiasi momento dopo aver aggiunto liquidità?**

**A:** Sì, ma paghi il gas. Prelievi entrambi i token secondo il rapporto attuale del pool (comprese eventuali commissioni accumulate).

### **Q: Perché un token della coppia mostra “-”?**

**A:** Potrebbe essere un token nuovo o un pool con poca liquidità. Fai attenzione: pool di questo tipo possono essere molto rischiosi.

## Contatta GTokenTool

* **Community Telegram**: [Unisciti al gruppo ufficiale](https://t.me/gtokentool)
* **Twitter (X)**: [Segui gli aggiornamenti](https://x.com/gtokentool)
* **Documentazione**: [Leggi su GitBook](https://docs.gtokentool.com/it)
* **Open source**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutorial video**: [Canale YouTube](https://www.youtube.com/@GTokenTool)

> **Avviso sui rischi e disclaimer**
>
> GTokenTool può modificare, cambiare o ritirare questo avviso in qualsiasi momento, a propria esclusiva discrezione e per qualsiasi motivo, senza preavviso.
>
> Le informazioni sopra sono solo di riferimento. GTokenTool non raccomanda né garantisce alcun asset virtuale, prodotto o promozione su questa piattaforma. I prezzi degli asset virtuali sono molto volatili e negoziarli comporta un rischio significativo. **Investi con cautela.**
