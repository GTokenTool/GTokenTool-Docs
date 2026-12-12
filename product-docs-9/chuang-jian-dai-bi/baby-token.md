---
description: "Holder-Dividenden-Token: Die Handelssteuer wird in die Dividenden-Währung getauscht und nach Haltegewicht ausgeschüttet; Deployment auf BSC 0,05 BNB."
---

# Holder-Dividenden-Token

Der Holder-Dividenden-Token tauscht einen Teil der Handelsgebühr in die gewählte Dividenden-Währung und schüttet sie nach Haltegewicht an alle Holder aus, die den Mindestbestand erreichen. Je mehr du hältst und je länger du hältst, desto mehr bekommst du.

## Video-Tutorial

{% embed url="https://youtu.be/iSrT1XM9Aco" %}

Dividenden stammen aus echten Trades – das Volumen bestimmt ihre Höhe. Die Vertragslogik ist komplexer als beim Standard-Token, das Gas beim Handeln entsprechend höher.

## Vorbereitung

1. Eine EVM-Wallet: MetaMask oder eine andere Browser-Wallet, die dein Zielnetzwerk unterstützt. Installation: [MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md).
2. Gebühren: Auf BSC kostet das Deployment des Holder-Dividenden-Tokens **0,05 BNB**; für andere Netzwerke gilt die Erstellungsseite. Gas kommt extra.
3. Token-Daten: Name, Symbol, Dezimalstellen (Standard 18) und Gesamtangebot. Dezimalstellen und Angebot sind nach dem Deployment unveränderlich.
4. Marketing-Wallet: Adresse für die Marketing-Gebühr; „Aktuelle Wallet verwenden“ füllt sie schnell aus.
5. Dividenden-Setup: DEX/Route, Pool-Währung und Dividenden-Währung. Nutze für beide Währungen einen Standard-ERC-20 ohne Steuer.

## Schritte

### 1. Netzwerk wählen und Wallet verbinden

Öffne die Ausgabeseite [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), wähle das Netzwerk im Menü oben und klicke oben rechts auf „Wallet verbinden“; wähle **Injected** (Browser-Wallet wie MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Netzwerk im Menü oben wählen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Beim Verbinden Injected wählen</p></figcaption></figure>

### 2. Holder-Dividende wählen und Basisdaten eintragen

Klicke bei „Token-Typ wählen“ auf **Holder-Dividende** und trage Token-Name, Symbol, Dezimalstellen, Gesamtangebot und die Marketing-Wallet ein.

<figure><img src="../.gitbook/assets/en-holder-form1-2026-12.png" alt=""><figcaption><p>Holder-Dividende wählen und Basisdaten eintragen</p></figcaption></figure>

### 3. Handelspaar und Dividenden-Setup einstellen

Wähle unter „Handelspaar und Dividende“ DEX/Route, Pool-Währung und Dividenden-Währung. Die Dividenden-Währung ist der Token, den die Holder erhalten – etwa BNB oder ein Stablecoin.

Öffne in den „Funktionsoptionen“ die „Kauf-/Verkaufsgebühr“ und lege Kauf-/Verkaufssteuer sowie den Dividenden-Anteil fest; Details wie die Ausschüttungsschwelle trägst du in den aufgeklappten Einstellungen ein. Bei Dividenden-Token dürfen Kauf- und Verkaufs-Dividendengebühr nicht gleichzeitig 0 sein, sonst entstehen keine Dividenden.

<figure><img src="../.gitbook/assets/en-holder-form2-2026-12.png" alt=""><figcaption><p>Dividenden-Währung wählen und Gebühren einstellen</p></figcaption></figure>

### 4. Gebühren prüfen und deployen

Prüfe, dass die „Servicegebühr für dieses Deployment“ **0,05 BNB** beträgt; die Netzwerkgebühr der Wallet kommt dazu. Klicke „Token erstellen“, prüfe Netzwerk, Plattformgebühr und Gas in der Wallet und warte nach dem Bestätigen auf die Chain.

<figure><img src="../.gitbook/assets/en-holder-fee-2026-12.png" alt=""><figcaption><p>Plattformgebühr prüfen und „Token erstellen“ klicken</p></figcaption></figure>

### 5. Nach dem Deployment

Die Seite zeigt die Contract-Adresse und den Einstieg „Token-Verwaltung“. Damit der Token handelbar wird, musst du im Pool-Tool Liquidität hinzufügen; Dividenden entstehen erst mit Handelsvolumen.

## Ergebnis und Hinweise

* Dividenden werden nach Haltegewicht verteilt; Adressen unter dem Mindestbestand bekommen nichts.
* Dividenden stammen aus den Handelsgebühren – bei wenig Volumen fällt wenig aus.
* Nicht verteilte oder beim Umtausch fehlgeschlagene Gebühren gehen zurück in die Marketing-Wallet.
* Standardmäßig wird nur bei DEX-Käufen und -Verkäufen Steuer fällig; mit aktivierter Transfergebühr auch bei Übertragungen zwischen Wallets.
* Dividenden-Verträge brauchen mehr Gas und eignen sich nicht für häufigen Handel auf Chains mit teurem Gas.

## FAQ

### F: Wie bekomme ich Dividenden?

**A:** Halte den Token über dem auf der Seite gesetzten Mindestbestand; sobald Handelsgebühren anfallen, werden sie automatisch nach Haltegewicht verteilt.

### F: Kann ich die Dividenden-Währung wechseln?

**A:** Die Dividenden-Währung wählst du beim Deployment; was danach änderbar ist, zeigt der Vertrag und das Dashboard.

### F: Warum kommen keine Dividenden an?

**A:** Prüfe zuerst, ob der Token echtes Volumen hat, die Dividendengebühr nicht auf 0 steht und dein Bestand die Schwelle erreicht.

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

