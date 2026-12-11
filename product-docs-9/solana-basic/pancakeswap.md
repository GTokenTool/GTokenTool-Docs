---
description: V2-Liquidität auf PancakeSwap hinzufügen oder zurückziehen – Wallet verbinden, Paar wählen, autorisieren, Pool entfernen.
---

# PancakeSwap: Liquidität hinzufügen / entfernen

PancakeSwap ist der meistgenutzte DEX auf BSC. Diese Anleitung folgt dem Standardablauf für V2: Dein Token bildet mit einer Pool-Währung wie BNB oder USDT ein Paar, in das du Liquidität legst. Das Zurückziehen läuft über dieselbe Liquiditätsseite.

## Vorbereitung

1. Eine EVM-Wallet ([MetaMask-Wallet installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), verbunden mit BSC.
2. Etwas BNB für Gas sowie die beiden Token, die in den Pool sollen.
3. Die Contract-Adresse deines Tokens – sonst erwischt du schnell einen gleichnamigen Fake.
4. Ein Plan für den Startpreis: Ein V2-Pool bepreist sich aus dem Verhältnis der eingezahlten Mengen.
5. Token mit Transfersteuer, Dividende oder Beschränkung pro Adresse gehören in einen V2-Pool, nicht in V3.

## Schritte

### 1. Wallet verbinden

Öffne PancakeSwap: [https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc) und klicke oben rechts auf Wallet verbinden.

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>PancakeSwap öffnen</p></figcaption></figure>

Wähle MetaMask und bestätige in der Wallet.

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>Wallet wählen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>Verbunden</p></figcaption></figure>

### 2. Liquiditätsseite öffnen und V2 wählen

Im Menü findest du „Earn“ → „Farm / Liquidity“, oder du öffnest direkt die [Seite deiner Liquiditätspositionen](https://pancakeswap.finance/liquidity/positions).

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>Zu Liquidität wechseln</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>Seite der Liquiditätspositionen</p></figcaption></figure>

Klicke auf „Add Liquidity“.

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>Liquidität hinzufügen</p></figcaption></figure>

### 3. Handelspaar wählen

Wähle zwei Token: links meist BNB oder USDT, rechts dein eigener Token.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>Handelspaar wählen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>Eigenen Token suchen</p></figcaption></figure>

Nach der Auswahl unbedingt „Add V2 Liquidity“ nehmen. V3 passt nur zu Standard-Token; Token mit Mechanik müssen in V2.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>V2 wählen</p></figcaption></figure>

### 4. Mengen eingeben, autorisieren und hinzufügen

Trage die Mengen beider Token nach deinem Plan ein. Das Verhältnis der beiden Mengen ist der Startpreis: 1000 USDT + 1000 Token bedeuten einen Startpreis von 1U.

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>Mengen beider Seiten eintragen</p></figcaption></figure>

Bestätige zuerst die Freigabe für USDT und dann für deinen Token.

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>Token autorisieren</p></figcaption></figure>

Nach der Freigabe klickst du auf „Add“ und bestätigst in der Wallet. Zurück auf der Liquiditätsseite siehst du danach deinen Pool.

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>Hinzugefügt</p></figcaption></figure>

### 5. Liquidität zurückziehen (Pool schließen)

Suche auf der Liquiditätsseite deine Position und klicke auf „Manage this pair“.

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>Position verwalten</p></figcaption></figure>

Klicke auf „Remove“.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>Liquidität entfernen</p></figcaption></figure>

Wähle den Anteil: 50 % für die Hälfte, `Max` für 100 %.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>Anteil wählen</p></figcaption></figure>

Klicke auf Freigeben und bestätige in der Wallet.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>Freigabe</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>Wallet bestätigen</p></figcaption></figure>

Dann noch einmal „Remove“ und die Transaktion schrittweise bestätigen – die Liquidität ist draußen. Zurück auf der Liquiditätsseite ist die Position verschwunden.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>Entfernen bestätigen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>Auf die Chain warten</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>Fertig</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>Wallet bestätigen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>Position zurückgezogen</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach dem Hinzufügen hältst du LP-Token und verdienst anteilig an den Gebühren dieses Paars.
* Du kannst nur deinen eigenen Anteil zurückziehen, nicht die Liquidität anderer.
* Überweise Token nie direkt an die Pool-Adresse – Liquidität kommt nur über „Add Liquidity“ in den Pool.
* Je größer der Pool, desto glatter der Handel. Bei PancakeSwap liegt ein einzelner Trade meist unter 25 % der Pool-Reserve; ist der Pool zu klein, erscheint „unzureichende Liquidität“.
* Token mit Transfersteuer, Dividende oder Callback gehören in V2; in V3 funktionieren sie oft nicht.

## FAQ

### F: Wie viel sollte ich beim ersten Pool einzahlen?

**A:** Es gibt keine feste Vorgabe – das ergibt sich aus Tokenomics und Preispielraum. Bewährt sind mindestens 300U oder 1 BNB im Pool, dann läuft der Handel runder.

### F: Was heißt „unzureichende Liquidität“?

**A:** Der Pool ist zu klein für die Größe deines Trades. Verkleinere den Betrag oder fülle den Pool weiter auf.

### F: Kann ich beim Zurückziehen auch fremde Liquidität abziehen?

**A:** Nein. Du ziehst nur deinen eigenen LP-Anteil ab; der Rest im Pool bleibt unberührt.

### F: Darf ich Token direkt an die Pool-Adresse senden?

**A:** Nein. Direkte Überweisungen nutzen Arbitrage-Bots aus – der richtige Weg ist „Add Liquidity“ bei PancakeSwap.

### F: V2 oder V3?

**A:** Token mit Transfersteuer, Dividende oder anderer Mechanik gehören in V2; V3 passt derzeit nur zu Standard-Token.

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
