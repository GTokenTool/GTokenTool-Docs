---
description: "Zins-Token (Zinseszins): Das Guthaben wächst mit einem täglichen Zinssatz; Deployment auf BSC 0,05 BNB."
---

# Zins-Token (Zinseszins)

Der Zins-Token lässt das Guthaben über einen festgelegten Zeitraum mit einem täglichen Zinssatz kontinuierlich wachsen: Der Bestand steigt von selbst, nach Ablauf stoppt das Wachstum auf dem Endwert – er fällt nicht auf den Einsatz zurück.

## Video-Tutorial

{% embed url="https://youtu.be/i4z7KIMp0WI" %}

Geeignet für Projekte mit einem klaren Anreiz zum langfristigen Halten. Die Zinseszins-Parameter kannst du beim Deployment setzen oder zunächst aus lassen und später im Token-Dashboard nachtragen; ab dem Start sind sie gesperrt.

## Vorbereitung

1. Eine EVM-Wallet: MetaMask oder eine andere Browser-Wallet, die dein Zielnetzwerk unterstützt. Installation: [MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md).
2. Gebühren: Auf BSC kostet das Deployment des Zins-Tokens **0,05 BNB**; für andere Netzwerke gilt die Erstellungsseite. Gas kommt extra.
3. Token-Daten: Name, Symbol, Dezimalstellen (Standard 18) und Gesamtangebot. Dezimalstellen und Angebot sind nach dem Deployment unveränderlich.
4. Marketing-Wallet: Adresse für die Marketing-Gebühr; „Aktuelle Wallet verwenden“ füllt sie schnell aus.
5. Zinseszins-Parameter: täglicher Zinssatz, Startzeitpunkt und Laufzeit in Tagen. Ohne Aktivierung entstehen nach dem Deployment keine Zinsen.

## Schritte

### 1. Netzwerk wählen und Wallet verbinden

Öffne die Ausgabeseite [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), wähle das Netzwerk im Menü oben und klicke oben rechts auf „Wallet verbinden“; wähle **Injected** (Browser-Wallet wie MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Netzwerk im Menü oben wählen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Beim Verbinden Injected wählen</p></figcaption></figure>

### 2. Zins-Token wählen und Basisdaten eintragen

Klicke bei „Token-Typ wählen“ auf **Zins-Token (Zinseszins)** und trage Token-Name, Symbol, Dezimalstellen, Gesamtangebot und die Marketing-Wallet ein.

<figure><img src="../.gitbook/assets/en-interest-form1-2026-12.png" alt=""><figcaption><p>Zins-Token wählen und Basisdaten eintragen</p></figcaption></figure>

### 3. Zinseszins und Gebühren einstellen

Öffne in den „Funktionsoptionen“ die „Zinseszins-Einstellungen“ und trage täglichen Zinssatz, Startzeitpunkt und Laufzeit in Tagen ein. Nach Ablauf stoppt das Wachstum auf dem Endwert.

Danach stellst du nach Bedarf Kauf-/Verkaufssteuer und Marketing-Rückfluss ein. Die Handelslogik ist komplexer als beim Standard-Token, das Gas entsprechend höher.

<figure><img src="../.gitbook/assets/en-interest-form2-2026-12.png" alt=""><figcaption><p>Zinseszins-Parameter und Gebühren einstellen</p></figcaption></figure>

### 4. Gebühren prüfen und deployen

Prüfe, dass die „Servicegebühr für dieses Deployment“ **0,05 BNB** beträgt; die Netzwerkgebühr der Wallet kommt dazu. Klicke „Token erstellen“, prüfe Netzwerk, Plattformgebühr und Gas in der Wallet und warte nach dem Bestätigen auf die Chain.

<figure><img src="../.gitbook/assets/en-interest-fee-2026-12.png" alt=""><figcaption><p>Plattformgebühr prüfen und „Token erstellen“ klicken</p></figcaption></figure>

### 5. Nach dem Deployment

Die Seite zeigt die Contract-Adresse und den Einstieg „Token-Verwaltung“. Damit der Token handelbar wird, musst du im Pool-Tool noch Liquidität hinzufügen.

## Ergebnis und Hinweise

* Vor dem Start des Zinseszinses sind die Parameter änderbar; ab dem Start sind sie gesperrt.
* Zinseszins abschalten stoppt nur die Zinsen – später lässt er sich wieder einschalten.
* Nach Ablauf endet das Wachstum beim Endwert, ein Rückfall auf den Einsatz findet nicht statt.
* Ohne Zinseszins beim Deployment kannst du ihn später im Token-Dashboard nachtragen.
* Zins-Verträge brauchen mehr Gas und eignen sich nicht für häufigen Handel auf Chains mit teurem Gas.

## FAQ

### F: Kann ich den Zinssatz nach dem Start noch ändern?

**A:** Nein. Vor dem Start geht es, danach sind die Parameter gesperrt.

### F: Was passiert, wenn ich den Zinseszins abschalte?

**A:** Er stoppt nur die Zinsen; das Guthaben bleibt auf dem aktuellen Stand und lässt sich später wieder aktivieren.

### F: Was passiert nach Ablauf?

**A:** Das Wachstum endet, das Guthaben bleibt beim Endwert – ein Rückfall auf den Einsatz findet nicht statt.

### F: Kann ich nach der Ausgabe sofort handeln?

**A:** Nein. Erst Liquidität im Pool-Tool hinzufügen, dann lässt sich der Token kaufen und verkaufen.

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

