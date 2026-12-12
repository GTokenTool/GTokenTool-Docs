---
description: "NFT- plus LP-Dividenden-Token: Die Handelssteuer geht gleichzeitig an NFT-Holder und LPs; Deployment auf BSC 0,05 BNB."
---

# NFT-Dividende + LP-Dividende

Der NFT- plus LP-Dividenden-Token verteilt die Handelsgebühr gleichzeitig an zwei Gruppen: Adressen, die ein NFT aus der gewählten Kollektion halten, und LPs, die Liquidität in den Pool gelegt haben. Ideal für Projekte mit bestehender NFT-Community, die NFTs und Token verbinden wollen.

## Video-Tutorial

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

Der NFT-Vertrag muss eine über die Plattform ausgegebene, nicht brennbare Kollektion sein; bei fremden ERC-721 kann der Scan Lücken haben und die Dividenden kommen nicht raus.

## Vorbereitung

1. Eine EVM-Wallet: MetaMask oder eine andere Browser-Wallet, die dein Zielnetzwerk unterstützt. Installation: [MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md).
2. Gebühren: Auf BSC kostet das Deployment des NFT- plus LP-Dividenden-Tokens **0,05 BNB**; für andere Netzwerke gilt die Erstellungsseite. Gas kommt extra.
3. Token-Daten: Name, Symbol, Dezimalstellen (Standard 18) und Gesamtangebot. Dezimalstellen und Angebot sind nach dem Deployment unveränderlich.
4. NFT-Contract-Adresse: nur nicht brennbare NFT-Kollektionen, die über die Plattform ausgegeben wurden.
5. Dividenden-Setup: Dividende pro NFT und Runde (in Dividenden-Währung, Standard 0,005), Mindestbetrag für Liquidität, DEX/Route, Pool-Währung und Dividenden-Währung.

## Schritte

### 1. Netzwerk wählen und Wallet verbinden

Öffne die Ausgabeseite [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), wähle das Netzwerk im Menü oben und klicke oben rechts auf „Wallet verbinden“; wähle **Injected** (Browser-Wallet wie MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Netzwerk im Menü oben wählen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Beim Verbinden Injected wählen</p></figcaption></figure>

### 2. NFT-Dividende + LP-Dividende wählen und Basisdaten eintragen

Klicke bei „Token-Typ wählen“ auf **NFT-Dividende + LP-Dividende** und trage Token-Name, Symbol, Dezimalstellen, Gesamtangebot und die Marketing-Wallet ein.

<figure><img src="../.gitbook/assets/en-nft-form1-2026-12.png" alt=""><figcaption><p>NFT-Dividende + LP-Dividende wählen und Basisdaten eintragen</p></figcaption></figure>

### 3. NFT, Handelspaar und Dividenden-Setup einstellen

Trage der Reihe nach ein:

* **NFT-Contract-Adresse**: nur nicht brennbare Kollektionen, die über die Plattform ausgegeben wurden.
* **Dividende pro NFT und Runde**: in Dividenden-Währung, Standard 0,005; bei Kauf/Verkauf oder normaler Übertragung wird das Guthaben der Dividenden-Route geprüft und automatisch ausgezahlt.
* **Mindestbetrag für Liquidität**: in der Menge der Paar-Währung, die tatsächlich in das Pair fließt; darunter wird die Zuführung zurückgerollt.
* **DEX/Route, Pool-Währung, Dividenden-Währung**.

<figure><img src="../.gitbook/assets/en-nft-form2-2026-12.png" alt=""><figcaption><p>NFT-Contract, Dividendenbetrag und Handelspaar eintragen</p></figcaption></figure>

### 4. Gebühren prüfen und deployen

Prüfe, dass die „Servicegebühr für dieses Deployment“ **0,05 BNB** beträgt; die Netzwerkgebühr der Wallet kommt dazu. Klicke „Token erstellen“, prüfe Netzwerk, Plattformgebühr und Gas in der Wallet und warte nach dem Bestätigen auf die Chain.

<figure><img src="../.gitbook/assets/en-nft-fee-2026-12.png" alt=""><figcaption><p>Plattformgebühr prüfen und „Token erstellen“ klicken</p></figcaption></figure>

### 5. Nach dem Deployment

Die Seite zeigt die Contract-Adresse und den Einstieg „Token-Verwaltung“. Damit der Token handelbar wird, musst du im Pool-Tool Liquidität hinzufügen; NFT- und LP-Dividenden entstehen erst mit Handelsvolumen.

## Ergebnis und Hinweise

* Der NFT-Vertrag muss eine nicht brennbare Kollektion der Plattform sein, sonst kann der Scan Lücken haben und die Dividenden kommen nicht raus.
* NFT- und LP-Dividende werden gemeinsam ausgezahlt; die Anteile legst du in den Gebühreneinstellungen fest.
* Dividenden stammen aus den Handelsgebühren – bei wenig Volumen fällt wenig aus.
* Standardmäßig wird nur bei DEX-Käufen und -Verkäufen Steuer fällig; mit aktivierter Transfergebühr auch bei Übertragungen zwischen Wallets.

## FAQ

### F: Kann ich meinen eigenen NFT-Vertrag verwenden?

**A:** Nicht empfohlen. Unterstützt werden nur nicht brennbare Kollektionen, die über die Plattform ausgegeben wurden; bei fremden ERC-721 kann der Scan Lücken haben oder die Dividenden kommen nicht an.

### F: Wie werden die NFT-Dividenden ausgezahlt?

**A:** Bei Kauf/Verkauf oder normaler Übertragung wird das Guthaben der Dividenden-Route geprüft und der festgelegte Betrag pro NFT automatisch an die NFT-Holder ausgezahlt.

### F: Lassen sich die Anteile von NFT und LP anpassen?

**A:** Ja. In den „Kauf-/Verkaufsgebühren“ stellst du die Anteile für NFT-Dividende und LP-Dividende getrennt ein.

### F: Kann ich nach der Ausgabe sofort handeln?

**A:** Nein. Erst Liquidität im Pool-Tool hinzufügen, dann lässt sich der Token kaufen und verkaufen.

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

