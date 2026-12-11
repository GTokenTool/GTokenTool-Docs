---
description: "SPL- oder Token-2022-Token bzw. LP auf Solana bis zu einem bestimmten Zeitpunkt sperren; Erstellung 0,02 SOL, Abholung nach Ablauf 0,0001 SOL."
---

# Sperre erstellen

Das Tool **Sperre erstellen** von GTokenTool überträgt eine festgelegte Menge SPL- oder Token-2022-Token (auch LP) in ein eigenes Sperr-Konto, bis der von dir gewählte Freigabezeitpunkt erreicht ist. Während der Sperre ist keine vorzeitige Abholung möglich; es ist eine **Zeitsperre** ohne Preisschutz.

Servicegebühr der Plattform: **0,02 SOL pro Vorgang bei der Erstellung** (Seite: `Gebühr: 0,02 SOL`), dazu Netzwerkgebühr und Miete für das Sperr-Konto. Bei der Abholung nach Ablauf in der **Sperrverwaltung** fallen weitere **0,0001 SOL** plus Netzwerkgebühr an.

{% hint style="info" %}
Der Dokumentationsbaum enthält derzeit nur die Seite „Sperre erstellen“. Diese Seite beschreibt deshalb beide Schritte – **Sperre erstellen** und **Sperrverwaltung**; Einstieg zur Sperrverwaltung: https://sol.gtokentool.com/zh-CN/locks/managementLock
{% endhint %}

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)), Netzwerk **Solana Mainnet**.
2. Die zu sperrenden Token oder LP in der Wallet sowie **0,02 SOL** plus Miete und Netzwerkgebühr als Puffer.
3. Ein Name für die Sperre (wird in die On-Chain-Metadaten geschrieben) und ein **zukünftiger** Freigabezeitpunkt (Anzeige nach lokaler Browserzeit).
4. Die Bereitschaft, zu akzeptieren: Vor Ablauf ist weder Abbrechen noch Verkürzen noch vorzeitige Abholung möglich; die Freigabe erfolgt als **einmaliger Gesamtbetrag**, nicht tagweise.

## Schritte

### A. Sperre erstellen

### 1. Seite öffnen und Wallet verbinden

Öffne: [https://sol.gtokentool.com/zh-CN/locks/createLock](https://sol.gtokentool.com/zh-CN/locks/createLock)

Prüfe oben rechts Chinesisch und **Solana Mainnet** und klicke auf „Connect“.

<figure><img src="../../.gitbook/assets/en-solliq-lock-create.png" alt="Leeres Formular zum Erstellen einer Sperre"><figcaption><p>Sperre erstellen (nicht verbunden / Gebühr: 0,02 SOL)</p></figcaption></figure>

### 2. Token oder LP wählen

Wähle unter „Token oder LP“ aus der Liste oder füge die Mint-Adresse direkt ein. Prüfe das verfügbare Guthaben, bevor du die Menge einträgst.

### 3. Sperrname, Sperrmenge und Freigabedatum eintragen

* **Sperrname**: damit du die Sperre später in der Sperrverwaltung und in On-Chain-Einträgen wiedererkennst.
* **Sperrmenge**: als Anzahl Token; Schnellwahl **25 % / 50 % / 75 % / 100 %**, nie mehr als das Guthaben.
* **Freigabedatum**: ein Datum und eine Uhrzeit in der Zukunft wählen; vor Ablauf ist keine Abholung möglich.

{% hint style="warning" %}
Prüfe die Freigabezeit sorgfältig in deiner lokalen Zeitzone. Eine Sperre lässt sich weder verkürzen noch abbrechen; kontrolliere vor der Ausführung erneut Menge und Asset-Typ (Token oder LP).
{% endhint %}

### 4. Signieren und ausführen

Bestätige die Gebührenzeile **Gebühr: 0,02 SOL**, sende ab und zahle in der Wallet Servicegebühr, Netzwerkgebühr und Miete. Die Token bzw. LP wandern ins Sperr-Konto. Speichere die Transaktionssignatur.

### B. Sperrverwaltung (Abholung nach Ablauf)

### 5. Sperrverwaltung öffnen und **dasselbe** Wallet verbinden, das gesperrt hat

Öffne: [https://sol.gtokentool.com/zh-CN/locks/managementLock](https://sol.gtokentool.com/zh-CN/locks/managementLock)

<figure><img src="../../.gitbook/assets/en-solliq-lock-manage.png" alt="Leere Liste in der Sperrverwaltung"><figcaption><p>Sperrverwaltung (Wallet verbinden / Gebühr: kostenlos)</p></figcaption></figure>

Mit einem anderen Wallet siehst du dieselben Einträge nicht. Ansehen und Filtern sind **kostenlos**; der Status ist meist gesperrt / abholbar / abgeholt.

### 6. Gewünschte Sperre finden

Du kannst nach Token- oder LP-Adresse suchen und nach Token-Sperre, LP-Sperre und Status filtern. Prüfe Sperrmenge und Freigabedatum; abholen kannst du erst, wenn „Abholbar“ angezeigt wird – nach Ablauf gehen die Assets nicht automatisch zurück in die Wallet.

### 7. Nach Ablauf abholen

Klicke auf Abholen und bestätige in der Wallet. Die Auszahlung kostet **0,0001 SOL** plus Netzwerkgebühr. Die Assets gehen an das zur Sperre gehörende Empfangs-Wallet zurück; speichere die neue Transaktionssignatur und aktualisiere die Liste, bis der Status „Abgeholt“ zeigt.

## Ergebnis und Hinweise

* Sperrbar ist jedes SPL / Token-2022 in der Wallet, **auch LP** (eine LP-Sperre belegt, dass der Pool vor Ablauf nicht abgezogen werden kann).
* Freigaberegel: Klippenfreigabe als Einmalbetrag, keine lineare Vesting-Freigabe.
* Bei einer fehlgeschlagenen Transaktion wird keine Erstellungsgebühr berechnet (maßgeblich sind Seite und On-Chain-Ergebnis).
* Willst du dauerhaft auf die Pool-Entnahme verzichten statt zeitlich zu sperren, nutze [Liquidität verbrennen](../liquidity-management/burn-liquidity.md).

## FAQ

### F: Kann ich vor Ablauf etwas zurückholen?

**A:** Nein. Die Sperre lässt sich auch nicht abbrechen oder verkürzen.

### F: Wird die Freigabe in Raten ausgezahlt?

**A:** Nein. Zum Zeitpunkt ist der gesamte Betrag auf einmal abholbar.

### F: Kann ich LP sperren?

**A:** Ja. LP werden nach dem normalen SPL-Ablauf gesperrt.

### F: Wie hoch sind die Gebühren?

**A:** Erstellen **0,02 SOL** plus Miete und Netzwerkgebühr; Abholen **0,0001 SOL** plus Netzwerkgebühr.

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
