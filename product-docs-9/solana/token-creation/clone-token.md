---
description: Contract-Adresse eines bestehenden Tokens einfügen, Daten automatisch übernehmen, anpassen und einen neuen, eigenständigen Token anlegen.
---

# Token auf Solana klonen

Das Klon-Tool von GTokenTool liest die Parameter eines bestehenden Solana-Tokens (Name, Symbol, Dezimalstellen, Gesamtangebot, Beschreibung, Logo) und trägt sie automatisch ins Formular ein. Du kannst sie anpassen und mit einem Klick einen neuen Token anlegen – ohne Code und ohne Tippfehler beim Abtippen einzelner Felder.

Der Klon ist ein völlig neuer, eigenständiger Token mit eigener Contract-Adresse; on-chain gibt es keine Verbindung zum Original. Praktisch für Teams und Entwickler, die schnell einen Token gleichen Typs brauchen, ein Prototyp oder ein Testlauf nötig ist.

## Videotutorial

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## Vorbereitung

1. Ein Rechner oder Handy.
2. Ein Solana-Wallet ([Phantom-Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Die Servicegebühr der Plattform beträgt 0,05 SOL. Mit Kontenmiete, Netzwerkgebühr und Kleinigkeiten obendrauf brauchst du im Wallet mehr als 0,05 SOL, meist rund 0,15 SOL. Maßgeblich ist, was die Seite vor dem Absenden anzeigt.
4. Die Contract-Adresse des Tokens, den du klonen willst (eine gültige Solana-Token-Adresse).
5. Eine stabile Verbindung. Klappt etwas nicht, wechsle auf ein stabileres Netz oder schalte den VPN in den globalen Modus.

## Schritte

### 1. Wallet verbinden

Öffne die Klon-Seite: [https://sol.gtokentool.com/zh-CN/Token/cloneToken](https://sol.gtokentool.com/zh-CN/Token/cloneToken)

Oben rechts lässt sich die Sprache umstellen. Wähle das Netzwerk **Main**, klicke dann auf Wallet verbinden und bestätige im Wallet. Der Screenshot zeigt das Testnet – für den echten Einsatz bitte Main wählen.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-19.png" alt=""><figcaption><p>Wallet verbinden und Netzwerk wählen</p></figcaption></figure>

### 2. Contract-Adresse des Tokens einfügen

Füge die Contract-Adresse des Tokens ins Eingabefeld ein.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-56.png" alt=""><figcaption><p>Token-Adresse eingeben</p></figcaption></figure>

Kennst du die Adresse nicht, findest du sie auf Kursplattformen oder on-chain. Hier siehst du, wo die Adresse bei einigen gängigen Plattformen steht:

AVE ([https://ave.ai](https://ave.ai)):

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>Seite von AVE</p></figcaption></figure>

Dexscreener ([https://dexscreener.com](https://dexscreener.com)):

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>Seite von Dexscreener</p></figcaption></figure>

GMGN ([https://gmgn.ai](https://gmgn.ai)):

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>Seite von GMGN</p></figcaption></figure>

PUMP ([https://pump.fun](https://pump.fun)):

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>Seite von PUMP</p></figcaption></figure>

### 3. Gelesene Token-Daten prüfen

Nach der Eingabe liest das Tool die Daten des Original-Tokens und trägt sie ins Formular ein: Name, Symbol, Dezimalstellen, Gesamtangebot, Beschreibung und Logo. Prüfe zuerst, ob es wirklich der Token ist, den du klonen willst.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Token-Daten prüfen</p></figcaption></figure>

### 4. Klon-Daten und Berechtigungen anpassen

Ändere, was du ändern willst – etwa den Namen oder ein neues Logo (empfohlen 1000×1000 Pixel, png, jpg oder gif; klappt der Upload nicht, wechsle das Netzwerk). Was du behalten willst, lässt du unverändert.

Danach legst du in den Berechtigungen fest, ob du auf Update-, Freeze- und Mint-Recht verzichtest. Die Rechte bedeuten dasselbe wie beim normalen Erstellen; Details im Abschnitt „Erweiterte Optionen“ von [Token auf Solana in einem Klick erstellen](token-creation.md).

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Token-Daten anpassen</p></figcaption></figure>

### 5. Absenden und Klon abschließen

Sind die Angaben korrekt, absenden. Bestätige die Transaktion im Wallet mit `Confirm`; danach zeigt ein Fenster die Adresse des neuen Tokens.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>Bestätigung im Wallet</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>Contract-Adresse des Tokens</p></figcaption></figure>

## Ergebnis und Hinweise

* Zeigt das Fenster die neue Token-Adresse und findest du den Token unter „Token verwalten“, ist der Klon fertig.
* Die Contract-Adresse unterscheidet sich vom Original – es ist ein völlig eigenständiger Token.
* Ein aufgegebenes Recht lässt sich nicht zurückholen; prüfe die Berechtigungen vor dem Absenden.

## FAQ

### F: Hat der Klon dieselbe Contract-Adresse (CA)?

**A:** Nein. Auf Solana entsteht jede Contract-Adresse (Mint Address) aus einem eigenen Schlüsselpaar und ist eindeutig. Selbst bei identischen Metadaten bekommt der Klon eine neue Adresse; er ist ein eigenständiges Projekt ohne on-chain Verbindung zum Original.

### F: Was kostet das Klonen?

**A:** Es gilt dieselbe Preislogik wie beim normalen Erstellen: 0,05 SOL Servicegebühr. Dazu kommen Solana-Netzwerkgebühr und Kontenmiete, im Wallet brauchst du also mehr als 0,05 SOL. Maßgeblich ist die Anzeige vor dem Absenden.

### F: Lassen sich Token-2022 klonen?

**A:** Ja. Das Tool übernimmt vor allem die Metadaten des SPL-Tokens; Token-2022 werden ebenfalls unterstützt.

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
