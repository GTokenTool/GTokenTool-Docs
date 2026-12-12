---
description: V2-Liquidität bei GTokenTool hinzufügen oder zurückziehen – existiert kein Pool, entsteht er aus deinem Einzahlungsverhältnis.
---

# V2-Liquidität hinzufügen / entfernen

Das V2-Pool-Tool von GTokenTool vereint „Pool anlegen“ und „Pool auflösen“ auf einer Seite: Nach Eingabe der Token-Adresse liest es Pool-Währung und Route automatisch aus, du trägst nur die Mengen beider Seiten ein. Die LP lassen sich später auf derselben Seite zurückziehen. Existiert noch kein Pool, entsteht das Paar aus deinem Einzahlungsverhältnis.

## Video-Tutorial

{% embed url="https://youtu.be/eJKsIdWNktY" %}

## Vorbereitung

1. Eine EVM-Wallet ([MetaMask-Wallet installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) mit nativer Währung für Plattformgebühr und Gas.
2. Die Contract-Adresse deines bereits ausgegebenen Tokens.
3. Pool-Währung: bevorzugt Standard-Token ohne Steuer wie USDT, USDC oder WBNB.
4. Die Mengen beider Token. V2 bepreist sich aus dem Verhältnis – bei der ersten Einzahlung ist es der Startpreis.
5. Plattformgebühr (laut Seite): auf BSC 0,01 BNB fürs Hinzufügen; das Zurückziehen kostet keine Plattformgebühr, nur Gas.

{% hint style="warning" %}
Token mit Transfersteuer, Callback, Dividende oder Bestandslimit pro Adresse können das Hinzufügen, Erstattungen oder die Dividendenverarbeitung scheitern lassen. Wähle für die Pool-Währung keinen solchen Token; hat dein eigener Token Mechaniken, teste zuerst mit kleinen Beträgen.
{% endhint %}

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne: [https://www.gtokentool.com/addliquidity?chainId=56](https://www.gtokentool.com/addliquidity?chainId=56)

Verbinde oben rechts die Wallet und prüfe, dass das Netzwerk zur Ziel-Chain passt. Oben auf der Seite gibt es die zwei Tabs „Liquidität hinzufügen“ und „Liquidität zurückziehen“.

### 2. Token-Adresse eingeben und Pool/Route auslesen

Füge im Feld „Token-Adresse“ die Adresse deines ERC-20 ein und klicke auf `Pool / Route auslesen`.

* Bei Standard-Token, die über die Plattform erstellt wurden und deren Pool-Währung gespeichert ist, werden Pool-Währung und Route automatisch übernommen.
* Ist keine Pool-Währung gespeichert, fordert die Seite dich auf, Pool-Währung und Route selbst zu wählen.
* Ein bestehendes Paar wird direkt mit Adresse angezeigt; gibt es keines, wird es beim Hinzufügen anteilig angelegt.

<figure><img src="../.gitbook/assets/en-evm-addliquidity-form.png" alt=""><figcaption><p>V2-Liquidität hinzufügen: Token-Adresse, Route, Mengen beider Seiten und Plattformgebühr</p></figcaption></figure>

### 3. Pool-Währung wählen, Mengen und Slippage eintragen

* **Pool-Währungsadresse**: gängige Währungen aus dem Dropdown oder direkt eine ERC-20-Contract-Adresse.
* **Token-Menge / Pool-Währungsmenge**: die Mengen, die du einzahlen willst. In einem bestehenden Pool berechnet die Seite die andere Seite automatisch aus den On-Chain-Reserven.
* **Slippage (%)**: leer oder 0 bedeutet keine Mindestmenge; 1 ist ein üblicher Wert.

Die Seite zeigt den aktuellen Preis und die voraussichtlich erhaltenen LP.

### 4. Autorisieren und Liquidität hinzufügen

Beim ersten Mal mit einem ERC-20 ist eine Freigabe nötig; die native Währung braucht keine Freigabe und wird direkt mit der Transaktion bezahlt. Klicke nach der Freigabe auf `Liquidität hinzufügen` und bestätige in der Wallet. Bei Erfolg landen die LP-Token in deiner Wallet.

### 5. Liquidität zurückziehen (optional)

Wechsle in den Tab „Liquidität zurückziehen“:

1. LP-Adresse (Paar-Adresse) eintragen und `Pool auslesen` klicken – die Seite zeigt beide Währungen, dein LP-Guthaben und die anteilige Rückzahlung.
2. LP-Menge eintragen; `Alles` zieht komplett zurück.
3. Beim ersten Zurückziehen musst du die LP-Token freigeben, dann `Liquidität zurückziehen` klicken und in der Wallet bestätigen.

Die native Seite wird über die Route in BNB aufgelöst und an dich zurückgezahlt.

<figure><img src="../.gitbook/assets/en-evm-removeliquidity-form.png" alt=""><figcaption><p>V2-Liquidität zurückziehen: LP auslesen und beide Assets anteilig zurückholen</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach dem Hinzufügen hältst du LP-Token – sie stehen für deinen Anteil am Pool; beim Zurückziehen werden sie verbrannt und beide Token kommen im aktuellen Verhältnis zurück.
* Existiert kein Pool, legt die Einzahlung das Paar an; das Verhältnis der ersten Einzahlung bestimmt den Startpreis – prüfe es vor dem Absenden.
* Auf BSC kostet das Hinzufügen 0,01 BNB Plattformgebühr; andere Chains laut Seite, das Zurückziehen ist gebührenfrei.
* Beim Zurückziehen ändern sich die Mengen mit Preis und Poolgebühren; der Wert bleibt ungefähr gleich, Impermanent Loss ist möglich.
* Jeder Schritt kostet Gas; bei Token mit Steuer oder Dividende prüfe zuerst, dass die Pool-Währung ein Standard-Token ist – sonst scheitert das Hinzufügen oder die Dividenden laufen schief.

## FAQ

### F: Wie viele Token brauche ich für den Pool?

**A:** In einem bestehenden Pool richten sich beide Seiten nach den On-Chain-Reserven; bei einem neuen Pool gilt dein eingetragenes Verhältnis. Die Seite zeigt die erwarteten Mengen – daran kannst du dich orientieren.

### F: Kann ich direkt nach dem Hinzufügen wieder zurückziehen?

**A:** Ja, das Zurückziehen kostet keine Plattformgebühr, nur Gas. Zurück kommen beide Token im aktuellen Verhältnis – die Mengen können von der Einzahlung abweichen.

### F: Warum werden USDT, USDC oder WBNB als Pool-Währung empfohlen?

**A:** Das sind Standard-Token ohne Steuer, damit laufen Einzahlung und späterer Tausch am stabilsten. Token mit Transfersteuer, Callback oder Bestandslimit können Einzahlung, Erstattung oder Dividenden scheitern lassen.

### F: Hat mein Token nach dem Pool automatisch einen Preis?

**A:** Ja. Ein V2-Pool bepreist sich aus dem Verhältnis der beiden Reserven – das Verhältnis der ersten Einzahlung ist der Startkurs. Je tiefer der Pool, desto geringer die Slippage.

### F: Sind Plattformgebühr und Gas dasselbe?

**A:** Nein. Die Plattformgebühr ist die Servicegebühr von GTokenTool fürs Hinzufügen, Gas ist die Netzwerkgebühr für die Transaktion. Beides musst du einplanen.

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

