---
description: "Comprare un dominio su GoDaddy e puntarlo al sito IDO"
---

# Guida alla risoluzione del dominio

In due parti: prima compri il dominio su GoDaddy, poi lo punti al sito IDO di GTokenTool e infine lo colleghi dalla console IDO.

## Preparativi

1. Un account GoDaddy e un metodo di pagamento valido.
2. Un progetto IDO già creato (nella console deve essere disponibile «Impostazioni dominio»).
3. Il dominio che hai in mente, per esempio `iltuobrand.com`.

## 1. Comprare il dominio su GoDaddy

### 1. Apri il sito GoDaddy e registra un account

[Vai al sito GoDaddy](https://www.godaddy.com/)

### 2. Scorri fino in fondo e scegli il metodo di pagamento

<figure><img src="../.gitbook/assets/image (384).png" alt=""><figcaption><p>Scegli il metodo di pagamento</p></figcaption></figure>

### 3. Scegli il dominio che vuoi e aggiungilo al carrello

<figure><img src="../.gitbook/assets/image (383).png" alt=""><figcaption><p>Scegli il dominio</p></figcaption></figure>

### 4. Tocca Continua per andare al carrello

<figure><img src="../.gitbook/assets/image (385).png" alt=""><figcaption><p>Vai al carrello</p></figcaption></figure>

### 5. Tocca «Sono pronto a pagare»

<figure><img src="../.gitbook/assets/image (388).png" alt=""><figcaption><p>Pronto al pagamento</p></figcaption></figure>

### 6. Completa il pagamento

Segui le indicazioni della pagina: il dominio compare in «I miei prodotti».

## 2. Puntare il dominio al sito IDO

### 1. Apri la pagina «I miei prodotti»

[Vai a I miei prodotti](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src="../.gitbook/assets/image (389).png" alt=""><figcaption><p>I miei prodotti</p></figcaption></figure>

### 2. Scegli il dominio appena comprato e tocca DNS

<figure><img src="../.gitbook/assets/image (390).png" alt=""><figcaption><p>Entra nelle impostazioni DNS</p></figcaption></figure>

### 3. Tocca «Aggiungi nuovo record»

<figure><img src="../.gitbook/assets/image (391).png" alt=""><figcaption><p>Aggiungi un nuovo record</p></figcaption></figure>

### 4. Compila il record come nell'immagine e salva

* Tipo: `CNAME`
* Nome: `ido`
* Valore: `dns.gtokentool.com`

<figure><img src="../.gitbook/assets/image (393).png" alt=""><figcaption><p>Compila il record CNAME</p></figcaption></figure>

### 5. Collega il dominio dalla console IDO

Apri «Impostazioni dominio» nella console IDO, inserisci `ido.iltuodominio` (per esempio `ido.example.com`) e conferma.

<figure><img src="../.gitbook/assets/image (394).png" alt=""><figcaption><p>Collegamento del dominio dalla console</p></figcaption></figure>

### 6. Attendi che la risoluzione sia attiva

Un dominio appena comprato può richiedere circa 1 ora, di solito 10 minuti. Quando è attivo, `ido.iltuodominio` apre il sito IDO.

## Risultati e cose da sapere

* Il record è di tipo `CNAME`, non un record A; il valore è fisso: `dns.gtokentool.com`.
* Nel nome del record va solo `ido`, senza suffisso del dominio; nella console si collega l'indirizzo completo `ido.iltuodominio`.
* La risoluzione di un dominio nuovo richiede tempo: da 10 minuti a 1 ora è normale; nel frattempo non cambiare il record in continuazione.
* Se dopo più di 1 ora non si apre, controlla prima che il CNAME sia stato salvato e poi segnalalo nel gruppo Telegram ufficiale.

## Domande frequenti

### D: Quanto ci mette la risoluzione?

**R:** Di solito 10 minuti; per un dominio nuovo fino a 1 ora.

### D: Che valore va nel CNAME?

**R:** Sempre `dns.gtokentool.com`; il nome del record è `ido`.

### D: Perché dopo il collegamento non si apre?

**R:** Aspetta che il DNS sia attivo, poi verifica che nella console sia collegato `ido.iltuodominio` e che il CNAME non sia sovrascritto da altri record.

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
