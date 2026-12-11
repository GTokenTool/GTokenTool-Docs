# Energie auf Tron mieten

Mit dem Energie-Tool von GTokenTool kaufst du TRON-Energie für eine feste Laufzeit: Menge und Laufzeit wählen, mit der Wallet bezahlen, und die Energie wird auf die zahlende Adresse delegiert – in der Regel innerhalb von **6 Sekunden**. Eine TRC-20-Überweisung verbraucht rund 32.000 Energie; Energie zu mieten ist meist günstiger, als TRX zu verbrennen.

Eine Bestellung startet bei **65.000** Energie und reicht bis **2.000.000.000**; als Laufzeit stehen 15 Minuten, 1 Stunde, 3 Stunden und 1 Tag zur Wahl. Der Preis richtet sich nach dem Markt und ist auf **100 sun pro Energie** gedeckelt – liegt der Markt darüber, wird die Bestellung gestoppt.

## Vorbereitung

1. TronLink oder eine andere Browser-Wallet, die das TRON-Objekt bereitstellt.
2. Genug TRX in der Wallet für Miete und Netzwerkgebühr; die Energie wird an die zahlende Adresse delegiert.
3. Überlege, wie viel Energie du brauchst: eine normale TRC-20-Überweisung kostet rund 32.000 Energie, die kleinste Mietmenge ist 65.000.
4. Wähle im Netzwerk „Mainnet“.

## Schritte

### 1. Energieseite öffnen

Öffne die Seite: [https://tron.gtokentool.com/energy](https://tron.gtokentool.com/energy)

Die Seite zeigt den aktuellen Marktpreis für Energie, die minimale und maximale Bestellmenge sowie die verfügbaren Laufzeiten.

<figure><img src="../.gitbook/assets/en-tron2-energy-form.png" alt="Energie-Bestellung"><figcaption><p>Menge und Laufzeit eintragen</p></figcaption></figure>

### 2. Wallet verbinden

Klicke oben rechts auf „Wallet verbinden“ und gib TronLink frei. Die Energie wird an die Wallet-Adresse delegiert, mit der du bezahlst; die „Zahlung an“-Adresse auf der Seite ist die Empfangsadresse des Marktes und muss nicht ausgefüllt werden.

### 3. Menge eintragen

Trage unter „Mietmenge“ die gewünschte Energiemenge ein, pro Bestellung 65.000–2.000.000.000. Die Schnellauswahl fügt 65.000, 100.000 oder 1.000.000 Energie hinzu.

### 4. Laufzeit wählen

15 Minuten, 1 Stunde, 3 Stunden oder 1 Tag. Längere Laufzeiten kosten nur wenig mehr – nimm, was du tatsächlich brauchst.

### 5. Angebot prüfen

Nach der Eingabe siehst du rechts die Bestelldaten, den zu zahlenden Betrag und die „geschätzten möglichen Überweisungen“. Das Angebot wird zum Festpreis geschätzt; der tatsächliche Preis richtet sich nach dem Markt zum Bestellzeitpunkt und ist durch die Obergrenze von 100 sun pro Energie geschützt.

Beispiel: 100.000 Energie für 1 Stunde kosten laut Seite etwa **8,75 TRX** – genug für rund 3 normale TRC-20-Überweisungen.

<figure><img src="../.gitbook/assets/en-tron2-energy-quote.png" alt="Energie-Angebot"><figcaption><p>Bestelldaten, Betrag und geschätzte Überweisungen</p></figcaption></figure>

### 6. Bezahlen und Eingang prüfen

Klicke auf „Jetzt bezahlen“ und bestätige die Transaktion in der Wallet. Nach der Zahlung ist die Energie meist nach rund 6 Sekunden da; die Seite fragt bis zu 90 Sekunden lang nach. Danach kannst du direkt weiter senden.

{% hint style="info" %}
Energie ist ein Nutzungsrecht für eine feste Laufzeit und verfällt danach – kein Staking von TRX, keine Wartezeit zum Auftauen.
{% endhint %}

## Ergebnis und Hinweise

* Energie wird zum Marktpreis gekauft, minimal 65.000 pro Bestellung, Obergrenze 100 sun pro Energie.
* Bestellungen werden nur angelegt, wenn sie zum Angebot ausgeführt werden können; Teilerfüllung wird nicht akzeptiert – scheitert die Miete, wird nichts abgebucht.
* Die Energie wird an die zahlende Wallet-Adresse delegiert und ist meist nach rund 6 Sekunden verfügbar.
* TRC-20-Überweisungen verbrauchen Energie; Bandbreite deckt nur die Größe der Transaktion ab. Halte trotzdem etwas TRX in der Wallet.
* Nach Ablauf verfällt die Energie; für weitere Transaktionen einfach neu bestellen.

## FAQ

### F: Wird bei einer gescheiterten Miete abgebucht?

**A:** Nein. Eine Bestellung entsteht nur, wenn sie ausgeführt werden kann; Teilerfüllung wird nicht akzeptiert, und eine nicht ausgeführte Miete kostet nichts.

### F: Muss ich für die Miete TRX staken?

**A:** Nein. Du kaufst Energie für eine feste Laufzeit; sie verfällt danach. Kein Staking, keine Wartezeit zum Auftauen.

### F: Warum sind mindestens 65.000 nötig?

**A:** Der Markt lehnt Bestellungen mit 64.000 oder weniger ab. Das Tool startet deshalb bei 65.000, damit keine Bestellung von vornherein scheitert.

### F: Wie schnell ist die Energie verfügbar?

**A:** Meist nach rund 6 Sekunden. Die Seite fragt bis zu 90 Sekunden lang nach und meldet dann, dass du weitermachen kannst.

### F: Energie oder Bandbreite?

**A:** TRC-20-Überweisungen verbrauchen Energie, Bandbreite deckt nur die Größe der Transaktion. Fehlt beides, scheitert die Transaktion – halte deshalb etwas TRX in der Wallet.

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
