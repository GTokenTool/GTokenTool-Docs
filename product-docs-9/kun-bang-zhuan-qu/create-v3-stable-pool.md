---
description: "Mit einer einzigen Währung einen Stablecoin-Pool auf PancakeSwap V3 anlegen: Pool-Währung wählen, Preis und Menge eintragen, Pool in einem Schritt."
---

# V3-Stable-Pool erstellen

Der V3-Stable-Pool von GTokenTool zahlt nur den Projekt-Token ein und legt die Liquidität zum angegebenen Preis in einem engen Bereich der Seite „Projekt-Token × Stablecoin“ ab. Er läuft auf PancakeSwap V3 mit fester Gebührenstufe 0,01 % und passt zu Assets mit geringer Kursschwankung wie Stablecoins oder gleichwertigen Token.

Der Stable-Pool unterstützt nur **Standard-Token**; Token mit Steuer oder anderen Mechanismen gehören in einen V2-Pool.

## Vorbereitung

1. Ein Rechner oder ein Handy.
2. Eine BSC-Wallet ([MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Die Adresse des Projekt-Tokens, der in den Pool soll – es muss ein Standard-Token sein (keine Steuer, keine Transfermechanik).
4. In der Wallet: Projekt-Token + 0,02 BNB Gebühr + Gas.
5. Pool-Währung: Stablecoins wie USDT / USDC / DAI, laut Dropdown auf der Seite.

## Schritte

### 1. Wallet verbinden und Netzwerk prüfen

Öffne [https://www.gtokentool.com/stableSwap?chainId=56](https://www.gtokentool.com/stableSwap?chainId=56), klicke oben rechts auf „Wallet verbinden“, wähle eine Browser-Wallet (z. B. Injected / MetaMask) und wechsle auf **BNB Chain**.

Nach dem Verbinden steht deine Wallet-Adresse oben rechts.

<figure><img src="../.gitbook/assets/en-bz-stable-page.png" alt=""><figcaption><p>Seite für den V3-Stable-Pool</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-stable-connect-modal.png" alt=""><figcaption><p>Wallet verbinden: Browser-Wallet wählen und auf BNB Chain wechseln</p></figcaption></figure>

### 2. Pool-Währung wählen

„Exchange wählen“ ist fest auf **PancakeSwap V3** gesetzt; unter „Pool-Währung wählen“ nimmst du USDT, USDC oder DAI (laut Dropdown).

Die Pool-Währung ist der Stablecoin auf der anderen Seite des Pools; alle Preise, die du danach einträgst, werden in dieser Währung gerechnet.

<figure><img src="../.gitbook/assets/en-bz-stable-base-asset.png" alt=""><figcaption><p>Exchange und Pool-Währung wählen</p></figcaption></figure>

### 3. Projekt-Token-Adresse eingeben

Trage die Contract-Adresse des Projekt-Tokens in „Token-Adresse“ ein. Nach dem Auslesen zeigt die Seite „Token-Kürzel · Dezimalstellen“ und das Wallet-Guthaben.

{% hint style="info" %}
Der Stable-Pool unterstützt nur Standard-Token. Token mit Steuer, Abzügen bei Übertragungen oder anderen Mechanismen gehören in einen V2-Liquiditätspool, nicht in den Stable-Pool.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-stable-token-address.png" alt=""><figcaption><p>Projekt-Token-Adresse eingeben und Kürzel, Dezimalstellen und Guthaben prüfen</p></figcaption></figure>

### 4. Handelspreis und Menge eintragen

* **Handelspreis**: `1 Projekt-Token = ? Pool-Währung`. Ein Eintrag von 1 heißt: 1 Projekt-Token = 1 USDT.
* **Menge für den Pool**: wie viele Projekt-Token in den Pool sollen; „Alles“ trägt das aktuelle Guthaben ein.

Bei 0,01 % Gebührenstufe legt die Seite die Liquidität nur auf der Projekt-Token-Seite ab: Ist der Projekt-Token token0, liegt der Bereich über dem aktuellen Preis, bei token1 darunter. Prüfe vor dem Eintragen die Sortierung von Projekt-Token und Pool-Währung, damit der Bereich nicht auf der falschen Seite landet.

<figure><img src="../.gitbook/assets/en-bz-stable-full-card.png" alt=""><figcaption><p>Pool-Währung wählen sowie Token-Adresse, Preis und Menge eintragen</p></figcaption></figure>

### 5. „Jetzt Liquidität hinzufügen“ klicken

Prüfe „Gebühr: 0,02 BNB“ und die Menge und klicke dann auf „Jetzt Liquidität hinzufügen“.

Beim ersten Mal mit diesem Token muss die Freigabe an die Pool-Route erfolgen; die Wallet fragt zweimal: **Freigabe** und **Pool anlegen**. Bei Erfolg zeigt die Seite „Pool angelegt“ und den Transaktions-Hash.

<figure><img src="../.gitbook/assets/en-bz-stable-pool-created.png" alt=""><figcaption><p>Pool angelegt: der Transaktions-Hash wird angezeigt</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach dem Anlegen hältst du eine V3-Position, deren Preis in deinem engen Bereich liegt; die Sortierung von Projekt-Token und Stablecoin bestimmt die Richtung des Bereichs.
* Der Stable-Pool unterstützt nur Standard-Token; Token mit Steuer oder anderen Mechanismen gehören in V2 – erzwinge keinen Stable-Pool.
* Ein falscher Preis legt den Bereich auf die andere Seite des aktuellen Kurses; dann musst du zurückziehen und neu starten – prüfe Richtung und Menge vor dem Absenden.
* Die Gebührenstufe ist fest bei 0,01 %; läuft der Preis aus dem Bereich, fallen keine Gebühren mehr an – nur für Assets mit geringer Schwankung geeignet.
* Plattformgebühr 0,02 BNB plus Gas für Freigabe und Pool-Erstellung; die Zeile „Gebühr“ auf der Seite zeigt den aktuellen Betrag.

## FAQ

### F: Was ist ein V3-Stable-Pool mit einer Währung?

**A:** Ein Pool mit konzentrierter Liquidität auf PancakeSwap V3, in den du nur die Projekt-Token-Seite einzahlst und die Liquidität in einem engen Preisbereich des Stablecoin-Paars bündelst. Das ist kapital-effizienter als V2 und hat geringere Slippage.

### F: Ist er nur für Stablecoins gedacht?

**A:** Der Stable-Pool passt zu Paaren mit Assets nahe 1:1; stark schwankende Token sind in V2 oder in normalen V3-Bereichen besser aufgehoben.

### F: Brauche ich zwei Währungen für den Pool?

**A:** Nein. Die Seite verlangt nur den Projekt-Token und rechnet die andere Seite aus deinem Preis um; die Pool-Währung dient nur als Recheneinheit und Gegenpart des Paars.

### F: Kann ich einen Token mit Steuer in den Stable-Pool legen?

**A:** Nein. Der Stable-Pool unterstützt nur Standard-Token; Token mit Steuer oder anderen Mechanismen gehören in einen V2-Liquiditätspool.

### F: Was bedeutet ein Preis von 1?

**A:** 1 Projekt-Token = 1 Pool-Währung. Der Preis bestimmt die Lage des Liquiditätsbereichs; bei falscher Richtung liegt der Bereich auf der anderen Seite des aktuellen Kurses und du musst neu starten.

### F: Was kostet es?

**A:** 0,02 BNB Gebühr fürs Anlegen plus Gas für Freigabe und Pool-Erstellung. Die Zeile „Gebühr“ auf der Seite zeigt den aktuellen Betrag direkt an.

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
