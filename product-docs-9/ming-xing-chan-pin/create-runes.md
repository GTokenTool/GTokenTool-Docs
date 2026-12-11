---
description: "Launch mit Festpreis: Transfer gleich Mint – oder nur für Wallets mit Binance-AI-Zugang."
---

# Launch erstellen (Runes/Inschriften)

Ein Launch (oft auch Runes oder Inschrift genannt) ist eine Ausgabe nach dem Prinzip „Transfer ist Mint“: Der Nutzer schickt native Währung an die Vertragsadresse, und der Vertrag schickt sofort „Festpreis × Anzahl“ Token an seine Adresse – ohne Freigabe, ohne zweite Transaktion.

Das Launch-Tool von GTokenTool macht daraus ein Formular: Token-Adresse, Festpreis, Menge pro Anteil und Empfangsadresse eintragen, deployen, fertig. Es gibt **normale Launches** und **Binance-AI-exklusive**; optional lassen sich Gesamtmenge und Limit pro Adresse setzen.



Zwei Teilnahmeformen: Beim **normalen Launch** kann jede Wallet mitmachen; **Binance-AI-exklusiv** akzeptiert nur Wallets mit einer Binance Agent ID. Die Seite liefert dann nur einen Befehl zum Kopieren für die Binance AI – aktuell ausschließlich auf BNB Chain Mainnet und Testnet.



## Vorbereitung

1. Eine EVM-Wallet ([MetaMask installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) mit etwas nativer Währung für Deployment-Gebühr und Gas.
2. Der ERC-20-Token, mit dem du startest – und in der Ersteller-Wallet muss genug davon liegen:
   * Der Launch schickt Token entsprechend den geprägten Anteilen an die Nutzer; der Ersteller gibt dem noch zu deployenden Vertrag vorher eine Freigabe.
   * Kalkuliere „Gesamtmenge × Menge pro Anteil“; ohne Gesamtlimit mindestens so viel, wie tatsächlich verkauft wird.
3. Der Token-Handel muss aus sein. Sonst können Nutzer die Launch-Token erst in den Pool legen, arbitrieren und dann zurückkommen.
4. Die Ownership des Tokens darf nicht verloren gehen, sonst kann der Vertrag womöglich nicht mehr auszahlen.

## Schritte

### 1. Wallet verbinden und Netzwerk wählen

Öffne [https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56) und verbinde oben rechts die Wallet. Das oben angezeigte Netzwerk ist die Chain für dieses Deployment; nach einem Wechsel ändern sich Servicegebühr und verfügbare Funktionen.

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Launch-Parameter eintragen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Binance-AI-exklusiv wählen</p></figcaption></figure>

### 2. Launch-Parameter eintragen

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Token-Adresse, Festpreis, Menge pro Anteil und Empfangsadresse eintragen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Normaler Launch oder Binance-AI-exklusiv</p></figcaption></figure>

Am Beispiel der BNB Chain:

* **Token-Adresse (BNB-Bepreisung)**: Vertragsadresse des ERC-20-Tokens. Danach liest die Seite Name, Symbol und Dezimalstellen.
* **Festpreis**: wie viel BNB ein Anteil kostet.
* **Menge pro Anteil**: wie viele Token ein Anteil umfasst, gerechnet in Dezimalstellen – bei 18 Dezimalstellen bedeutet `10000` also 10.000 Token pro Anteil.
* **Empfangsadresse**: die BNB der Nutzer landen in Echtzeit hier.

### 3. Erweiterte Einstellungen (optional)

Mit „Erweitert: Gesamtmenge und Limit pro Adresse“ lassen sich begrenzen:

* **Gesamtmenge (Anteile)**: wie viele Anteile insgesamt geprägt werden können.
* **Limit pro Adresse (Anteile)**: wie viele Anteile eine Adresse höchstens bekommt, damit nicht eine Adresse alles abräumt.

<figure><img src="../.gitbook/assets/en-mx-runes-advanced.png" alt=""><figcaption><p>Gesamtmenge und Limit pro Adresse setzen</p></figcaption></figure>

### 4. Gebühren prüfen und erstellen

Unten auf der Seite steht:

* **Deployment-Servicegebühr**: in der Währung der aktuellen Chain, maßgeblich ist die Anzeige.
* **Plattformgebühr**: 2 % des Launch-Umsatzes.
* **Benötigte Token-Menge**: berechnet aus Gesamtmenge und Menge pro Anteil.

Passt alles, `Erstellen bestätigen` klicken und Deployment-Gebühr plus Gas in der Wallet zahlen. Danach ist der Launch sofort offen für Prägungen.

<figure><img src="../.gitbook/assets/en-mx2-runes-submit.png" alt=""><figcaption><p>Deployment-Gebühr prüfen, absenden und in der Wallet bestätigen</p></figcaption></figure>

## Ergebnis und Hinweise

* Jeder Launch hat eine eigene Detailseite; den Link kannst du direkt an Nutzer weitergeben.
* Unter [Meine Launches](https://www.gtokentool.com/createInscription/list?chainId=56) siehst du den Verkaufsfortschritt und kannst jederzeit `Prägung schließen` oder `Prägung öffnen`. Nach dem Schließen kommen keine neuen Prägungen mehr; bereits ausgegebene Token bleiben unberührt.
* Alle Projekte erscheinen in der [Launch-Liste](https://www.gtokentool.com/fwlist); Nutzer können nach Token-Adresse suchen.

<figure><img src="../.gitbook/assets/en-mx-runes-mine.png" alt=""><figcaption><p>Unter „Meine Launches“ den Prägestatus verwalten</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-list.png" alt=""><figcaption><p>Launch-Liste</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-detail.png" alt=""><figcaption><p>Die Detailseite aus Sicht der Nutzer</p></figcaption></figure>

## FAQ

### F: Sind Launch, Runes und Inschrift dasselbe?

**A:** Auf dieser Plattform ist es dieselbe Produktart: fester Preis, Transfer ist Mint. Die Seite sagt einheitlich „Launch“, ältere Nutzer sagen „Runes“ oder „Inschrift“.

### F: Läuft das Geld der Nutzer über die Plattform?

**A:** Nein. Die native Währung geht beim Prägen direkt an deine Empfangsadresse; die Plattform nimmt nur 2 % Gebühr auf den Umsatz.

### F: Kann ich Festpreis, Menge pro Anteil oder Gesamtmenge später ändern?

**A:** Nein. Diese Parameter stehen im Vertrag; nach dem Erstellen lässt sich nur die Prägung öffnen und schließen. Für andere Werte musst du einen neuen Launch anlegen.

### F: Warum muss der Token-Handel aus sein?

**A:** Der Launch-Vertrag gibt Token zu einem Festpreis aus. Handelt der Token schon im Pool, können Nutzer erst im Pool kaufen und dann am Launch teilnehmen – oder die Launch-Token sofort zurück in den Pool werfen und arbitrieren. Damit verliert der Launch-Preis seinen Sinn.

### F: Worin unterscheiden sich normaler Launch und Binance-AI-exklusiv?

**A:** Beim normalen Launch kann jede Wallet einfach überweisen. Binance-AI-exklusiv akzeptiert auf Vertragsebene nur Wallets mit Binance Agent ID; die Seite zeigt nur den Befehl zum Kopieren für die Binance AI, keinen direkten Prägen-Button.

### F: Warum scheitert das Erstellen?

**A:** Meist reicht die native Währung der Wallet nicht für die Deployment-Gebühr, Token-Guthaben oder Freigabe fehlen, der Token ist noch handelbar, oder die Adresse ist kein ERC-20-Vertrag. Die Seite listet die Gründe vor dem Absenden auf.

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
