---
description: "Blackhole-Dividenden-Token: Ein Teil der Handelssteuer wird verbrannt, ein Teil belohnt die Burner; Deployment auf BSC 0,01 BNB."
---

# Blackhole-Dividenden-Token ausgeben

Der Blackhole-Dividenden-Token zieht bei Kauf und Verkauf eine Gebühr ein: Ein Teil wandert in die Blackhole-Adresse und wird verbrannt, ein Teil belohnt die Holder, die ihre Token selbst dorthin schicken. In welcher Währung ausgeschüttet wird und wie die Steuer aufgeteilt ist, legst du beim Deployment fest; die Dividenden-Währung ist danach nicht mehr änderbar.

Dividenden entstehen nur aus echtem Handelsvolumen und tatsächlichen Burns – sie fallen nicht vom Himmel. Die Vertragslogik ist komplex und das Gas beim Handeln höher; auf Chains mit teurem Gas wie Ethereum ist der Typ nicht zu empfehlen.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=N_6A1fiSdr8" %}

## Vorbereitung

1. Eine EVM-Wallet: MetaMask oder eine andere Browser-Wallet, die dein Zielnetzwerk unterstützt. Installation: [MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md).
2. Gebühren: Auf BSC kostet das Deployment des Blackhole-Dividenden-Tokens **0,01 BNB**; für andere Netzwerke gilt die Erstellungsseite. Gas kommt extra.
3. Token-Daten: Name, Symbol, Dezimalstellen (Standard 18) und Gesamtangebot. Dezimalstellen und Angebot sind nach dem Deployment unveränderlich.
4. Marketing-Wallet: Adresse für die Marketing-Gebühr; „Aktuelle Wallet verwenden“ füllt sie schnell aus.
5. Dividenden-Setup: DEX/Route, Pool-Währung und Dividenden-Währung. Nutze für Pool- und Dividenden-Währung einen Standard-ERC-20 ohne Steuer; die Dividenden-Währung ist nach dem Deployment nicht mehr änderbar.

## Schritte

### 1. Netzwerk wählen und Wallet verbinden

Öffne die Ausgabeseite [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), wähle das Netzwerk im Menü oben und klicke oben rechts auf „Wallet verbinden“; wähle **Injected** (Browser-Wallet wie MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Netzwerk im Menü oben wählen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Beim Verbinden Injected wählen</p></figcaption></figure>

### 2. Blackhole-Dividende wählen und Basisdaten eintragen

Klicke bei „Token-Typ wählen“ auf **Blackhole-Dividende** und trage Token-Name, Symbol, Dezimalstellen, Gesamtangebot und die Marketing-Wallet ein.

<figure><img src="../.gitbook/assets/en-blackhole-form1-2026-12.png" alt=""><figcaption><p>Blackhole-Dividende wählen und Basisdaten eintragen</p></figcaption></figure>

### 3. Handelspaar und Dividende einstellen

Wähle unter „Handelspaar und Dividende“ DEX/Route, Pool-Währung und Dividenden-Währung, zum Beispiel PancakeSwap V2 + BNB + BNB.

Die „Funktionsoptionen“ darunter öffnest du nach Bedarf – jeder Schalter bringt seine eigenen Detail-Einstellungen mit:

* **Launch-Einstellungen**: sofort starten oder einen Zeitpunkt planen; ohne Start bleibt der Handel nach der Ausgabe aus und lässt sich später im Dashboard einschalten.
* **Kauf-/Verkaufsgebühr**: Kauf- und Verkaufssteuer getrennt einstellen, anteilig auf Marketing-Wallet, Blackhole, Liquiditätspool und Dividende verteilt.
* **Bot-Killer**: Adressen, die kurz nach dem Start innerhalb der eingestellten Sekunden handeln, werden blockiert.
* **Holder-Adressen erhöhen**: verteilt pro Transaktion Token in kleinster Einheit an mehrere Zufallsadressen.
* **Kauflimit aktivieren**: begrenzt einzelne Käufe und Verkäufe sowie den maximalen Bestand pro Adresse.
* **Transfergebühr**: auch Übertragungen zwischen Wallets werden besteuert (standardmäßig nur DEX-Käufe und -Verkäufe).
* **Empfehlungsbonus**: Nutzer binden mit 1 Token dieses Typs eine Upline und erhalten je Ebene eine Provision.

<figure><img src="../.gitbook/assets/en-blackhole-form2-2026-12.png" alt=""><figcaption><p>Handelspaar und Dividenden-Währung wählen, Funktionsoptionen nach Bedarf öffnen</p></figcaption></figure>

### 4. Gebühren prüfen und deployen

Scrolle zum Bereich „Deployment“ und prüfe, dass die Servicegebühr **0,01 BNB** beträgt; die Netzwerkgebühr der Wallet kommt dazu. Klicke „Token erstellen“, prüfe Netzwerk, Plattformgebühr und Gas in der Wallet und warte nach dem Bestätigen auf die Chain.

<figure><img src="../.gitbook/assets/en-blackhole-fee-2026-12.png" alt=""><figcaption><p>Plattformgebühr prüfen und „Token erstellen“ klicken</p></figcaption></figure>

### 5. Nach dem Deployment

Die Seite zeigt die Contract-Adresse und den Einstieg „Token-Verwaltung“. Nach dem Anlegen kannst du den Token nur übertragen, noch nicht handeln – dafür brauchst du Liquidität im Pool-Tool.

## Ergebnis und Hinweise

* Die Dividenden-Währung steht beim Deployment fest und lässt sich danach nicht ändern.
* Die Blackhole-Adresse hat keinen privaten Schlüssel (`0x000000000000000000000000000000000000dEaD`) – ein Burn ist endgültig.
* Standardmäßig wird nur bei DEX-Käufen und -Verkäufen Steuer fällig; mit aktivierter Transfergebühr auch bei Übertragungen zwischen Wallets.
* Dividenden hängen von echtem Volumen und echten Burns ab – bei wenig Handel fällt wenig aus.
* Komplexe Logik, höheres Gas als beim Standard-Token; auf Chains mit teurem Gas nicht empfehlenswert.

## FAQ

### F: Wie werden die Dividenden berechnet?

**A:** Anteilig am Burn-Volumen: Wer mehr verbrannt hat, hält einen größeren Anteil an allen Burns. Dividenden-Währung und Verteilungsschlüssel legst du beim Deployment fest.

### F: Kann ich die Dividenden-Währung später tauschen?

**A:** Nein. Sie wird beim Deployment in den Vertrag geschrieben und ist danach unveränderlich.

### F: Wird bei Übertragungen Steuer fällig?

**A:** Standardmäßig nur bei DEX-Käufen und -Verkäufen; Übertragungen zwischen Wallets sind frei. Aktivierst du die „Transfergebühr“, wird auch dort abgezogen.

### F: Kann ich nach der Ausgabe sofort handeln?

**A:** Nein. Erst mit Liquidität im Pool-Tool lässt sich der Token kaufen und verkaufen.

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
