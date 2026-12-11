# Come creare un contratto con indirizzo vanity

{% hint style="success" %}
L'indirizzo vanity di un contratto si calcola in anticipo con CREATE2: prima del deploy si scansiona il salt finché non esce un indirizzo con il prefisso o il suffisso cercato, e solo allora si distribuisce. L'indirizzo si fissa nel momento della creazione, poi non si cambia più, e questo non intacca la sicurezza del contratto.\
Strumento: https://www.gtokentool.com/tool/vanity?chainId=56
{% endhint %}

## Come si crea un contratto vanity

### 1. Vai alla pagina di creazione del token

Qui scelgo il token standard e compilo nome e gli altri dati.

<figure><img src="../.gitbook/assets/photo_2025-04-03_11-51-51.jpg" alt=""><figcaption><p>Crea il token</p></figcaption></figure>

### 2. Clicca Crea e apri il generatore di indirizzi vanity

<figure><img src="../.gitbook/assets/photo_2025-04-03_11-50-38.jpg" alt=""><figcaption><p>Apri il generatore di indirizzi vanity</p></figcaption></figure>

### 3. Inserisci l'indirizzo vanity che vuoi

Puoi scegliere un prefisso o un suffisso: qui uso il suffisso 9999 e clicco per scansionare.

<figure><img src="../.gitbook/assets/photo_2025-04-03_11-56-10.jpg" alt=""><figcaption><p>Inserisci l'indirizzo vanity che vuoi</p></figcaption></figure>

### 4. Controlla l'indirizzo del contratto e conferma la creazione

Quando la scansione finisce e nell'indirizzo stimato qui sopra compare il 9999 che cercavi, è andata: clicca per confermare e il tuo contratto avrà quel suffisso.

<figure><img src="../.gitbook/assets/photo_2025-04-03_11-58-13.jpg" alt=""><figcaption><p>Conferma la creazione</p></figcaption></figure>

### Connettiti a GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
