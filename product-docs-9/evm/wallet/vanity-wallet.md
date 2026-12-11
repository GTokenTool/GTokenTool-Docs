---
description: Sucht lokal im Browser Schlüssel, bis die Adresse z. B. auf 8888 endet – ein ganz normales EVM-Wallet mit einprägsamer Adresse.
---

# Vanity-Wallet

Die Vanity-Wallet erzeugt Schlüssel, leitet Adressen ab und vergleicht so lange, bis die Adresse den gewünschten Anfang oder das gewünschte Ende hat (am beliebtesten: Endung 8888). Heraus kommt ein ganz normales EVM-Wallet ohne Sonderrechte, das du direkt in MetaMask importieren kannst.

## Vorbereitung

1. Die Seite für das EVM-Wallet-Tool: [https://www.gtokentool.com/wallet/vanity?chainId=56](https://www.gtokentool.com/wallet/vanity?chainId=56).
2. Der gewünschte Anfang oder das Ende. Hex kennt nur `0-9` und `a-f`, zum Beispiel `8888`, `6666` oder `abcd`.
3. Mehr Zeichen heißt längere Suche: 3 Zeichen dauern Sekunden, 4 Zeichen etwa eine halbe Minute, 5 Zeichen gut und gern zehn Minuten oder länger.

## Schritte

### 1. Anfang oder Ende eintragen

Seite öffnen und unter „Endung“ die gewünschten Zeichen eintragen; für einen Anfang gibt es das Feld „Anfang (optional)“ – jeweils ohne `0x`.

<figure><img src="../../.gitbook/assets/wallet-vanity-form.png" alt=""><figcaption><p>Anfang / Endung eintragen und die Suche starten</p></figcaption></figure>

### 2. Suche starten

Auf `Suche starten` klicken: Der Browser erzeugt lokal einen Schlüssel nach dem anderen und vergleicht die Adresse. Lass ihn in Ruhe arbeiten und schließe die Seite nicht.

### 3. Adresse und Schlüssel sichern

Sobald eine Adresse mit Anfang bzw. Endung passt, stoppt die Suche und die Seite zeigt Adresse und Schlüssel. `Schlüssel kopieren` oder `Backup herunterladen` – und sofort offline sichern.

<figure><img src="../../.gitbook/assets/wallet-vanity-result.png" alt=""><figcaption><p>Nach einem Treffer: Adresse und Schlüssel</p></figcaption></figure>

## Ergebnis und Hinweise

* Eine Vanity-Wallet ist ein normales EVM-Wallet ohne Sonderrechte – nur die Adresse ist leicht zu merken und wiederzuerkennen.
* Der Schlüssel entsteht nur lokal und wird nicht hochgeladen; aber was auf diesem Gerät liegt, liegt auf diesem Gerät.
* Schlüssel niemals per Messenger verschicken; auf Fremdrechnern danach die Browserdaten löschen.
* Vanity-Adressen nutzt man meist als Bot- oder Burner-Wallet; größere Beträge gehören ins Hardware-Wallet.

## FAQ

### F: Ist eine Vanity-Wallet sicher?

**A:** Der Schlüssel entsteht lokal, genau wie bei selbst erzeugten Wallets. Exportieren, offline lagern und wie eine Hot-Wallet behandeln.

### F: Wie lange dauert eine Endung mit 4 Zeichen?

**A:** Je nach Zeichenkombination Sekunden bis zig Minuten. Nach dem Start laufen lassen und nicht dauernd neu laden.

### F: Kann ich sie als Haupt-Wallet nutzen?

**A:** Grundsätzlich ja, aber Vanity-Adressen sind meist für Bots oder kleine Beträge gedacht; langfristige Mittel gehören ins Hardware-Wallet.

### F: Kann ich mehrere auf einmal erzeugen?

**A:** Ja, mit „Wallets im Batch erzeugen“ bekommst du eine ganze Reihe Adressen und Schlüssel.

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
