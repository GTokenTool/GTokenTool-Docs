---
description: Liquidität auf Uniswap V2 anlegen oder hinzufügen – Mengen beider Seiten festlegen, autorisieren, bestätigen.
---

# Uniswap V2: Liquidität hinzufügen / entfernen

Uniswap V2 arbeitet mit einem Automated Market Maker (AMM): Du zahlst zwei Token im Verhältnis in den Pool ein, erhältst LP-Token und verdienst an den Handelsgebühren mit. Token mit Dividende oder Transfersteuer gehören in der Regel in einen V2-Pool.

## Vorbereitung

1. Eine EVM-Wallet ([MetaMask-Wallet installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), verbunden mit Ethereum.
2. ETH für Gas in der Wallet sowie die beiden Token, die in den Pool sollen.
3. Contract-Adresse des Tokens und Pool-Währung (ETH oder ein Standard-Token wie USDT).
4. Mengen beider Seiten und Startpreis vorher festlegen.

## Schritte

### 1. Uniswap-Pool-Seite öffnen und Wallet verbinden

Öffne: [https://app.uniswap.org/pool](https://app.uniswap.org/pool)

Klicke auf „Pools“ und verbinde dann die Wallet.

<figure><img src="../.gitbook/assets/en-solb-uniswap-pools-page.png" alt=""><figcaption><p>Pool-Seite öffnen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-uniswap-choose-wallet.png" alt=""><figcaption><p>Wallet verbinden</p></figcaption></figure>

### 2. V2-Pool wählen

<figure><img src="../.gitbook/assets/en-solb-uniswap-select-v2.png" alt=""><figcaption><p>V2 wählen</p></figcaption></figure>

### 3. Pool anlegen oder V2-Liquidität hinzufügen

Auf der V2-Seite siehst du deine bestehenden Positionen; wenn keine da sind, steht dort „No liquidity found“.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-add.png" alt=""><figcaption><p>Paar anlegen oder V2-Liquidität hinzufügen</p></figcaption></figure>

* **Create pair**: neues Paar anlegen – beim ersten Mal der richtige Punkt.
* **Import pool**: einen bestehenden Pool importieren.
* **Add V2 liquidity**: weitere Liquidität in einen bestehenden Pool legen.

### 4. Token wählen und Preisverhältnis festlegen

Suche den Token über die Contract-Adresse und paare ihn mit ETH (oder einer anderen Pool-Währung).

<figure><img src="../.gitbook/assets/en-solb-uniswap-token-address.png" alt=""><figcaption><p>Token über die Contract-Adresse wählen</p></figcaption></figure>

Trage die Mengen beider Seiten ein. Das Verhältnis bestimmt den Startpreis.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-amounts.png" alt=""><figcaption><p>Mengen beider Seiten eintragen</p></figcaption></figure>

### 5. Autorisieren und bestätigen

Klicke auf „Approve“ und bestätige die Freigabe in der Wallet; dann auf „Supply“ und bestätige die Einzahlung. Nach beiden Schritten liegen die LP-Token in deiner Wallet.

## Ergebnis und Hinweise

* Nach dem Hinzufügen hältst du LP-Token und verdienst anteilig an den Gebühren des Paars.
* Beim ersten Mal braucht es eine Freigabe für den Token; weitere Einzahlungen desselben Tokens meist nicht.
* Beim Zurückziehen kommen beide Token im aktuellen Verhältnis zurück – die Mengen können von der Einzahlung abweichen, Impermanent Loss ist möglich.
* Existiert der Pool nicht, legt die erste Einzahlung das Paar an; prüfe vorher Verhältnis und Startpreis.
* Jeder Schritt kostet Gas – prüfe Betrag und Contract-Adresse vor dem Absenden in der Wallet.

## FAQ

### F: Was ist ein Liquiditätspool?

**A:** Zwei Token, die in einem Smart Contract liegen; Trader handeln dagegen, Liquiditätsanbieter verdienen anteilig an den Gebühren.

### F: Worin unterscheiden sich Uniswap V2 und V3?

**A:** V2 nutzt den vollen Preisbereich und nimmt jeden Standard-Token auf; V3 arbeitet mit konzentrierter Liquidität und passt nur zu Standard-Token – Token mit Mechanik gehören in V2.

### F: Wie verändert sich mein Vermögen nach dem Hinzufügen?

**A:** Beide Token liegen im Pool, du hältst LP-Token. Der Wert schwankt mit dem Preis; beim Zurückziehen kommen beide Seiten anteilig zurück, Impermanent Loss ist möglich.

### F: Wie wird die Liquidität im Pool berechnet?

**A:** V2 nutzt `x × y = k`. Das Produkt der beiden Reserven bleibt konstant, Trades verschieben Verhältnis und Preis.

### F: Kann ich jederzeit aussteigen?

**A:** Ja. Das Zurückziehen kostet keine Plattformgebühr, nur Gas; du bekommst beide Token im aktuellen Verhältnis.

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
