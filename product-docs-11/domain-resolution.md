---
description: Acquista un dominio su GoDaddy e punta un CNAME a GTokenTool.
icon: globe
---

# Tutorial di risoluzione del dominio

## Acquistare un dominio su GoDaddy

### 1. Apri GoDaddy e crea un account

[Vai a GoDaddy](https://www.godaddy.com/it)

![Home page GoDaddy in italiano e ricerca dominio](.gitbook/assets/domain-godaddy-home-it.png)

Home page GoDaddy（Italia - Italiano）. Navigazione: Domini, Siti web, Email, Hosting. Segnaposto ricerca e pulsante di ricerca domini. In alto a destra: Accedi.

### 2. Controlla il piè di pagina（lingua e link legali）

Il piè di pagina pubblico attuale mostra selettore lingua/valuta e link legali. **Non ci sono loghi dei metodi di pagamento** sul piè pubblico（né nel carrello senza account）. Non cercare icone di pagamento che non ci sono più.

![Piè di pagina GoDaddy（italiano）](.gitbook/assets/domain-godaddy-footer-it.png)

Piè di pagina（italiano）: Italia - Italiano, USD $, link legali e privacy. Nessun logo di pagamento.

### 3. Cerca il dominio desiderato

Digita il nome nella ricerca. L’esempio sotto usa un nome fittizio solo per il tutorial.

![Risultati ricerca dominio GoDaddy（italiano）](.gitbook/assets/domain-godaddy-search-it.png)

Ricerca nomi di dominio（italiano）. Schede risultati / cronologia / preferiti / domini premium. Pulsante aggiungi al carrello. I prezzi a schermo seguono le offerte live di GoDaddy.

### 4. Apri il carrello

Dopo aver scelto un dominio, apri il carrello. Il carrello pubblico è visibile senza accesso. **Fermati prima del pagamento.**

![Carrello GoDaddy（UI in inglese）](.gitbook/assets/domain-godaddy-cart-en.png)

Lo screenshot del carrello pubblico è in inglese（Your Cart, Ready for Checkout）. Modulo di pagamento/campi carta non aperti. Anche nel carrello non ci sono loghi dei metodi di pagamento.

### 5. Completa il pagamento su GoDaddy

Quando sei pronto, continua il checkout su GoDaddy e paga lì. Questo tutorial non descrive l’inserimento della carta né un acquisto completato.

## Puntare il dominio a GTokenTool

### 1. I miei prodotti e DNS richiedono l’accesso

Aprire [I miei prodotti](https://account.godaddy.com/products?go_redirect=disabled) senza account porta alla pagina di accesso. **I miei prodotti, editor DNS, aggiunta CNAME e salvataggio non possono essere mostrati senza un account GoDaddy.** Non inventiamo quelle schermate.

![Muro di accesso GoDaddy（I miei prodotti）](.gitbook/assets/domain-godaddy-login-wall.png)

Sign In to Your Account - GoDaddy（inglese）. Conferma solo il muro di accesso — UI DNS non aperta.

Dopo l’accesso con il tuo account: **My Products** → seleziona il dominio → **DNS** → **Add New Record**.

### 2. Aggiungere il CNAME（dopo l’accesso）

Nella pagina DNS（accesso obbligatorio）:

* **Type:** CNAME
* **Name:** `ido`
* **Value:** `dns.gtokentool.com`
* Salva il record.

### 3. Console GTokenTool — impostazioni dominio

Nella console GTokenTool apri le impostazioni dominio, inserisci `ido.tuo-dominio` e conferma. **Questo passaggio console richiede anche sessione/wallet sul sito prodotto**, quindi non c’è screenshot pubblico.

### 4. Risoluzione completata

Un dominio appena acquistato può richiedere circa un’ora per propagarsi（spesso \~10 minuti）. Poi apri `ido.tuo-dominio` per il sito IDO. Se dopo un’ora non funziona ancora, contatta il supporto.

### Collegati a GTokenTool

* **💬 Community Telegram**: [Entra nel gruppo ufficiale](https://t.me/gtokentool)
* **🐦 X (Twitter)**: [Seguici](https://x.com/gtokentool)
* **📚 Documentazione**: [Leggi i docs](https://docs.gtokentool.com/it)
* **💻 Open source**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Tutorial video**: [YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Informativa sui rischi
>
> GTokenTool può modificare, cambiare o ritirare questo avviso in qualsiasi momento, a propria discrezione e per qualsiasi motivo, senza preavviso.
>
> Le informazioni sopra sono solo di riferimento. GTokenTool non raccomanda né garantisce alcun asset virtuale, prodotto o promozione su questa piattaforma. I prezzi degli asset virtuali sono altamente volatili e il trading comporta rischi significativi. **Investi con cautela.**
