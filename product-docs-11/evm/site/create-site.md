---
description: "Crea il sito ufficiale: dati del progetto, template, testi generati in automatico, controllo qualità e pubblicazione"
---

# Creare sito ufficiale

Nella pagina [Creare sito ufficiale](https://www.gtokentool.com/site/new?chainId=56) compili i dati del progetto a sinistra e vedi l'anteprima in tempo reale a destra. Con l'indirizzo del contratto la pagina legge nome, simbolo e decimali del token; i testi vengono generati in automatico, li sistemi finché non ti convincono e, quando il controllo qualità è tutto verde, pubblichi: ottieni il sito ufficiale su `{prefisso}.gtokensite.com`.

Al momento la pubblicazione è gratuita; il dominio personalizzato lo compri e lo configuri tu.

## Preparativi

1. Un portafoglio da browser: MetaMask o qualsiasi portafoglio EVM. Il sito è legato all'indirizzo del portafoglio: salvare la bozza, pubblicare ed eliminare richiedono una firma; un portafoglio in sola lettura non può firmare.
2. Dati del progetto: nome (massimo 6 caratteri) e una frase di presentazione; se lasci vuota la descrizione viene completata in automatico con i dati on-chain.
3. Indirizzo del contratto (facoltativo): se lo inserisci legge nome, simbolo e decimali del token; puoi anche creare il sito senza, ma in pagina non compariranno i dati del token.
4. Prefisso del dominio: solo lettere, numeri e trattini, chi prima arriva meglio alloggia; l'indirizzo di default è `{prefisso}.gtokensite.com`. Il dominio personalizzato lo compri tu e aggiungi un record CNAME nel DNS: host `www`, valore `sites.gtokentool.com`.
5. Template e tema: 3 template (Coral Chain, Cartoon Token, Field Journal), ognuno con 3 temi; il logo è facoltativo, se manca viene generato un riquadro con l'iniziale del progetto.

## Passaggi

### 1. Connetti il portafoglio

Apri la pagina di pubblicazione e connetti il portafoglio; quando in alto a destra compare l'indirizzo, anche «Portafoglio di proprietà» mostra quello e tutti i salvataggi e le pubblicazioni successive firmeranno con quello.

<figure><img src="../../.gitbook/assets/site-form-2026-12.png" alt=""><figcaption><p>Dati a sinistra, anteprima in tempo reale a destra</p></figcaption></figure>

### 2. Compila i dati del progetto

In ordine: nome del progetto, indirizzo del contratto (facoltativo), rete, tipo di progetto e una frase di presentazione; poi il prefisso del dominio oppure «Compila dal nome del progetto» e, se serve, il logo.

### 3. Scegli template e tema

In «Template» tocca un template e in «Tema» scegli la combinazione di colori. La checklist del controllo qualità a destra ricontrolla in parallelo template, testi, nome del progetto, conformità e SEO.

<figure><img src="../../.gitbook/assets/site-templates-2026-12.png" alt=""><figcaption><p>3 template e 3 temi, si cambiano con un clic</p></figcaption></figure>

### 4. Ritocca testi, SEO e contatti

«Testi», «SEO» e «Contatti» sono già generati: aprili per modificarli. I contatti possono restare vuoti e il sito si pubblica lo stesso; se li compili compaiono nel footer del sito. Il controllo di conformità blocca parole a rischio come le promesse di rendimento.

### 5. Inserisci il dominio e pubblica

In «Pubblica» controlla il prefisso del sottodominio; se vuoi usare un tuo dominio inseriscilo e aggiungi il CNAME dal registrar come indicato.

Tocca «Pubblica sito» (o prima «Salva bozza») e firma nel portafoglio. Conviene pubblicare solo con il controllo qualità tutto verde: dopo la pubblicazione l'indirizzo è `{prefisso}.gtokensite.com`.

<figure><img src="../../.gitbook/assets/site-publish-2026-12.png" alt=""><figcaption><p>Sottodominio, dominio personalizzato e pulsante di pubblicazione</p></figcaption></figure>

## Risultati e cose da sapere

* L'indirizzo di default è `{prefisso}.gtokensite.com`; il dominio personalizzato richiede che la risoluzione DNS sia attiva, di solito 10 minuti, fino a circa 1 ora per i domini appena registrati.
* Se modifichi la bozza e ripubblichi, il sito online si aggiorna dallo stesso progetto: non serve rifare il sito.
* Il sito è legato al portafoglio: con un altro portafoglio non vedi i siti altrui; anche l'eliminazione richiede la firma.
* La pubblicazione in sé è gratuita; dominio personalizzato e rinnovi sono a carico tuo.
* Nei testi non scrivere promesse di rendimento o garanzie sul capitale: il controllo di conformità li blocca.

## Domande frequenti

### D: Devo saper scrivere pagine web?

**R:** No. Scegli un template, compili i dati del progetto e la pagina si genera; i testi puoi ritoccarli tu.

### D: Da dove arrivano i contenuti della pagina?

**R:** Nome, simbolo, supply e indirizzo del contratto si leggono on-chain: la pagina non può discordare dal contratto.

### D: I motori di ricerca la indicizzano?

**R:** Sì. La pagina restituisce HTML reale con i propri meta tag e prima della pubblicazione passa il controllo SEO.

### D: Dopo la pubblicazione posso modificarla?

**R:** Sì. Modifichi la bozza e ripubblichi: il sito online si aggiorna dallo stesso progetto.

### D: Come si configura un dominio personalizzato?

**R:** Compri il dominio tu e aggiungi nel DNS un CNAME: host `www`, valore `sites.gtokentool.com`; il dominio apre il sito ufficiale solo quando la risoluzione è attiva.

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
