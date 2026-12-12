---
description: "LP-Dividenden-Token: Die Handelssteuer geht nach LP-Gewicht an die Liquiditätsanbieter; Deployment auf BSC 0,05 BNB."
---

# Liquidität hinzufügen (LP-Dividenden-Token)

Der LP-Dividenden-Token verteilt einen Teil der Handelsgebühr nach LP-Gewicht an die tatsächlichen Liquiditätsanbieter: Wer Liquidität in den Pool gelegt hat und LP hält, bekommt anteilig Dividenden. Der Typ passt zu Projekten, die den Pool vertiefen, Slippage senken und langfristiges Market Making fördern wollen.

## Video-Tutorial

{% embed url="https://youtu.be/WJdb8kRyzGc" %}

Dividenden gehen ausschließlich an LPs, also muss zuerst Liquidität vorhanden sein. Der Wert „Mindestbetrag für Liquidität“ auf der Seite hält Zuführungen unterhalb der Schwelle ab.

## Vorbereitung

1. Eine EVM-Wallet: MetaMask oder eine andere Browser-Wallet, die dein Zielnetzwerk unterstützt. Installation: [MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md).
2. Gebühren: Auf BSC kostet das Deployment des LP-Dividenden-Tokens **0,05 BNB**; für andere Netzwerke gilt die Erstellungsseite. Gas kommt extra.
3. Token-Daten: Name, Symbol, Dezimalstellen (Standard 18) und Gesamtangebot. Dezimalstellen und Angebot sind nach dem Deployment unveränderlich.
4. Marketing-Wallet: Adresse für die Marketing-Gebühr; „Aktuelle Wallet verwenden“ füllt sie schnell aus.
5. Dividenden-Setup: Mindestbetrag für Liquidität, DEX/Route, Pool-Währung und Dividenden-Währung.

## Schritte

### 1. Netzwerk wählen und Wallet verbinden

Öffne die Ausgabeseite [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), wähle das Netzwerk im Menü oben und klicke oben rechts auf „Wallet verbinden“; wähle **Injected** (Browser-Wallet wie MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Netzwerk im Menü oben wählen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Beim Verbinden Injected wählen</p></figcaption></figure>

### 2. Liquidität hinzufügen (LP-Dividende) wählen und Basisdaten eintragen

Klicke bei „Token-Typ wählen“ auf **Liquidität hinzufügen (LP-Dividenden-Token)** und trage Token-Name, Symbol, Dezimalstellen, Gesamtangebot und die Marketing-Wallet ein.

<figure><img src="../.gitbook/assets/en-lp-form1-2026-12.png" alt=""><figcaption><p>Liquidität hinzufügen (LP-Dividende) wählen und Basisdaten eintragen</p></figcaption></figure>

### 3. Handelspaar und Dividenden-Setup einstellen

Den „Mindestbetrag für Liquidität“ trägst du in der Menge der Paar-Währung ein, die tatsächlich in das Pair fließt – bei USDT also zum Beispiel 5, bei BNB den Gegenwert. Zuführungen darunter werden direkt zurückgerollt.

Danach wählst du DEX/Route, Pool-Währung und Dividenden-Währung. Nach dem Öffnen der „Kauf-/Verkaufsgebühr“ legst du Kauf-/Verkaufssteuer und den LP-Dividenden-Anteil fest.

<figure><img src="../.gitbook/assets/en-lp-form2-2026-12.png" alt=""><figcaption><p>Mindestbetrag für Liquidität eintragen und Handelspaar wählen</p></figcaption></figure>

### 4. Gebühren prüfen und deployen

Prüfe, dass die „Servicegebühr für dieses Deployment“ **0,05 BNB** beträgt; die Netzwerkgebühr der Wallet kommt dazu. Klicke „Token erstellen“, prüfe Netzwerk, Plattformgebühr und Gas in der Wallet und warte nach dem Bestätigen auf die Chain.

<figure><img src="../.gitbook/assets/en-lp-fee-2026-12.png" alt=""><figcaption><p>Plattformgebühr prüfen und „Token erstellen“ klicken</p></figcaption></figure>

### 5. Nach dem Deployment

Die Seite zeigt die Contract-Adresse und den Einstieg „Token-Verwaltung“. Damit der Token handelbar wird, musst du selbst einen Pool anlegen und Liquidität hinzufügen; Dividenden entstehen erst mit LP und Handelsvolumen.

## Ergebnis und Hinweise

* Dividenden gehen nur an LP-Halter; Adressen ohne Anteil am Pool bekommen keine LP-Dividende.
* Zuführungen unter dem Mindestbetrag werden zurückgerollt – richte den Wert an der tatsächlichen Menge der Paar-Währung aus.
* Dividenden stammen aus den Handelsgebühren – bei wenig Volumen fällt wenig aus.
* Standardmäßig wird nur bei DEX-Käufen und -Verkäufen Steuer fällig; mit aktivierter Transfergebühr auch bei Übertragungen zwischen Wallets.

## FAQ

### F: Was bedeutet der Mindestbetrag für Liquidität?

**A:** Er bezieht sich auf die Menge der Paar-Währung, die tatsächlich in das Pair fließt; Zuführungen darunter schlagen fehl und werden zurückgerollt.

### F: Wer bekommt LP-Dividenden?

**A:** Adressen, die im jeweiligen Pool Liquidität bereitgestellt haben und LP halten – verteilt nach LP-Anteil.

### F: Gibt es Dividenden, wenn ich selbst keine Liquidität stelle?

**A:** Nein. LP-Dividenden gehen ausschließlich an Liquiditätsanbieter.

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

