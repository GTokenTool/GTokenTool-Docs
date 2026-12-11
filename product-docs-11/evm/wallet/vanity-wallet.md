---
description: Scansiona chiavi private nel browser e crea portafogli EVM normali con finali facili da ricordare, tipo 8888.
---

# Portafoglio vanity

Il portafoglio vanity genera chiavi private di continuo, ricava l'indirizzo e lo confronta, finché l'indirizzo non ha il prefisso o il suffisso scelto (il finale 8888 è il più comune) e si ferma. Quello che ottieni è un normale portafoglio EVM, senza permessi aggiuntivi, che puoi importare direttamente in MetaMask.

## Preparativi

1. La pagina degli strumenti portafoglio: [https://www.gtokentool.com/wallet/vanity?chainId=56](https://www.gtokentool.com/wallet/vanity?chainId=56).
2. Il prefisso o suffisso che vuoi. L'esadecimale usa solo `0-9` e `a-f`, per esempio `8888`, `6666`, `abcd`.
3. Più caratteri significa scansione più lenta: 3 caratteri qualche secondo, 4 circa mezzo minuto, 5 anche un quarto d'ora.

## Passaggi

### 1. Inserisci prefisso o suffisso

Apri la pagina e compila il campo "Suffisso" con i caratteri desiderati; se ti serve un prefisso usa "Prefisso (facoltativo)", senza `0x`.

<figure><img src="../../.gitbook/assets/en-wallet-vanity-form.png" alt=""><figcaption><p>Compilati prefisso / suffisso, avvia la scansione</p></figcaption></figure>

### 2. Avvia la scansione

Clicca `Avvia la scansione`: il browser genera chiavi private sul tuo computer e confronta gli indirizzi. Puoi lasciarlo girare, ma non chiudere la pagina.

### 3. Salva indirizzo e chiave privata

Quando un indirizzo corrisponde si ferma e la pagina mostra indirizzo e chiave privata. Clicca `Copia la chiave privata` o `Scarica il backup` e salvala subito offline.

<figure><img src="../../.gitbook/assets/en-wallet-vanity-result.png" alt=""><figcaption><p>Trovata la corrispondenza, compaiono indirizzo e chiave privata</p></figcaption></figure>

## Risultati e cose da sapere

* Un portafoglio vanity è un normale portafoglio EVM senza permessi aggiuntivi: l'unico vantaggio è un indirizzo facile da ricordare e da riconoscere.
* Le chiavi private nascono solo sul tuo computer e non vengono caricate su un server; ma se restano su questo dispositivo restano su questo dispositivo.
* Non inviare chiavi private in chat; su un computer condiviso cancella i dati del browser dopo l'uso.
* Gli indirizzi vanity si usano di solito per portafogli di bot o portafogli usa e getta; per gli importi a lungo termine meglio un hardware wallet.

## Domande frequenti

### D: Un portafoglio vanity è sicuro?

**R:** La chiave privata nasce sul tuo computer, come in un portafoglio che generi tu; dopo averla esportata salvala offline e usala come portafoglio hot.

### D: Quanto dura la scansione per un suffisso di 4 caratteri?

**R:** Dipende dalla combinazione di caratteri, da qualche secondo a qualche decina di minuti. Avviala e lasciala lavorare, senza aggiornare la pagina di continuo.

### D: Posso usarlo come portafoglio principale?

**R:** Puoi, ma gli indirizzi vanity si usano di solito per portafogli di bot o per piccoli importi; per i fondi a lungo termine meglio un hardware wallet.

### D: Posso generarne più di uno in una volta?

**R:** Sì, con "Generare portafogli in blocco" ottieni un gruppo di indirizzi e chiavi private insieme.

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
