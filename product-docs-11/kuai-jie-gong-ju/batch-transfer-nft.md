---
description: Invia NFT da un solo indirizzo a più destinatari in una volta. Importazione da CSV e più trasferimenti in un'unica transazione, con fino al 90% di gas risparmiato.
---

# Invio NFT in blocco

**Lo strumento di invio NFT in blocco di GTokenTool** è un modo efficiente di distribuire NFT on-chain e risolve la noia dei trasferimenti in grandi quantità. Supporta **importazione degli indirizzi in un clic, esecuzione automatica in blocco e monitoraggio dello stato di ogni invio**. Il vantaggio è un risparmio consistente di gas e di tempo, con la certezza che ogni asset arrivi al destinatario giusto. È pensato per **team di progetti NFT, artisti digitali e chi gestisce community** che fanno airdrop promozionali o incentivano la community, ed è uno strumento ad alte prestazioni per aumentare il coinvolgimento degli utenti e la visibilità del brand.

## Preparativi

* Connetti il portafoglio e controlla la rete, con la moneta nativa per il gas.
* Prepara l'indirizzo del contratto NFT.
* Prepara indirizzi dei destinatari e tokenId, una riga per voce.
* Verifica che il portafoglio attuale possieda quegli NFT.

## Passaggi

### 1. Connetti il portafoglio e inserisci il contratto NFT

Apri [Invio NFT in blocco](https://gtokentool.com/sendernft?chainId=56), connetti il portafoglio e inserisci l'indirizzo del contratto ERC-721 da inviare.

<figure><img src="../.gitbook/assets/en-batch2-nft-contract.png" alt=""><figcaption><p>Inserisci l'indirizzo del contratto NFT</p></figcaption></figure>

### 2. Autorizza e inserisci gli indirizzi dei destinatari

Prima autorizza il contratto dello strumento in blocco a trasferire quel contratto NFT (una volta sola), poi compila riga per riga "indirizzo di destinazione,TokenID", fino a 200 voci per batch.

<figure><img src="../.gitbook/assets/en-batch2-nft-list.png" alt=""><figcaption><p>Inserisci indirizzi di destinazione e TokenID</p></figcaption></figure>

### 3. Controlla e invia

Controllata la commissione di servizio, clicca invia e conferma la transazione nel portafoglio.

<figure><img src="../.gitbook/assets/en-batch2-nft-submit.png" alt=""><figcaption><p>Controlla e invia</p></figcaption></figure>

## Risultati e cose da sapere

* L'invio NFT in blocco non ha commissioni di piattaforma: paghi solo il gas.
* Ogni tokenId si trasferisce una sola volta: il numero di indirizzi e di tokenId deve coincidere.
* Prima di inviare fai una prova con importi piccoli per verificare contratto e tokenId.

## Domande frequenti

### D: Come si calcolano le commissioni?

**R:** L'uso è gratuito, si paga solo il gas.

### D: Posso annullare un invio sbagliato?

**R:** Le transazioni on-chain non si annullano: controlla bene prima di inviare.

### D: Se un invio fallisce torna indietro?

**R:** Gli NFT falliti tornano automaticamente al portafoglio di origine.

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
