---
description: Zielreserve eintragen, der Vertrag füllt nur die Differenz auf und bringt den V2-Pool wieder auf Kurs.
---

# Liquidität reparieren: V2-Pool auf Zielreserve bringen

Bei „Liquidität reparieren“ trägst du nicht ein, wie viel du hinzufügen willst, sondern wie viel der Pool am Ende haben soll. Der Vertrag liest die On-Chain-Reserven und füllt nur „Ziel − aktuell“ auf; die entstehenden LP-Token gehen an die aktuelle Wallet. Ist das Ziel kleiner als die aktuelle Reserve, wird die Transaktion direkt zurückgerollt.

## Vorbereitung

1. Tool öffnen: [https://www.gtokentool.com/tool/liquidity?chainId=56](https://www.gtokentool.com/tool/liquidity?chainId=56), oben in der Leiste das Netzwerk des Pools wählen.
2. Token-Adresse bereitlegen und Factory sowie Gegenwährung des Pools kennen: `V2-Factory` bietet PancakeSwap V2 / FistSwap, `Währung` BNB (native Währung), USDT, USD1, BUSD, U, DOGE, FIST.
3. In der Wallet **beide Seiten** (den Differenzbetrag) und Gas bereithalten; die native Seite wird per `msg.value` bezahlt, die Token-Seite vor der Transaktion automatisch freigegeben – genau in Höhe der Differenz.

## Schritte

### 1. Factory und Währung wählen, Token-Adresse und Zielreserve eintragen

Zuerst `V2-Factory` und `Währung (die andere Seite des Pools)` wählen, dann unter „Token-Adresse (ERC-20)“ die Adresse des anderen Tokens im Pool eintragen. Danach erscheinen Name, Symbol und Dezimalstellen – ein Tippfehler in der Adresse fällt so sofort auf.

In den beiden Feldern `Zielreserve` steht die **Endsumme** des Pools, nicht der Betrag, den du jetzt nachlegst; darunter zeigt „Aktuell …“ die aktuelle On-Chain-Reserve. Danach `Pool lesen und Differenz berechnen` klicken – dieser Klick ist nötig, damit die „Berechnungsdetails“ auf das neue Ziel aktualisiert werden.

<figure><img src="../../.gitbook/assets/en-tool-fix-form.png" alt=""><figcaption><p>Factory und Währung wählen, Zielreserve eintragen</p></figcaption></figure>

### 2. Berechnungsdetails prüfen

Die „Berechnungsdetails“ legen die Differenz fest: Paaradresse, aktuelle Reserve, Zielreserve, jetzt nachzulegender Betrag, geschätzte LP und der Preis (bleibt gleich, wenn das Zielverhältnis dem aktuellen entspricht). Die Differenz kommt on-chain aus `calculateTokenAmount`; die Seite rechnet lokal gegen und warnt, wenn beide Werte abweichen – dann erst prüfen und nicht weitermachen.

<figure><img src="../../.gitbook/assets/en-tool-fix-calc.png" alt=""><figcaption><p>Aktuelle Reserve, Zielreserve und der nötige Zusatz auf einen Blick</p></figcaption></figure>

### 3. Reparatur ausführen

Die Karte „Ausführen“ zeigt zuerst beide Guthaben, zu knappe Zeilen werden rot markiert. Auf `Liquidität reparieren` klicken, dann läuft es der Reihe nach: Schritt 1 Freigabe des Tokens an den Reparaturvertrag, bei einer Token-Gegenwährung Schritt 2 die Freigabe der Währung, zuletzt die Reparaturtransaktion. Die native Seite wird per `msg.value` bezahlt und braucht keine Freigabe.

<figure><img src="../../.gitbook/assets/en-tool-fix-exec.png" alt=""><figcaption><p>Zu wenig Guthaben wird rot markiert, damit es nicht erst beim Klick scheitert</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach Erfolg zeigt die Seite „Reparatur erfolgreich“ samt Transaktions-Hash und liest den Pool neu ein; „Aktuelle Reserve“ entspricht dann dem Zielwert.
* `Geschätzte LP` ist eine Schätzung; die tatsächliche Menge hängt von den Gebührenabzügen ab – maßgeblich sind Transaktionsbeleg und LP-Guthaben.
* Das Ziel muss größer als die aktuelle Reserve sein, sonst rollt der Vertrag zurück; willst du nur nachsehen, lies den Pool ohne Ziel – dann wird keine Differenz berechnet.
* Beide Seiten müssen zum gleichen Preis eingetragen werden; ein schiefes Verhältnis verschiebt den Preis aktiv.
* Chains ohne deployten Reparaturvertrag melden „Für diese Chain ist kein Liquiditäts-Reparaturvertrag deployt“ – dann in eine unterstützte Chain wechseln.

## FAQ

### F: Ist die Zielreserve der Betrag, den ich nachlege?

**A:** Nein. Du trägst die Endsumme ein, die der Pool nach der Reparatur haben soll; „Ziel − aktuell“ rechnet die Seite selbst.

### F: Ändert die Reparatur den Poolpreis?

**A:** Beide Seiten werden im gleichen Verhältnis aufgefüllt, der Preis bleibt praktisch gleich. Passt das Zielverhältnis nicht zum Marktpreis, verschiebst du den Preis aktiv.

### F: Muss ich erst Liquidität abziehen und neu hinzufügen?

**A:** Nein. Der Vertrag füllt nur die Differenz auf und prägt dir die passenden LP-Token direkt – Abziehen und Neuaufbauen entfällt.

### F: Warum ist der Button grau?

**A:** Weil der Pool nicht gelesen oder keine Differenz berechnet wurde, oder die Zielreserve unter der aktuellen liegt. Ziel anpassen und erneut `Pool lesen und Differenz berechnen`.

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
