---
description: "Solana Viele-zu-viele-Überweisung: mehrere Sende-Wallets Zeile für Zeile mehreren Empfängeradressen zuordnen."
---

# Viele-zu-viele-Überweisung auf Solana

Die Viele-zu-viele-Überweisung von GTokenTool verteilt gezielt von **mehreren Sende-Wallets an mehrere Empfängeradressen**: Zeile N der Sende-Schlüssel gehört zu Zeile N der Empfängeradressen. Jedes Paar signiert mit seinem eigenen Sende-Wallet und zahlt seine Gebühren – praktisch für den Ausgleich zwischen vielen Konten. Sie lässt sich mit der [Batch-Überweisung](transfer-token.md) (eins zu vielen) kombinieren und bei Bedarf mit dem [Einsammeln im Batch](batch-collection.md) abschließen.

Die Servicegebühr der Plattform beträgt **0,001 SOL pro Paar** und wird vom **Sende-Wallet des jeweiligen Paars** gezahlt (zuzüglich Netzwerkgebühr).

## Videotutorial

{% embed url="https://youtu.be/vBxTNOHb1wE" %}

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) zum Verbinden der Seite (falls die Seite das verlangt).
2. Die **privaten Schlüssel aller Sende-Adressen** und die **Empfängeradressen** in genau passender Reihenfolge (Zeile N Schlüssel → Zeile N Empfängeradresse).
3. Jedes Sende-Wallet braucht genug SOL für die Servicegebühr von **0,001 SOL** und die Netzwerkgebühr sowie das zu sendende Asset.
4. Netzwerk **Mainnet (Main)** wählen. Demo-Screenshots können „Connect“ ohne Verbindung zeigen – wähle in der Praxis Mainnet.
5. Importierte Schlüssel werden nur im Frontend zum Signieren verwendet und nicht hochgeladen; nutze trotzdem ein eigenes Wallet mit kleinem Guthaben und prüfe die offizielle Adresse.

## Schritte

Die Seite besteht aus drei Schritten: **Vorbereiten → Bestätigen → Senden**. Schritt 1 ist mit neuen Screenshots belegt; für die Schritte 2 und 3 gibt es keine neuen Screenshots, die Beschreibung folgt dem aktuellen Text der Seite – maßgeblich ist das Formular online.

### 1. Seite öffnen und „Vorbereiten“ ausfüllen

Öffne: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer)

Wähle oben rechts **Solana Mainnet**. Fülle unter „Vorbereiten“ aus:

* **Token-Adresse**: Mint des zu sendenden Tokens; **leer lassen, um SOL zu senden**
* **Sende-Adressen (private Schlüssel)**: ein Schlüssel pro Zeile; Datei-Upload oder Leeren und neu Eingeben ist möglich
* **Empfängeradressen**: eine öffentliche Adresse pro Zeile, zeilenweise passend zu den Schlüsseln links

Prüfe, dass beide Seiten gleich viele Zeilen haben und die Adressen stimmen, und klicke auf „Weiter“. Unten auf der Seite wird die Gebühr mit etwa **0,001 SOL** angezeigt (pro Paar).

<figure><img src="../../.gitbook/assets/en-solliq-m2m-prepare.png" alt="Vorbereitungsschritt der Viele-zu-viele-Überweisung"><figcaption><p>Viele-zu-viele-Überweisung · Schritt 1: Vorbereiten</p></figcaption></figure>

### 2. „Bestätigen“: Mengen und Abstände festlegen

Unter „Bestätigen“ fasst die Seite Token-Informationen, Zahl der Adresspaare und geschätzte Gebühren zusammen. Hier legst du fest:

**Überweisungsmenge (genau eine Option):**

* **Fester Betrag**: jedes Paar sendet dieselbe Menge
* **Gesamtes Guthaben**: das verfügbare Guthaben des Tokens (oder SOL) wird gesendet
* **Fester Restbetrag**: eine bestimmte Menge bleibt, der Rest wird gesendet
* **Zufälliger Bereich**: zufällig zwischen Minimum und Maximum
* **Eigene Menge**: für jedes Paar eine eigene Menge

**Zeitabstand (optional):**

* **Ohne Abstand**: möglichst parallel senden
* **Fester / zufälliger Abstand**: **der Reihe nach** mit Abstand senden, um kurze Anfrage-Spitzen zu reduzieren

Aktualisiere die Guthaben, prüfe, dass alle Sende-Wallets genug haben, und gehe dann über den Sende-Button zum nächsten Schritt.

{% hint style="warning" %}
On-Chain-Überweisungen sind unumkehrbar. Eine falsche Empfängeradresse bedeutet verlorene Assets – prüfe vor dem Senden Zeile für Zeile.
{% endhint %}

### 3. „Senden“ und Ergebnis prüfen

Im Schritt „Senden“ werden die Transaktionen ausgeführt. Je mehr Adresspaare, desto länger dauert es – lade die Seite während der Ausführung nicht neu. Danach siehst du Status und Transaktionshash jeder Überweisung; kopiere den Hash zur Prüfung nach [Solscan](https://solscan.io).

{% hint style="info" %}
Private Schlüssel werden nur lokal zum Signieren verwendet; die Plattform sammelt oder lädt sie nicht hoch. GTokenTool fragt dich niemals nach privaten Schlüsseln. Nutze ein eigenes Wallet mit kleinem Guthaben und achte beim Kopieren der Schlüssel auf eine sichere Umgebung.
{% endhint %}

## Ergebnis und Hinweise

* Status erfolgreich und der Hash im Explorer auffindbar bedeutet: Das Paar ist on-chain.
* Gebühr **0,001 SOL pro Paar**, gezahlt vom jeweiligen Sende-Wallet; reicht das SOL eines beliebigen Sende-Wallets nicht, kann dessen Paar scheitern.
* „Ohne Abstand“ sendet parallel; mit Abstand wird der Reihe nach gesendet. Maßgeblich sind die tatsächlichen Bezeichnungen auf der Seite (für die Schritte 2 und 3 gibt es diesmal keine neuen Screenshots).

## FAQ

### F: Wie werden private Schlüssel und Empfängeradressen einander zugeordnet?

**A:** Zeilenweise: Der Schlüssel in Zeile N sendet an die Empfängeradresse in Zeile N. Beide Seiten müssen gleich viele Zeilen haben.

### F: Darf jedes Paar eine andere Menge senden?

**A:** Ja. Wähle „Eigene Menge“ oder erzeuge mit „Zufälliger Bereich“ unterschiedliche Mengen.

### F: Sind die privaten Schlüssel sicher?

**A:** Die Schlüssel werden nur im Frontend zum Signieren verwendet und nicht auf einem Server gespeichert. Nutze trotzdem ein eigenes Wallet mit kleinem Guthaben und stelle sicher, dass du die offizielle Seite besuchst.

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
