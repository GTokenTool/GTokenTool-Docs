---
description: Text oder Hex-Daten in die calldata einer Transaktion schreiben – mit einer Wallet oder im Batch.
---

# EVM-Inschriften

Beim Inscriben wird kein Mint-Vertrag aufgerufen: Ein UTF-8-Text oder Hex-Daten landen unverändert in der calldata der Transaktion, die an die eigene Wallet geht – mit 0 nativer Währung. Eine erfolgreiche Transaktion heißt nur, dass die Daten on-chain sind; ob die Inschrift gültig ist, entscheidet der Indexer des jeweiligen Protokolls.

## Vorbereitung

1. Inscriber öffnen: [https://www.gtokentool.com/tool/inscriber?chainId=56](https://www.gtokentool.com/tool/inscriber?chainId=56), oben in der Leiste das Zielnetzwerk wählen.
2. Inhalt vorbereiten: normaler Text, JSON im BSC-20-Stil oder direkt Hex-calldata. Maximal 64 KB pro Inschrift, mehr Inhalt kostet mehr Gas.
3. Eine einzelne Wallet verbindest du einfach; für mehrere Wallets importierst oder erzeugst du sie vorher im lokalen Wallet-Tresor. Kosten: nur On-Chain-Gas, keine Plattformgebühr.

## Schritte

### 1. Vorlage wählen oder Inhalt eingeben

In der Karte „Inschrift-Daten“ oben rechts zwischen `Textmodus` und `Hex` wechseln. Unter `Vorlagen` gibt es „Allgemeiner Text · Raw“, „BSC-20-Mint-Vorlage“ und „Eigenes JSON“; `Vorlage einfügen` schreibt sie ins Feld, danach nach Bedarf anpassen. Unter dem Feld stehen live die Bytes, etwa `59 bytes · maximal 64 KB pro Inschrift`.

<figure><img src="../../.gitbook/assets/en-tool-ins-data.png" alt=""><figcaption><p>Vorlage einfügen oder selbst schreiben – die Bytes stehen darunter</p></figcaption></figure>

Kodiert wird unverändert als UTF-8: Die JSON-Reihenfolge bleibt, Zeichen werden nicht automatisch ergänzt – was du eingibst, steht genauso on-chain.

### 2. Transaktionsvorschau prüfen

Rechts listet die „Transaktionsvorschau“ alles Wichtige vor der Signatur: Sende-Wallet, Empfängeradresse (die eigene Wallet), mitgesendeter Betrag `0 BNB`, Wallet-Guthaben, geschätztes Gas und Gasverbrauch sowie die endgültige Calldata und den Inhalts-Hash.

<figure><img src="../../.gitbook/assets/en-tool-ins-preview.png" alt=""><figcaption><p>Vor der Signatur calldata und geschätztes Gas prüfen</p></figcaption></figure>

Mit `Kopieren` oben rechts an der Calldata legst du eine Kopie ab; der Inhalts-Hash muss zu den Daten passen, die du anderswo geprüft hast.

### 3. Erweiterte Einstellungen bei Bedarf

Unter „Erweiterte Einstellungen“ kannst du `Gas Price (Gwei)` (leer = automatisch), `Gas Limit` (leer = automatische Schätzung), `Anzahl` (1–50 pro Wallet) und minimale/maximale Verzögerung (Sekunden) setzen; im Batch-Modus zusätzlich `Gleichzeitige Wallets` (1 bis 5, Standard 1 = nacheinander).

<figure><img src="../../.gitbook/assets/en-tool-ins-advanced.png" alt=""><figcaption><p>Erweitert: Gas, Anzahl, Verzögerung und Parallelität</p></figcaption></figure>

### 4. Prüfen und inscriben

Auf `Prüfen und inscriben` klicken; das Fenster „Inschrift-Transaktion bestätigen“ zeigt Wallet, Chain, Empfängeradresse, Betrag, Datengröße und die kompletten Daten, die geschrieben werden. Passt alles, `Signieren und senden` klicken und in der Wallet bestätigen.

<figure><img src="../../.gitbook/assets/en-tool-ins-confirm.png" alt=""><figcaption><p>Das Bestätigungsfenster zeigt Wallet, Chain, Datengröße und den vollen Inhalt</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach der Bestätigung stecken die Daten in der calldata dieser Transaktion; die „lokale Ausführungshistorie“ hält Hash und Status fest, mit `Eintrag kopieren` exportierst du sie zur Kontrolle.
* Inscriben gelungen ist nicht gleich Mint gelungen: Ob ein Ticker zum ersten Mal auftaucht, wie hoch Gesamtmenge und Holder-Guthaben sind, berechnet der Indexer des Protokolls – die Seite gibt diesen Status nicht vor.
* Bei derselben Wallet wird zuerst der pending Nonce gelesen, dann fortlaufend mit nonce + 1 gesendet; erst wenn alles raus ist, wird gesammelt auf Belege gewartet. Läuft im selben Browser ein zweiter Tab, blockiert die Seite den zweiten Durchlauf.
* Im Batch-Modus signieren die Wallets aus dem lokalen Tresor nacheinander, die Schlüssel werden nicht hochgeladen; mit „nach Fehlschlag mit anderen Wallets weiter“ überspringst du fehlgeschlagene Wallets.
* Inhalte lassen sich nach dem On-Chain-Schreiben nicht mehr ändern – vor dem Absenden Calldata und Hash gegenprüfen.

## FAQ

### F: Warum ist der Empfänger die eigene Wallet?

**A:** Diese Art Inschrift hat keinen Mint-Vertrag, die Daten sind der Inhalt. Eine Transaktion an sich selbst überträgt nichts, sie schreibt nur die calldata on-chain.

### F: Brauche ich eine Vertragsadresse?

**A:** Nein. Das Tool baut eine normale EVM-Transaktion – es braucht nur Inhalt, Wallet und Netzwerk.

### F: Muss ich bei vielen Wallets jede einzeln bestätigen?

**A:** Nein. Im Batch-Modus signieren die Wallets aus dem Tresor lokal und senden nacheinander (oder parallel in der gewählten Zahl); die Schlüssel bleiben lokal.

### F: Wie groß darf eine Inschrift sein?

**A:** Maximal 64 KB pro Inschrift. Mehr Inhalt heißt mehr calldata und mehr Gas; über dem Limit warnt das Feld direkt.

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
