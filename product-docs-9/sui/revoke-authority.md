---
description: "Rechte auf Sui abgeben: Präge- oder Freeze-Rechte auf der Verwaltungsseite niederlegen."
---

# Rechte auf Sui abgeben

Die Sui-Verwaltungsseite von GTokenTool enthält die Funktion „Rechte abgeben“: „Token verwalten“ öffnen, Token suchen oder auswählen, auf den Tab „Rechte abgeben“ wechseln, die gewünschten Rechte anhaken und absenden – ohne auf eine andere Seite zu gehen. Das Abgeben ist unumkehrbar; prüfe Token und Rechtstyp vor dem Absenden.

Dieser Vorgang **kostet keine Plattformgebühr (0 SUI)**, es fällt nur Netzwerk-Gas an.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush): [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Etwas SUI in der Wallet für das Netzwerk-Gas.
3. Die aktuelle Wallet braucht das Recht, das du abgeben willst (Prägen / Freeze).

## Schritte

### 1. „Token verwalten“ öffnen und Wallet verbinden

Token verwalten: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Prüfe oben rechts „Mainnet“ und klicke auf „Wallet verbinden“; am besten mit Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Oben rechts Wallet verbinden"><figcaption><p>Oben rechts Mainnet prüfen und auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Token suchen oder auswählen

Gib unter „Token suchen“ die Token-Adresse ein und klicke auf „Suchen“, oder klicke unter „Meine Token“ direkt den Token an.

<figure><img src="../.gitbook/assets/sui-manage-revoke-pick.png" alt="Token suchen oder auswählen"><figcaption><p>Token suchen oder aus „Meine Token“ auswählen</p></figcaption></figure>

### 3. Auf „Rechte abgeben“ wechseln und Rechte anhaken

Klicke oben auf den Tab „Rechte abgeben“. Die Seite zeigt die Token-Adresse und zwei Schalter:

* **Freeze-Recht abgeben**
* **Präge-Recht abgeben**

Hake an, was du abgeben willst, prüfe alles und klicke auf „Ausgewählte Rechte abgeben“. Die Seite warnt: „Dieser Vorgang ist unumkehrbar – gib nur Rechte ab, die du sicher nicht mehr brauchst.“

<figure><img src="../.gitbook/assets/en-sui2-manage-revoke.png" alt="Token-Verwaltung"><figcaption><p>Token-Verwaltung: Aktionsbereich des jeweiligen Tabs</p></figcaption></figure>

### 4. In der Wallet bestätigen

Bestätige die Transaktion im Wallet-Fenster. Die Gebühr beträgt 0 SUI, es fällt nur Netzwerk-Gas an.

## Ergebnis und Hinweise

* Das Abgeben von Rechten ist **unumkehrbar**: Nach dem Abgeben des Präge-Rechts ist kein Nachprägen mehr möglich, nach dem Abgeben des Freeze-Rechts kein Sperren/Entsperren von Adressen.
* Nur Wallets mit dem jeweiligen Recht können es abgeben; ist es bereits übertragen, geht es nicht.
* Prüfe vor dem Absenden Token und Rechtstyp, damit du nicht versehentlich den laufenden Betrieb lahmlegst.
* Die Plattformgebühr beträgt 0 SUI, es fällt nur Netzwerk-Gas an.

## FAQ

### F: Wo finde ich „Rechte abgeben“?

**A:** „Token verwalten“ öffnen, Token auswählen und auf den Tab „Rechte abgeben“ klicken – eine eigene Seite braucht es nicht.

### F: Kann ich abgegebene Rechte zurückholen?

**A:** Nein. Einmal on-chain abgegeben, sind die Rechte weg. Prüfe Token und Rechtstyp vor der Aktion.

### F: Was ist der Unterschied zwischen Präge- und Freeze-Recht?

**A:** Ohne Präge-Recht kannst du keine neuen Token prägen; ohne Freeze-Recht keine Adressen sperren oder entsperren. Beide lassen sich getrennt abgeben.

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
