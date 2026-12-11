---
description: "Token auf jeder EVM-Chain erstellen: Die Wallet deployt den Bytecode direkt – ideal für neue und seltene Chains."
---

# Token auf jeder Chain erstellen

Die reguläre Erstellungsseite deckt nur gängige Netzwerke ab. Steht deine Ziel-Chain nicht in dieser Liste, nutze [token.gtokentool.com](https://token.gtokentool.com/): Dort läuft nichts über einen Plattform-Vertrag – deine Wallet deployt den Bytecode direkt. Damit funktioniert jede EVM-Chain, auf die deine Wallet wechseln kann.

## Unterschied zur Hauptseite

| | Token auf jeder Chain erstellen | Hauptseite |
| --- | --- | --- |
| Unterstützte Netzwerke | jede EVM-Chain, auf die die Wallet wechseln kann | die bereits integrierten, gängigen Chains |
| Token-Modus | Standard-Token, reiner Gebühren-Token | 7 Token-Typen |
| Deployment | Bytecode wird direkt von der Wallet deployt | Deployment über die Plattformseite |
| Passt zu | neuen Chains, seltenen Chains, Testnetzen | normalen Projekten auf gängigen Chains |

## Vorbereitung

1. Eine EVM-Wallet, in der RPC und chainId der Ziel-Chain hinterlegt sind.
2. Die native Währung der Ziel-Chain für Deployment-Gebühr und Gas. Das FEE-Feld oben auf der Seite zeigt die Gebühr für genau dieses Deployment – sichtbar, sobald die Wallet verbunden ist.
3. Token-Daten: Name, Symbol, Dezimalstellen (Standard 18), Gesamtangebot und Admin-Adresse.

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne [token.gtokentool.com](https://token.gtokentool.com/), klicke oben rechts auf „Wallet verbinden“ und wechsle in der Wallet auf die Ziel-Chain. „Aktuelles Netzwerk“ oben auf der Seite zeigt, in welchem Netzwerk die Wallet steckt.

<figure><img src="../.gitbook/assets/en-any-connect-2026-12.png" alt=""><figcaption><p>Nach dem Verbinden steht oben die Adresse; FEE und aktuelles Netzwerk liegen über dem Erstellungsbereich</p></figcaption></figure>

### 2. Token-Modus wählen

- **Standard-Token**: nur Name, Symbol, Dezimalstellen, Gesamtangebot und Owner – sauberer Vertrag.
- **Reiner Gebühren-Token**: Standard-Token plus Marketing-Steuer, Burn-Steuer und Marketing-Wallet.

<figure><img src="../.gitbook/assets/en-any-mode-2026-12.png" alt=""><figcaption><p>Bei „Reiner Gebühren-Token“ kommen Marketing-Steuer, Burn-Steuer und Marketing-Wallet dazu</p></figcaption></figure>

### 3. Token-Daten eintragen

Trage Token-Name, Symbol, Dezimalstellen, Gesamtangebot und Admin-Adresse ein. Beim reinen Gebühren-Token füllst du zusätzlich Marketing-Steuer, Burn-Steuer und die Marketing-Wallet für die Steuern aus.

„Open-Source-Parameter“ ist standardmäßig eingeklappt – klappe den Bereich nur auf, wenn du diese Werte mitkonfigurieren willst.

<figure><img src="../.gitbook/assets/en-any-form-2026-12.png" alt=""><figcaption><p>Token-Name, Symbol, Dezimalstellen, Gesamtangebot und Admin-Adresse eintragen</p></figcaption></figure>

### 4. Gebühren prüfen und deployen

Im FEE-Bereich steht die Gebühr für dieses Deployment; Gas zahlst du zusätzlich. Wenn alles passt, klicke auf „Token erstellen“ und prüfe Netzwerk und Betrag im Wallet-Dialog, bevor du bestätigst.

<figure><img src="../.gitbook/assets/en-any-tools-2026-12.png" alt=""><figcaption><p>Nach dem Deployment kannst du im Bereich „Token-Tools“ das Eigentum am Vertrag aufgeben</p></figcaption></figure>

## Nach dem Deployment

1. Kopiere die Contract-Adresse und prüfe Name und Gesamtangebot im Block-Explorer der Ziel-Chain.
2. Importiere den Token in der Wallet über „Token importieren“ und füge die Contract-Adresse ein – erst dann wird das Guthaben angezeigt.
3. Damit Kurs-Tools ein Icon anzeigen, reiche die Daten wie in [Wie bekommt ein Token ein Logo?](../dai-bi-zen-me-shang-tou-xiang-logo.md) beschrieben ein.
4. Im Bereich „Token-Tools“ unten auf der Seite kannst du mit der Token-Adresse das Eigentum am Vertrag aufgeben.
5. Für Handel brauchst du zuerst Liquidität – siehe [Liquidität und Pools](../evm/liquidity/README.md).

## Ergebnis und Hinweise

* Sobald die Seite die Transaktion ausgibt und die Contract-Adresse im Block-Explorer der Ziel-Chain auftaucht, ist das Deployment durch.
* FEE ist die Plattformgebühr fürs Deployment, Gas rechnet das Netzwerk separat ab; wie hoch die FEE je Chain ist, zeigt die Seite.
* Name, Symbol, Dezimalstellen und Gesamtangebot stehen nach dem Deployment fest.
* Das Aufgeben des Eigentums ist endgültig – klicke erst, wenn du sicher nichts mehr ändern willst.
* Die Ausgabe ist nur der erste Schritt: Vor dem Handel musst du selbst einen Pool anlegen und Liquidität hinzufügen.

## FAQ

### F: Welche Chains funktionieren?

**A:** Jedes EVM-Netzwerk, das deine Wallet hinzufügen und auswählen kann – auch neue und seltene Chains, die die Hauptseite nicht führt. Nicht-EVM-Chains (Solana, TON, Sui, Tron) laufen nicht über diese Seite, dafür gibt es die jeweiligen Sites.

### F: Worin unterscheidet sich die Seite von der Hauptseite?

**A:** Die Hauptseite ist nach integrierten Netzwerken und 7 Token-Typen gegliedert, das Deployment läuft über die Plattformseite. Die Any-Chain-Seite kennt nur Standard-Token und reinen Gebühren-Token, den Bytecode deployt deine Wallet direkt – die bessere Wahl für neue Chains.

### F: Was kostet es?

**A:** Der FEE-Bereich zeigt die Gebühr für dieses Deployment, maßgeblich ist die Anzeige nach dem Verbinden der Wallet; Gas erhebt das Netzwerk zusätzlich.

### F: Kann ich Name oder Angebot nach dem Deployment ändern?

**A:** Nein. Name, Symbol, Dezimalstellen und Gesamtangebot sind nach dem Deployment unveränderlich – prüfe sie vor dem Absenden.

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
