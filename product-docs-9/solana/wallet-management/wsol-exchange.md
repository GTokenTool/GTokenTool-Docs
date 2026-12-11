---
description: "SOL und WSOL im Verhältnis 1:1 tauschen; laut Seite zeitweise kostenlos, Auspacken nur komplett."
---

# WSOL tauschen

Das Tool **WSOL tauschen** von GTokenTool wandelt natives SOL und Wrapped SOL (WSOL) ineinander um, im Verhältnis **1 SOL = 1 WSOL**, ohne AMM und ohne Slippage. Praktisch, wenn du WSOL für DeFi, Market Making oder Batch-Trading brauchst.

Die Gebühr auf der Seite ist als **zeitweise kostenlos** gekennzeichnet (keine Servicegebühr). Beim ersten Einpacken von SOL in WSOL entsteht automatisch ein WSOL-Token-Konto, das etwa **0,00204 SOL** Miete bindet; beim Auspacken und Schließen des Kontos kommt sie zurück. Technisch bedingt lässt sich **WSOL → SOL nur komplett** tauschen.

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Beim Einpacken genug SOL (einzupackender Betrag, Miete und Netzwerkgebühr); beim Auspacken WSOL im Wallet.
3. Netzwerk **Solana Mainnet** wählen. Demo-Screenshots können „Connect“ ohne echte Verbindung zeigen – verbinde in der Praxis und wähle Mainnet.

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne: [https://sol.gtokentool.com/zh-CN/walletManagement/WSOL](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)

Die Standardrichtung ist **SOL → WSOL**.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-top.png" alt="Formular zum Einpacken von WSOL"><figcaption><p>Einpack-Richtung: SOL oben, WSOL unten</p></figcaption></figure>

### 2. Betrag eingeben und Einpacken bestätigen

Gib den Betrag ein oder nutze **25 % / 50 % / 75 % / MAX**. Prüfe den Kurs von 1:1, klicke auf Verbinden/Bestätigen und signiere in der Wallet.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-bottom.png" alt="Einpacken bestätigen"><figcaption><p>1 SOL = 1 WSOL; nach der Prüfung signieren</p></figcaption></figure>

### 3. Auf Auspacken umschalten (WSOL → SOL)

Klicke auf den „Tauschen“-Pfeil in der Mitte, um auf WSOL → SOL zu wechseln. Die Prozent-Buttons verschwinden; die Seite weist weiterhin darauf hin, dass WSOL nur komplett in SOL getauscht werden kann.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-unwrap.png" alt="Auspack-Richtung WSOL"><figcaption><p>Auf WSOL → SOL umschalten (nur komplett)</p></figcaption></figure>

{% hint style="warning" %}
Auspacken geht nur komplett. Willst du nur einen Teil deiner WSOL losschlagen, verarbeite ihn zuerst in einem anderen Tool oder packe von Anfang an nur die benötigte Menge ein.
{% endhint %}

### 4. Auspacken bestätigen

Nach der Bestätigung signierst du. War das Auspacken erfolgreich und das WSOL-Konto geschlossen, kommt die zuvor gebundene Miete zurück.

## Ergebnis und Hinweise

* Die SOL-/WSOL-Guthaben im Wallet ändern sich wie erwartet; prüfbar auf [Solscan](https://solscan.io).
* Maßgeblich ist „zeitweise kostenlos“ auf der Seite; Netzwerkgebühren erhebt die Chain weiterhin.
* Die etwa 0,00204 SOL Miete aus dem ersten Einpacken kommt zurück, wenn das WSOL-Konto geschlossen wird (vollständiges Auspacken).

## FAQ

### F: Gibt es Slippage?

**A:** Nein. Es ist ein 1:1-Ein- und Auspacken ohne AMM.

### F: Warum lässt sich beim Auspacken nicht nur ein Teil tauschen?

**A:** Das liegt am Mechanismus des WSOL-Kontos; die Seite verlangt den vollen Betrag.

### F: Warum fehlt beim Einpacken etwas SOL?

**A:** Neben dem eingepackten Betrag braucht das erste Anlegen des WSOL-Kontos etwa 0,00204 SOL Miete, dazu kommen Netzwerkgebühren.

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
