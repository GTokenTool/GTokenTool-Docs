---
description: "Solana-Sammeltransfer: mit einer Signatur SOL oder SPL-Token an viele Adressen senden."
---

# Batch-Überweisung auf Solana

Das Sammeltransfer-Tool von GTokenTool sendet SOL oder SPL-Token von **einer Wallet** an viele Adressen: Token eintragen, Empfängeradressen und Beträge einfügen oder hochladen, bestätigen und in Batches signiert senden. Ideal für Airdrops, Belohnungen und das Verteilen auf viele Adressen.

Die Servicegebühr der Plattform beträgt **0,004 SOL pro Transaktion**. Pro Transaktion sind bis zu **19** Adressen bei SOL und bis zu **8** Adressen bei SPL-Token möglich; längere Listen werden auf mehrere Transaktionen aufgeteilt und brauchen mehrere Signaturen.

## Videotutorial

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Die zu sendenden SOL oder SPL-Token sowie die Liste der Empfängeradressen.
3. Genug SOL in der Wallet: neben der Servicegebühr auch für Netzwerkgebühren; ist eine Empfängeradresse neu, belegt der SOL-Empfang zusätzlich etwa **0,001 SOL** Miete für das Konto.
4. Netzwerk **Mainnet (Main)** wählen. Demo-Screenshots können „Connect“ ohne echte Verbindung zeigen – verbinde in der Praxis die Wallet und wähle Mainnet.

## Schritte

### 1. Sammeltransfer öffnen und Wallet verbinden

Öffne: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer)

Wähle oben rechts **Solana Mainnet** und klicke auf „Connect“, um die Wallet zu verbinden. Nach erfolgreicher Verbindung zeigt der Bestätigungsbereich Guthaben und weitere Informationen.

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-form.png" alt="Formular für den Sammeltransfer"><figcaption><p>Sammeltransfer-Formular (Asset / Empfängeradresse / Bestätigung)</p></figcaption></figure>

### 2. Zu sendendes Asset wählen

Trage unter „Zu sendendes Asset“ die Mint-Adresse des Tokens ein; **leer lassen, um SOL im Batch zu senden**. Danach siehst du das passende Guthaben. SPL-Token-2022 mit Transfergebühr werden unterstützt.

Die Seite weist darauf hin: Eine neue Adresse braucht beim ersten SOL-Empfang etwa **0,001 SOL** Miete; an neue Adressen solltest du mehr als **0,002 SOL** senden, damit das Guthaben für die weitere Nutzung reicht.

### 3. Empfängeradressen und Mengen eintragen

Fülle den Bereich „Empfängeradresse“ zeilenweise im Format:

```
Adresse,Menge
```

Du kannst auch nur Adressen eintragen und danach über „Menge automatisch ausfüllen“ einheitlich ergänzen. Unterstützt werden:

* **Datei hochladen**: eine Liste aus Adressen oder „Adresse,Menge“ importieren
* **Leeren**: den aktuellen Eingabebereich leeren
* **+ Zufällige Adresse**: Zufallsadressen zum Ausprobieren erzeugen (für echte Transfers durch echte Empfänger ersetzen)

Das System entfernt Duplikate und zeigt die Zahl der verbleibenden Adressen. Der Bereich „Bestätigung“ rechts fasst benötigte Gesamtmenge, Guthaben und Adresszahl zusammen.

### 4. Menge automatisch ausfüllen (optional)

Klicke auf „Menge automatisch ausfüllen“ und wähle:

* **Einheitlicher Betrag**: alle Adressen erhalten dieselbe Menge
* **Zufällig im Bereich**: jede Adresse erhält eine zufällige Menge zwischen Minimum und Maximum

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-same.png" alt="Automatisch einheitlichen Betrag ausfüllen"><figcaption><p>Menge automatisch ausfüllen: einheitlicher Betrag</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-range.png" alt="Automatisch zufällig im Bereich ausfüllen"><figcaption><p>Menge automatisch ausfüllen: zufällig im Bereich</p></figcaption></figure>

### 5. Prüfen und Transaktion senden

Wenn die Zusammenfassung rechts stimmt, klicke auf den Sende-Button neben „Connect“ (nach dem Verbinden „Transaktion senden“). Die Wallet fragt nach der Bestätigung; signiere die Batches nacheinander.

* SOL: maximal 19 Adressen pro Transaktion
* SPL: maximal 8 Adressen pro Transaktion

Überschreitet die Adressliste das Limit pro Transaktion, sind mehrere Signaturen nötig. Danach zeigt die Seite das Ergebnis des Transfers.

{% hint style="info" %}
Private Schlüssel und Signaturen bleiben im Frontend; die Plattform speichert deine privaten Schlüssel nicht. Wenn dir das nicht reicht, nutze eine neue Wallet mit wenig Guthaben.
{% endhint %}

## Ergebnis und Hinweise

* Wenn die Seite Erfolg meldet und du die Transaktion auf [Solscan](https://solscan.io) per Hash oder Empfängeradresse findest, ist der Batch on-chain.
* Gebühren und Limits richten sich nach dem Hinweis unten auf der Seite (derzeit 0,004 SOL pro Transaktion; SOL 19 Adressen, SPL 8 Adressen).
* Neue Empfängeradressen belegen beim SOL-Empfang Miete; bei zu kleinen Beträgen kann die Adresse danach kaum noch Transaktionen auslösen.

## FAQ

### F: Kann jede Adresse eine andere Menge erhalten?

**A:** Ja. Trage zeilenweise `Adresse,Menge` ein oder nutze „Zufällig im Bereich“ für unterschiedliche Mengen.

### F: Wie importiere ich Empfängeradressen?

**A:** Du kannst sie einfügen oder über „Datei hochladen“ importieren. Unterstützt werden reine Adresslisten und das Format „Adresse,Menge“.

### F: Adressen und Guthaben stimmen, warum schlägt es trotzdem fehl?

**A:** Meist liegt es an einem Node- oder Netzwerk-Aussetzer. Wechsle den Node, lade neu und versuche es erneut; prüfe außerdem, ob das SOL-Guthaben für Service- und Netzwerkgebühr reicht.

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
