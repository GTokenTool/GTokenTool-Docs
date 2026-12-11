---
description: "Solana-Einsammeln im Batch: SOL oder Token aus vielen Wallets auf einer Empfängeradresse bündeln."
---

# Guthaben im Batch einsammeln

Das Einsammel-Tool von GTokenTool holt SOL oder SPL-Token aus **vielen Wallets** auf **eine Empfängeradresse**. Nach dem Import der Wallets wählst du „Alles senden / Einsammelmenge / Guthaben behalten“ und führst alles im Batch aus – statt jede Überweisung einzeln anzustoßen.

Die Servicegebühr der Plattform beträgt **0,0005 SOL pro Adresse** (gezählt werden die tatsächlich eingesammelten Adressen). Laut Seitenhinweis passen etwa **8** SOL-Wallets oder etwa **5** Token-Wallets in eine Transaktion; maßgeblich ist der Hinweis auf der Seite vor dem Absenden.

## Videotutorial

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) zum Verbinden der Seite und Prüfen des Ergebnisses.
2. Die privaten Schlüssel der einzusackenden Wallets (oder Wallets, die bereits im „lokalen Wallet-Helfer“ gespeichert sind) und die endgültige Empfängeradresse.
3. Jedes Sende-Wallet braucht etwas SOL für Netzwerkgebühren; die Servicegebühr richtet sich nach den eingesammelten Adressen.
4. Netzwerk **Mainnet (Main)** wählen. Demo-Screenshots können weiterhin „Connect“ zeigen – verbinde in der Praxis und wähle Mainnet.
5. Vor dem Import privater Schlüssel eignen sich ein eigenes Wallet mit kleinem Guthaben speziell zum Einsammeln; die Schlüssel werden nur im Frontend zum Signieren verwendet und nicht auf einen Server geladen – sichere trotzdem Gerät und Umgebung.

## Schritte

### 1. Einsammel-Seite öffnen

Öffne: [https://sol.gtokentool.com/zh-CN/batchTool/gather](https://sol.gtokentool.com/zh-CN/batchTool/gather)

Wähle oben rechts **Solana Mainnet** und klicke bei Bedarf auf „Connect“, um die Wallet zu verbinden.

<figure><img src="../../.gitbook/assets/02-batch-gather-form-top.png" alt="Oberer Teil der Einsammel-Seite"><figcaption><p>Einsammeln im Batch: Empfängereinstellungen und Wallet-Liste</p></figcaption></figure>

### 2. Empfängeradresse und Token eintragen

* **Empfängeradresse**: die Adresse, auf der die Assets nach dem Einsammeln landen – unbedingt prüfen.
* **Token-Mint**: die Adresse des einzusackenden Tokens; **leer lassen, um SOL einzusacken**. Token-2022 (auch mit Transfergebühr) wird unterstützt; Details stehen im Hinweis auf der Seite.

### 3. Wallets zum Einsammeln importieren

Klicke in der Wallet-Liste auf „Wallet importieren“. Zur Wahl stehen:

* **Lokaler Wallet-Helfer**: bereits lokal gespeicherte Wallets verwenden
* **Manuell importieren**: private Schlüssel einfügen oder hochladen (einer pro Zeile)

<figure><img src="../../.gitbook/assets/02-batch-gather-import-menu.png" alt="Menü zum Importieren von Wallets"><figcaption><p>Einstieg zum Importieren von Wallets</p></figcaption></figure>

Beim ersten manuellen Import zeigt die Seite einen Sicherheitshinweis: Private Schlüssel dienen nur lokal zum Signieren und werden von der Plattform nicht gespeichert; das Web3-Umfeld birgt trotzdem Risiken, daher eignen sich eigene Wallets mit kleinem Guthaben und du solltest prüfen, dass du die offizielle Seite besuchst.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-security-warning.png" alt="Sicherheitshinweis vor dem Import"><figcaption><p>Sicherheitshinweis vor dem Import</p></figcaption></figure>

Füge im Import-Dialog die Schlüssel ein oder lade eine Datei hoch; du kannst sie optional zugleich im lokalen Wallet-Helfer speichern und dann den Import bestätigen.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-modal.png" alt="Dialog für den manuellen Wallet-Import"><figcaption><p>Wallets manuell importieren</p></figcaption></figure>

Nach dem Import zeigt die Liste Adresse, SOL-Guthaben usw. Mit „Aktualisieren“ erneuerst du die Guthaben, mit Löschen entfernst du nicht benötigte Wallets.

### 4. Einsammel-Modus wählen

Wähle unter „Einsammel-Modus“ genau eine Option (keine widersprüchlichen Einstellungen):

* **Alles senden / Alles einsacken**: möglichst das gesamte verfügbare Guthaben des Tokens (oder SOL) senden
* **Einsammelmenge**: jedes Wallet sendet einen festen Betrag
* **Guthaben behalten**: jedes Wallet behält eine bestimmte Menge, der Rest wird gesendet

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-send-all.png" alt="Einsammel-Modus „Alles senden“"><figcaption><p>Einsammel-Modus: Alles senden</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-fixed-amount.png" alt="Einsammel-Modus mit fester Menge oder Restguthaben"><figcaption><p>Einsammel-Modus: Einsammelmenge / Guthaben behalten (Gebühr 0,0005 SOL pro Adresse)</p></figcaption></figure>

### 5. Wallets anhaken und Einsammeln ausführen

Hake die beteiligten Wallets an und klicke auf „Einsammeln“. Das System lässt dich die Empfängeradresse erneut bestätigen – **on-chain ist nichts umkehrbar, prüfe sorgfältig**. Danach wartest du, bis die Ausführung fertig ist; mit Aktualisieren prüfst du, ob das Guthaben auf der Empfängeradresse angekommen ist.

{% hint style="warning" %}
Prüfe die Empfängeradresse vor der Ausführung. Private Schlüssel dienen nur im Frontend zum Signieren; wenn dir das zu unsicher ist, arbeite mit einer neuen Wallet, teste mit kleinen Beträgen und starte erst dann den Batch.
{% endhint %}

## Ergebnis und Hinweise

* Wenn die Guthaben in der Liste sinken, das Guthaben der Empfängeradresse steigt und die Transaktion auf Solscan auffindbar ist, war das Einsammeln erfolgreich.
* Die Gebühr beträgt **0,0005 SOL pro Adresse**; ein Paket umfasst etwa 8 SOL-Wallets oder 5 Token-Wallets pro Transaktion – maßgeblich ist die Seite.
* Reicht das SOL eines Sende-Wallets nicht für die Netzwerkgebühr, scheitert diese Adresse eventuell; lade SOL nach und wiederhole die fehlgeschlagenen Einträge.

## FAQ

### F: Warum scheitern manche Adressen beim Einsammeln?

**A:** Häufig reicht das SOL des Wallets nicht für die Netzwerkgebühr, oder das Netzwerk war überlastet. Sende dem fehlgeschlagenen Wallet etwas SOL, aktualisiere und versuche es erneut.

### F: Speichert die Plattform private Schlüssel?

**A:** Nein. Die Signatur erfolgt im Frontend, die Plattform speichert keine privaten Schlüssel. Nutze trotzdem ein eigenes Wallet mit kleinem Guthaben und prüfe, dass die URL zur offiziellen Seite gehört.

### F: Lässt sich Token-2022 einsammeln?

**A:** Ja, die Seite unterstützt Token-2022 (auch mit Transfergebühr); die genauen Kompatibilitätshinweise stehen neben dem Formular.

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
