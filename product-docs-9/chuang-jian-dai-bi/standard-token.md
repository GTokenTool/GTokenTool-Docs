---
description: "Ablauf für einen Standard-Token: Netzwerk wählen, Wallet verbinden, Name und Angebot eintragen, deployen; Vertrag ohne Transfersteuer."
---

# Standard-Token

Der Standard-Token ist der häufigste Typ: sauberer Vertrag ohne Transfersteuer oder Zusatzmechanik, sofort nutzbar in Wallet, DEX und Block-Explorer. Er unterstützt 14 EVM-Netzwerke; Formular und Schritte sind identisch, nur Token-Standard und Deployment-Gebühr unterscheiden sich.

## Video-Tutorial

{% embed url="https://youtu.be/vVjm0lt3CGU" %}

Für Steuer oder Dividenden siehe [Token-Typen im Vergleich](dai-bi-lei-xing.md); Netzwerke und Gebühren in [Multi-Chain-Ausgabe](../evm/start/duo-lian-zhi-chi.md).

## Vorbereitung

1. EVM-Wallet: MetaMask oder eine Browser-Wallet für das Zielnetzwerk. Installation: [MetaMask-Tutorial](../fu-zhu-xin-xi/metamask-installation.md).
2. Native Währung des Netzwerks für Deployment-Gebühr und Gas: BNB auf BSC, ETH auf Ethereum / Base / Arbitrum, sonst die jeweilige Währung.
3. Token-Daten: Name, Symbol, Dezimalstellen (0–18, Standard 18) und Gesamtangebot. Dezimalstellen und Angebot sind nach dem Deployment unveränderlich.
4. Owner-Adresse: standardmäßig die verbundene Wallet, änderbar; sie wird Eigentümer des Tokens.
5. Contract-Adresse: wird vor dem Deployment angezeigt; für eine besser merkbare Adresse vorher eine Vanity-Adresse wählen.

## Schritte

### 1. Netzwerk wählen und Wallet verbinden

Öffne die [Token-Erstellungsseite](https://www.gtokentool.com/tokenfactory?chainId=56), wähle das Netzwerk im Kopfmenü oder öffne es direkt mit `?chainId=`.

Klicke oben rechts „Wallet verbinden“, wähle **Injected** (Browser-Erweiterung wie MetaMask) und prüfe, dass das Wallet-Netzwerk zur Seite passt.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Netzwerk im Kopfmenü wählen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Beim Verbinden Injected wählen</p></figcaption></figure>

### 2. Standard-Token wählen und Daten eintragen

Klicke bei „Token-Typ wählen“ auf **Standard-Token** und fülle aus:

* **Token-Name**: vollständiger Name in Wallet und Preisseiten, z. B. `GToken Demo`.
* **Symbol**: z. B. `GTD`, meist 3–5 Großbuchstaben.
* **Dezimalstellen**: Standard 18, beste Kompatibilität.
* **Gesamtangebot**: einmalige Prägung an die Owner-Adresse.
* **Owner-Adresse**: verbundene Wallet oder eine andere Adresse.

<figure><img src="../.gitbook/assets/en-bsc-form-2026-12.png" alt=""><figcaption><p>Token-Daten eintragen</p></figcaption></figure>

### 3. Gebühren prüfen und deployen

Im Bereich „Deployment“:

* **Contract-Adresse** ist vorbelegt; für eine merkbare Adresse „Vanity-Adresse gewünscht?“ nutzen.
* Prüfe, dass „Servicegebühr dieses Deployments“ zum Netzwerk passt; Netzwerk-Gas kommt extra und gilt bei der Signatur.

Klicke „Token erstellen“, prüfe Netzwerk, Gebühr und Gas im Wallet und bestätige. Ohne verbundenes Wallet fordert der Button zum Verbinden auf.

<figure><img src="../.gitbook/assets/en-bsc-fee-2026-12.png" alt=""><figcaption><p>Gebühr prüfen und „Token erstellen“ klicken</p></figcaption></figure>

### 4. Nach dem Deployment

Nach der Bestätigung zeigt die Seite die Contract-Adresse und den Einstieg „Token-Verwaltung“, wo Umbenennen und Prägen erfolgen.

Kopiere die Adresse und suche sie im Block-Explorer des Netzwerks. Neue Token erscheinen nicht automatisch in der Wallet; füge sie manuell über „Token hinzufügen / importieren“ mit der Contract-Adresse hinzu.

## Ergebnis und Hinweise

* Contract-Adresse wird angezeigt und ist im passenden Explorer auffindbar – Deployment erfolgreich.
* Deployment-Gebühr je Netzwerk und Typ, Gas extra; maßgeblich ist die Wallet-Bestätigung.
* Name, Symbol, Dezimalstellen, Angebot und Contract-Adresse sind nach dem Deployment unveränderlich.
* Fehlschlag kostet keine Plattformgebühr: fehlerhafte Parameter werden vor der Signatur gemeldet.
* Ausgabe ist der erste Schritt; für Handel braucht es einen Pool mit Liquidität.

## FAQ

### F: Was kostet ein Standard-Token auf BSC?

**A:** 0,05 BNB Deployment-Gebühr, Gas extra; Gesamtbetrag laut Wallet-Bestätigung. Andere Netzwerke in [Multi-Chain-Ausgabe](../evm/start/duo-lian-zhi-chi.md).

### F: Wie fülle ich Dezimalstellen und Angebot?

**A:** Meist 18 Dezimalstellen für Wallet-, DEX- und Börsenkompatibilität; Angebot nach Plan. Beides ist nach dem Deployment unveränderlich.

### F: Kostet ein Fehlschlag die Plattformgebühr?

**A:** Nein. Fehlerhafte Parameter werden vor der Signatur gemeldet, es wird keine Transaktion gesendet.

### F: Kann ich sofort handeln?

**A:** Nein. Der Standard-Token ist nur deployt; für Handel ist ein Liquiditätspool auf einem DEX nötig.

### F: Wie bekomme ich Logo oder verifiziere den Code?

**A:** Logo: [Wie bekommt ein Token ein Logo?](../dai-bi-zen-me-shang-tou-xiang-logo.md); Verifizierung: [Contract-Quellcode veröffentlichen](open-source.md).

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

