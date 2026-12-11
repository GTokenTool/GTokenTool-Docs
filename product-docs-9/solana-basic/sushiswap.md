---
description: Liquidität auf SushiSwap hinzufügen oder entfernen – Paar, Gebührenstufe, Freigabe und Pool-Auflösung.
---

# SushiSwap: Liquidität hinzufügen / entfernen

SushiSwap ist ein dezentraler Exchange auf Basis eines Automated Market Makers (AMM); Hinzufügen und Zurückziehen liegen im selben Pool-Bereich. Diese Anleitung folgt dem kompletten Ablauf für eine Position im V2-Stil.

## Vorbereitung

1. Eine EVM-Wallet ([MetaMask-Wallet installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)).
2. Die native Währung für Gas sowie die beiden Token, die in den Pool sollen.
3. Netzwerk und Handelspaar prüfen. SushiSwap ist auf mehreren Chains deployt – auf der falschen Chain findest du den Pool nicht.
4. Contract-Adresse des Tokens und Pool-Währung; so vermeidest du gleichnamige Fakes.

## Schritte

### 1. Pools öffnen und Wallet verbinden

Öffne [https://www.sushi.com/pools](https://www.sushi.com/pools), klicke auf `Create Position` und verbinde die Wallet.

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>SushiSwap-Pools öffnen</p></figcaption></figure>

### 2. Netzwerk und Handelspaar wählen

Prüfe das Netzwerk oben rechts und wähle dann die beiden Token, für die du Liquidität stellst.

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>Netzwerk und Handelspaar wählen</p></figcaption></figure>

### 3. Gebühren und Preisbereich wählen

Wähle die Gebührenstufe passend zum Asset-Typ und setze den Preisbereich.

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>Gebührenstufe und Bereich wählen</p></figcaption></figure>

### 4. Menge eingeben und autorisieren

Trage die Mengen beider Seiten ein und führe die Freigabe wie auf der Seite angezeigt durch.

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>Menge eingeben und autorisieren</p></figcaption></figure>

### 5. Vorschau und Bestätigung

Klicke auf `Preview`, um die Details zu prüfen.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>Vorschau</p></figcaption></figure>

Danach `Add Liquidity` und in der Wallet bestätigen. Die LP-Token landen in deiner Wallet.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>Liquidität hinzufügen</p></figcaption></figure>

### 6. Liquidität zurückziehen

Klicke auf `Pools` → `My Positions`, suche die Position und öffne sie.

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>Meine Positionen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>Positionsdetails</p></figcaption></figure>

Klicke auf `Decrease Liquidity`.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>Liquidität verringern</p></figcaption></figure>

Trage die Menge ein, klicke `Remove` und bestätige in der Wallet.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>Zurückziehen bestätigen</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach dem Hinzufügen hältst du LP-Token und verdienst anteilig an den Gebühren des Paars.
* Du ziehst nur deinen eigenen Anteil zurück, nicht die Liquidität anderer.
* Beim ersten Hinzufügen oder Zurückziehen ist meist eine Freigabe nötig, danach in der Regel nicht mehr.
* Token mit Transfersteuer, Dividende oder Callback legst du im V2-Stil an, nicht als V3-Bereichsposition.
* Jeder Schritt kostet Gas – prüfe Netzwerk und Contract-Adresse vor dem Absenden.

## FAQ

### F: Welche Chains unterstützt SushiSwap?

**A:** SushiSwap ist auf mehreren EVM-Chains deployt. Prüfe vor dem Hinzufügen, ob das Netzwerk oben rechts zur Chain des Tokens passt.

### F: Kommt beim Zurückziehen dieselbe Menge zurück wie bei der Einzahlung?

**A:** Nein. Beide Token kommen im aktuellen Verhältnis zurück; die Mengen ändern sich mit Preis und Gebührenertrag, Impermanent Loss ist möglich.

### F: Kann ich jederzeit zurückziehen?

**A:** Ja, das Zurückziehen kostet keine Plattformgebühr, nur Gas.

### F: Warum finde ich meine Position nicht?

**A:** Prüfe Wallet-Adresse, Netzwerk und die richtige Pool-Seite; mit falschem Netzwerk oder falscher Wallet ist die Position nicht sichtbar.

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
