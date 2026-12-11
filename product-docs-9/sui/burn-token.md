---
description: "Token auf Sui verbrennen: gehaltene Token auf der Verwaltungsseite vernichten."
---

# Token auf Sui verbrennen

Die Sui-Verwaltungsseite von GTokenTool hat eine integrierte Burn-Funktion: „Token verwalten“ öffnen, Token suchen oder auswählen und auf den Tab „Token verbrennen“ wechseln – schon vernichtest du den Anteil in deiner Wallet, ohne auf eine andere Seite zu gehen. Das Verbrennen senkt das Gesamtangebot dauerhaft und läuft vollständig on-chain.

Die Plattformgebühr beträgt **1 SUI pro Vorgang**, Netzwerk-Gas kommt extra.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush): [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Mindestens **2 SUI** in der Wallet: 1 SUI Gebühr plus Netzwerk-Gas.
3. Die zu verbrennenden Token müssen in der aktuell verbundenen Wallet liegen.

## Schritte

### 1. „Token verwalten“ öffnen und Wallet verbinden

Token verwalten: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Prüfe oben rechts „Mainnet“ und klicke auf „Wallet verbinden“; am besten mit Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Oben rechts Wallet verbinden"><figcaption><p>Oben rechts Mainnet prüfen und auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Token suchen oder auswählen

Gib unter „Token suchen“ die Token-Adresse ein und klicke auf „Suchen“, oder klicke unter „Meine Token“ direkt den Token an, den du verbrennen willst.

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="Token suchen oder auswählen"><figcaption><p>Token suchen oder aus „Meine Token“ auswählen</p></figcaption></figure>

### 3. Auf „Token verbrennen“ wechseln und Menge eintragen

Klicke oben auf den Tab „Token verbrennen“ und trage unter „Betrag“ die Menge ein, die vernichtet werden soll.

<figure><img src="../.gitbook/assets/en-sui2-manage-burn.png" alt="Token-Verwaltung"><figcaption><p>Token-Verwaltung: Aktionsbereich des jeweiligen Tabs</p></figcaption></figure>

### 4. Auf „Verbrennen“ klicken und in der Wallet bestätigen

Prüfe die Menge und klicke auf „Verbrennen“; bestätige die Transaktion im Wallet-Fenster. Die Seite zeigt eine Gebühr von 1 SUI.

### 5. Ergebnis ansehen

Nach der Transaktion zeigt die Seite den Hash; ein Klick darauf führt zu Suiscan mit dem Ergebnis des Verbrennens.

## Ergebnis und Hinweise

* Die Seite zeigt den Transaktions-Hash und Suiscan findet ihn – das Verbrennen war erfolgreich.
* Verbrennen **senkt das Gesamtangebot dauerhaft und lässt sich nicht rückgängig machen** – prüfe Token und Menge vor der Signatur.
* Zum Verbrennen brauchst du die Berechtigung (TreasuryCap) für den Token; vernichten kannst du nur den Anteil, den die aktuelle Wallet hält.
* Die Gebühr beträgt **1 SUI pro Vorgang**, Netzwerk-Gas kommt extra.

## FAQ

### F: Wo finde ich die Burn-Funktion?

**A:** „Token verwalten“ öffnen, Token suchen oder auswählen und oben auf den Tab „Token verbrennen“ klicken.

### F: Kann ich das Verbrennen rückgängig machen?

**A:** Nein. Es senkt das Angebot dauerhaft; nach der Bestätigung ist nichts mehr zu holen. Prüfe die Menge sorgfältig.

### F: Warum heißt es, ich hätte keine Berechtigung?

**A:** Zum Verbrennen brauchst du den TreasuryCap des Tokens (Präge-/Burn-Recht). Ist das Recht an eine andere Adresse übertragen oder abgegeben, geht es nicht weiter.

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
