# Token auf Tron im Batch senden

Mit dem Batch-Sender von GTokenTool schickst du TRX oder TRC-20-Token von **einer Wallet** an viele Adressen: Adressen und Beträge einfügen oder hochladen, prüfen und mit einer Signatur batcheise versenden. Ideal für Airdrops, Belohnungen und Zahlungen an viele Adressen.

Die Plattformgebühr beträgt **30 TRX pro Batch**, pro Batch sind bis zu **200** Adressen möglich – abgerechnet wird pro Batch, nicht pro Adresse. Netzwerk-Energie kommt extra. TRX und beliebige TRC-20-Token laufen über denselben Ablauf.

## Videotutorial

{% embed url="https://youtu.be/DQ1YmRUB7MM" %}

## Vorbereitung

1. TronLink oder eine andere Browser-Wallet, die das TRON-Objekt bereitstellt.
2. Die TRX oder TRC-20-Token, die du senden willst, sowie die Empfängerliste; die Liste braucht nur zwei Spalten: Adresse, Betrag.
3. Genug TRX in der Wallet: 30 TRX Gebühr pro Batch plus Netzwerk-Energie; Listen mit mehr als 200 Adressen werden in mehrere Batches aufgeteilt.
4. Wähle im Netzwerk „Mainnet“. Der Batch-Vertrag ist nur im Mainnet deployt; im Testnet ist die Funktion deaktiviert.

## Schritte

### 1. Batch-Versand öffnen und Wallet verbinden

Öffne die Seite: [https://tron.gtokentool.com/batchSender](https://tron.gtokentool.com/batchSender)

Klicke oben rechts auf „Wallet verbinden“ und gib TronLink frei; das Netzwerk bleibt auf „Mainnet“.

<figure><img src="../.gitbook/assets/en-tron2-batch-connect.png" alt="Wallet verbinden"><figcaption><p>Oben rechts Netzwerk prüfen und Wallet verbinden</p></figcaption></figure>

### 2. Asset für den Airdrop wählen

* **Token-Adresse leer lassen**: Du sendest natives TRX.
* **TRC-20-Vertragsadresse eintragen**: Du sendest diesen Token. Beim ersten Versand gibst du zuerst die Summe dieses Batches für den Batch-Vertrag frei; danach überträgt ein Aufruf dein Guthaben einzeln an alle Adressen – du musst nicht für jede Adresse signieren.

<figure><img src="../.gitbook/assets/en-tron2-batch-asset.png" alt="Airdrop-Asset wählen"><figcaption><p>Leer lassen für TRX, Vertragsadresse für TRC-20</p></figcaption></figure>

### 3. Empfängerliste vorbereiten

Zwei Wege:

* Direkt ins Eingabefeld einfügen, eine Adresse pro Zeile.
* CSV-, TXT- oder XLSX-Datei hochladen. Die Tabelle braucht nur zwei Spalten: Adresse, Betrag. Das alte `.xls` wird nicht unterstützt – speichere die Datei als `.xlsx` oder CSV.

Auf der Seite kannst du eine Vorlage herunterladen. Vor der Berechnung der Summe werden doppelte Adressen automatisch zu einem Eintrag zusammengefasst und auf der Seite aufgelistet.

<figure><img src="../.gitbook/assets/en-tron2-batch-address.png" alt="Empfängerliste vorbereiten"><figcaption><p>Liste einfügen oder CSV / TXT / XLSX hochladen</p></figcaption></figure>

### 4. Betrag festlegen

Nach der Liste legst du den Betrag fest, auf zwei Arten:

* **Einheitlicher Betrag**: Alle Adressen bekommen denselben Betrag; nach der Eingabe auf „Auf alle anwenden“ klicken.
* **Zufällig im Bereich**: Minimal- und Maximalwert angeben; die Beträge werden zeilenweise zufällig verteilt, mit maximal 6 Nachkommastellen.

Der Betrag muss zu den Dezimalstellen des Tokens passen.

<figure><img src="../.gitbook/assets/en-tron2-batch-amount.png" alt="Betrag festlegen"><figcaption><p>Einheitlicher Betrag oder Zufall im Bereich</p></figcaption></figure>

### 5. Vorschau und Kosten prüfen

Die „Zuordnungsvorschau“ listet jede Zeile mit Adresse und Betrag auf – prüfe sie Zeile für Zeile vor dem Senden.

Die Kosten bestehen aus zwei Teilen:

* **Gebühr**: pro Batch bis 200 Adressen pauschal 30 TRX.
* **Netzwerk-Energie**: per Dry-Run on-chain Zeile für Zeile geschätzt; ohne Daten werden 32.000 Energie als Basis angesetzt, plus 10 % Puffer.

Listen mit mehr als 200 Adressen werden automatisch in aufeinanderfolgende Batches aufgeteilt, jeder Batch kostet 30 TRX.

<figure><img src="../.gitbook/assets/en-tron2-batch-fee.png" alt="Vorschau und Kosten prüfen"><figcaption><p>Zuordnungsvorschau und Kosten prüfen, dann auf „Airdrop starten“ klicken</p></figcaption></figure>

### 6. Signieren und senden

Pro Liste ist nur eine Signatur nötig. Klicke auf „Airdrop starten“ und bestätige im TronLink-Fenster; unten rechts zeigt die Seite Fortschritt und Transaktionsstatus. Danach kannst du die Ergebnisse Zeile für Zeile prüfen.

{% hint style="info" %}
Beim Versand von TRC-20 wird nur die Summe dieses Batches für den Batch-Vertrag freigegeben – andere Guthaben in deiner Wallet bleiben unberührt.
{% endhint %}

## Ergebnis und Hinweise

* Die Seite meldet Erfolg und du kannst den Batch in [TronScan](https://tronscan.org) über Transaktions-Hash oder Empfängeradresse nachprüfen – dann ist er on-chain.
* Pro Batch maximal 200 Adressen; längere Listen werden aufgeteilt, jeder Batch kostet 30 TRX.
* Doppelte Adressen werden vor der Summenberechnung zusammengefasst, damit niemand doppelt bezahlt wird.
* Der Batch-Versand läuft nur im Mainnet; im Testnet ist die Funktion nicht verfügbar.
* Die Netzwerk-Energie wird per Dry-Run geschätzt; tatsächlich zählt der Verbrauch on-chain.

## FAQ

### F: Wird der Batch-Versand pro Adresse abgerechnet?

**A:** Nein. Ein Batch mit bis zu 200 Adressen kostet 30 TRX, dazu kommt die Netzwerk-Energie dieses Batches. Jeder weitere Batch kostet wieder 30 TRX.

### F: Was passiert mit doppelten Adressen in der Liste?

**A:** Sie werden vor der Summenberechnung zu einem Eintrag zusammengefasst; das Ergebnis steht auf der Seite.

### F: Wie viele Adressen kann ich auf einmal senden?

**A:** 200 pro Batch. Längere Listen werden automatisch in aufeinanderfolgende Batches aufgeteilt, jeder zu 30 TRX.

### F: Warum funktioniert der Batch-Versand im Testnet nicht?

**A:** Der Batch-Vertrag ist nur im Mainnet deployt und konfiguriert; im Testnet ist die Funktion abgeschaltet.

### F: Muss ich der Plattform meinen privaten Schlüssel geben?

**A:** Nein. Nach dem Verbinden signierst du mit deiner eigenen Wallet; die Plattform speichert keine privaten Schlüssel.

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
