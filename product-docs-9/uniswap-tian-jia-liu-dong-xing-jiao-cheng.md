---
description: In Uniswap V2 Liquidität für ein Token-Paar hinzufügen
---

# Uniswap: Liquidität hinzufügen

Uniswap ist der meistgenutzte dezentrale Exchange auf Ethereum. Diese Anleitung folgt dem Standardablauf für Uniswap V2: Dein Token bildet mit ETH (oder einem anderen Token) ein Paar, in das du Liquidität legst.

## Vorbereitung

1. Eine EVM-Wallet (etwa MetaMask) mit den beiden Assets für den Pool.
2. Genug ETH in der Wallet für Gas.
3. Die Contract-Adresse des Tokens prüfen, damit du keinen gleichnamigen Fake erwischt.
4. Die Liquiditätsseite von Uniswap V2.

## Schritte

### 1. Uniswap-Liquiditätsseite öffnen und Wallet verbinden

[Weiter zur Uniswap-Seite für Liquidität](https://app.uniswap.org/positions/create/v2)

Klicke nach dem Öffnen oben rechts auf Wallet verbinden.

<figure><img src=".gitbook/assets/en-misc-uniswap-connect-modal.png" alt=""><figcaption><p>Uniswap öffnen</p></figcaption></figure>

<figure><img src=".gitbook/assets/en-misc-uniswap-wallet-list.png" alt=""><figcaption><p>Wallet verbinden</p></figcaption></figure>

### 2. V2 wählen

V2 ist die ältere Uniswap-Version mit einfacher Oberfläche – ideal für die erste Liquidität.

### 3. Paar-Adresse eingeben

Wähle oder füge die Contract-Adressen der beiden Token ein, die das Paar für deine Liquidität bilden.

### 4. Menge eingeben

Trage die Mengen beider Token wie auf der Seite angefordert ein; die andere Seite berechnet das System aus dem aktuellen Pool-Verhältnis.

### 5. Prüfen und anlegen

Klicke auf „Review“, dann auf „Create“ und bestätige zum Schluss die Transaktion in der Wallet.

<figure><img src=".gitbook/assets/en-misc-uniswap-amounts.png" alt="" width="375"><figcaption><p>Mengen eingeben</p></figcaption></figure>

<figure><img src=".gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>Wallet bestätigen</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach dem Hinzufügen erhältst du LP-Token und verdienst anteilig an den Gebühren des Paars.
* Beim ersten Mal mit einem Token ist meist eine Freigabe (Approve) nötig, danach die Einzahlung.
* Beim Auslösen kommen beide Token im aktuellen Verhältnis zurück – die Mengen können von der Einzahlung abweichen, das ist der Impermanent Loss.
* Jeder Schritt kostet Gas; prüfe Betrag und Contract-Adresse vor dem Absenden in der Wallet.

## FAQ

### F: Wie verändert sich mein Vermögen nach dem Hinzufügen von Liquidität?

**A:** Du erhältst LP-Token und verdienst anteilig an den Handelsgebühren des Paars (üblicherweise 0,3 %). Die Erträge sammeln sich im Pool und werden beim Auslösen mit ausgezahlt.

### F: Warum ist der Button zum Hinzufügen ausgegraut?

**A:** Mögliche Ursachen:

* Wallet nicht verbunden (z. B. MetaMask).
* Nicht genug Token-Guthaben.
* Der Vertrag hat noch keine Freigabe für den Token.
* Eingabe 0 oder ungültig.

### F: Warum kommen beim Auslösen weniger Token zurück als eingezahlt?

**A:** Das kann am Impermanent Loss oder an Kursschwankungen liegen. Steigt ein Token stark, bekommst du beim Auslösen mehr vom gefallenen und weniger vom gestiegenen Token.

### F: Kann ich nach dem Hinzufügen jederzeit aussteigen?

**A:** Ja, es kostet aber Gas. Beim Aussteigen kommen beide Token im aktuellen Verhältnis zurück (inklusive aufgelaufener Gebührenerträge).

### F: Warum steht bei einem Token im Paar „-“?

**A:** Vermutlich ein neuer Token ohne Liquidität. Sei vorsichtig – solche Pools können extrem riskant sein.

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
