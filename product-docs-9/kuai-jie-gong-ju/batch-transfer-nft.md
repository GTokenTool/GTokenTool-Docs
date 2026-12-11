---
description: NFTs von einer Adresse an viele Empfänger senden. CSV-Import inklusive – mehrere Transfers pro Transaktion, bis zu 90 % weniger Gas.
---

# NFTs im Batch senden

Das **NFT-Batch-Tool** von **GTokenTool** nimmt dir die mühsame Handarbeit bei großen NFT-Überweisungen ab: **Adressen in einem Rutsch importieren, automatisch im Batch ausführen, Sendestatus live verfolgen**. Das spart Gas und Zeit und bringt jedes NFT genau dorthin, wo es hin soll. Gemacht für **NFT-Teams, Digital-Artists und Community-Manager**, die Airdrops und Community-Belohnungen fahren und dabei mehr Interaktion und Sichtbarkeit wollen.

## Vorbereitung

* Wallet verbinden und Netzwerk prüfen, native Währung für das Gas bereithalten.
* Die NFT-Vertragsadresse bereitlegen.
* Empfängeradressen und tokenIds sammeln, eine Zeile pro Eintrag.
* Prüfen, dass die aktuelle Wallet diese NFTs wirklich hält.

## Schritte

### 1. Wallet verbinden und NFT-Vertrag eintragen

Öffne [NFTs im Batch senden](https://gtokentool.com/sendernft?chainId=56), verbinde deine Wallet und trage die ERC-721-Vertragsadresse ein.

<figure><img src="../.gitbook/assets/en-batch2-nft-contract.png" alt=""><figcaption><p>NFT-Vertragsadresse eintragen</p></figcaption></figure>

### 2. Freigeben und Empfängeradressen eintragen

Zuerst dem Batch-Tool-Vertrag die Transferrechte für diesen NFT-Vertrag geben (nur einmal nötig), dann Zeile für Zeile „Empfängeradresse,TokenID“ eintragen – maximal 200 Einträge pro Batch.

<figure><img src="../.gitbook/assets/en-batch2-nft-list.png" alt=""><figcaption><p>Empfängeradresse und TokenID eintragen</p></figcaption></figure>

### 3. Prüfen und senden

Servicegebühr prüfen, senden und die Transaktion in der Wallet bestätigen.

<figure><img src="../.gitbook/assets/en-batch2-nft-submit.png" alt=""><figcaption><p>Prüfen und senden</p></figcaption></figure>

## Ergebnis und Hinweise

* Der NFT-Batch-Versand kostet keine Plattformgebühr, nur Gas.
* Jede tokenId lässt sich nur einmal übertragen; die Zahl der Adressen und tokenIds muss zueinander passen.
* Vorher einen kleinen Testlauf machen und prüfen, ob Vertrag und tokenId stimmen.

## FAQ

### F: Was kostet die Nutzung?

**A:** Nichts, du zahlst nur das Gas.

### F: Kann ich eine falsch gesendete NFT zurückholen?

**A:** On-Chain-Transaktionen sind endgültig – vor dem Senden prüfen.

### F: Kommen fehlgeschlagene NFTs zurück?

**A:** Fehlgeschlagene NFTs landen automatisch wieder in der ursprünglichen Wallet.

## Verbinde dich mit GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram**: [offizielle Gruppe beitreten](https://t.me/gtokentool)
* **Twitter (X)**: [Neuigkeiten folgen](https://x.com/gtokentool)
* **Offizielle Doku**: [GitBook-Dokumentation](https://docs.gtokentool.com/)
* **Open Source**: [GitHub-Repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [YouTube-Kanal abonnieren](https://www.youtube.com/@GTokenTool)

> **Risikohinweis und Haftungsausschluss**
>
> GTokenTool behält sich das Recht vor, diese Ankündigung jederzeit und aus beliebigem Grund zu ändern, zu ersetzen oder zu widerrufen, ohne vorherige Ankündigung.
>
> Die Angaben dienen nur zur Information; GTokenTool empfiehlt keine virtuellen Assets, Produkte oder Aktionen dieser Plattform und übernimmt dafür keine Garantie. Virtuelle Assets schwanken stark; Investieren und Handeln birgt hohe Risiken. **Investiere vorsichtig.**
