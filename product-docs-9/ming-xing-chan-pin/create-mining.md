---
description: "Staking-Mining-Pool anlegen: Tagesbelohnung, Laufzeit, Sperrfrist und Empfehlungsbeteiligung festlegen; Nutzer staken Token und verdienen pro Sekunde."
---

# Staking-Mining erstellen

Beim Staking-Mining legst du Token in einen Pool und produzierst mit der Zeit einen anderen Token. Je mehr und je länger jemand stakt, desto mehr Belohnung sammelt sich an. Die Belohnung wächst pro Sekunde, lässt sich jederzeit abholen, und beim Unstaken kommen die ursprünglichen Token zurück.

Das Staking-Mining-Tool von GTokenTool deployt den Pool mit einem Klick: Startzeit, Laufzeit, Tagesbelohnung und Sperrfrist eintragen, fertig. Danach staken, unstaken und ernten Nutzer auf der Pool-Seite; das Team ergänzt auf der Verwaltungsseite Projektinfos und passt die Sperrfrist an.



## Vorbereitung

1. Eine EVM-Wallet ([MetaMask installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) mit nativer Währung für Deployment-Gebühr und Gas.
2. Zwei Token festlegen:
   * **Staking-Token**: der Token, den Nutzer einzahlen.
   * **Belohnungs-Token**: die Belohnung, die aus der Ersteller-Wallet kommt.
3. Belohnungs-Token ausreichend bereithalten: **Gesamtbelohnung = Tagesbelohnung × Tage der Laufzeit**. Beim Deployment wird die Freigabe erteilt, anschließend zieht der Pool aus der Ersteller-Wallet.
4. Entscheiden, ob Mindest-/Höchststake pro Adresse, Empfehlungsbeteiligung und Sperrfrist gesetzt werden.

## Schritte

### 1. Wallet verbinden und Netzwerk wählen

Öffne [https://www.gtokentool.com/mining?chainId=56](https://www.gtokentool.com/mining?chainId=56), verbinde die Wallet und wähle das Netzwerk. Die Deployment-Gebühr richtet sich nach dem Netzwerk.

<figure><img src="../.gitbook/assets/en-ft-staking-form.png" alt=""><figcaption><p>Mining-Parameter eintragen</p></figcaption></figure>

### 2. Mining-Parameter eintragen

<figure><img src="../.gitbook/assets/en-ft-staking-tokens.png" alt=""><figcaption><p>Staking-Token, Belohnungs-Token und Tagesbelohnung eintragen</p></figcaption></figure>

* **Startzeit**: erst dann beginnt die Verzinsung; kann in der Zukunft liegen.
* **Laufzeit (Tage)**: wie viele Tage der Pool läuft.
* **Staking-Token**: ERC-20-Adresse, die Nutzer einzahlen.
* **Belohnungs-Token**: Adresse des Tokens, den Nutzer verdienen. Name und Dezimalstellen liest die Seite automatisch.
* **Owner-Adresse**: Pool-Admin, kann Projektinfos und Sperrfrist ändern. Standard ist die aktuelle Wallet.
* **Tagesbelohnung**: wie viel Belohnungs-Token pro Tag ausgegeben wird, Nachkommastellen erlaubt.

### 3. Optionale Limits

<figure><img src="../.gitbook/assets/en-ft-staking-limits.png" alt=""><figcaption><p>Sperrfrist, Limit pro Adresse und weitere optionale Grenzen</p></figcaption></figure>

* **Höchststake**: Obergrenze pro Adresse.
* **Mindeststake**: Untergrenze pro Adresse.
* **Empfehlungsbeteiligung (%)**: Einlader erhalten einen Anteil an den Mining-Erträgen ihrer Ebene.
* **Sperrfrist (Tage)**: nach dem Staken so viele Tage warten, bis Unstaken möglich ist; 0 heißt keine Sperre.

Die Seite berechnet live die „Gesamtbelohnung“; vor dem Absenden prüfen, ob sie zum Guthaben an Belohnungs-Token in der Wallet passt.

### 4. Gebühren prüfen und erstellen

Unten steht die Deployment-Servicegebühr. Parameter prüfen, `Staking-Mining erstellen bestätigen` klicken und in der Wallet die Freigabe der Belohnungs-Token plus Deployment-Gebühr und Gas bestätigen. Reicht ein bestehendes Limit, entfällt die Freigabe und es wird direkt deployt.

<figure><img src="../.gitbook/assets/en-ft-staking-submit.png" alt=""><figcaption><p>Deployment-Gebühr prüfen und den Pool erstellen</p></figcaption></figure>

## Ergebnis und Hinweise

* Der Pool erscheint in der [Staking-Mining-Liste](https://www.gtokentool.com/miningList); Nutzer können nach Staking-Token-Adresse suchen und die Pool-Seite öffnen.
* Die Pool-Seite zeigt Teilnehmerzahl, Gesamtstake, Start und Ende, Gesamtausschüttung, Sperrdauer sowie Staking- und Belohnungs-Token. Hier wird gestakt, unstaked und geerntet.

<figure><img src="../.gitbook/assets/en-ft-staking-pool-data.png" alt=""><figcaption><p>On-Chain-Daten auf der Pool-Seite</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ft-staking-pool-stake.png" alt=""><figcaption><p>Staken und Belohnung abholen</p></figcaption></figure>

* Als Owner kannst du unter [Pool-Verwaltung](https://www.gtokentool.com/mining/info?chainId=56):
  * Projektname, Kurzbeschreibung, Website, Telegram, Twitter und YouTube ändern – die Staking-Seite zeigt diese Infos;
  * die Sperrdauer ändern; sie zählt ab dem letzten Stake des Nutzers;
  * On-Chain-Daten wie Stake-Menge und Belohnungsguthaben ansehen.
* Außer Projektinfos und Sperrdauer sind Belohnung, Laufzeit und Limits nach dem Erstellen nicht mehr änderbar.

<figure><img src="../.gitbook/assets/en-ft-staking-console.png" alt=""><figcaption><p>Pool-Verwaltung</p></figcaption></figure>

## FAQ

### F: Wie wird die Belohnung berechnet?

**A:** Pro Sekunde. Die Tagesbelohnung des Pools ist fix; jeder erhält seinen Anteil entsprechend seinem Stake am Gesamtstake. Die angezeigte offene Belohnung ist ein On-Chain-Snapshot und jederzeit abholbar.

### F: Werden die gestakten Token einbehalten?

**A:** Nein. Während des Stakings liegen sie im Pool-Vertrag und gehen beim Unstaken zurück. Der Ersteller stellt die Belohnungs-Token bereit, nicht die Staking-Token der Nutzer.

### F: Ist Unstaken während der Sperrfrist möglich?

**A:** Nein. Die Sperrfrist zählt ab dem letzten Stake; erst danach ist Unstaken möglich. Bereits erwirtschaftete Belohnungen lassen sich auch während der Sperrfrist abholen.

### F: Lassen sich Tagesbelohnung oder Laufzeit später ändern?

**A:** Nein. Beide Parameter stehen im Vertrag. Der Owner kann Projektinfos und Sperrdauer ändern, alles andere erfordert einen neuen Pool.

### F: Was passiert, wenn der Belohnungspool leer ist?

**A:** Staken ist weiter möglich, aber es entstehen keine neuen Belohnungen, bis das Team Belohnungs-Token nachlegt.

## Verbinde dich mit GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram**: [offizielle Gruppe beitreten](https://t.me/gtokentool)
* **Twitter (X)**: [Neuigkeiten folgen](https://x.com/gtokentool)
* **Offizielle Doku**: [GitBook-Dokumentation](https://docs.gtokentool.com/)
* **Open Source**: [GitHub-Repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [YouTube-Kanal abonnieren](https://www.youtube.com/@GTokenTool)

> **Risikohinweis und Haftungsausschluss**
>
> **Risikohinweis und Haftungsausschluss**
>
> GTokenTool behält sich das Recht vor, diese Ankündigung jederzeit und aus beliebigem Grund zu ändern, zu ersetzen oder zu widerrufen, ohne vorherige Ankündigung.
>
> Die Angaben dienen nur zur Information; GTokenTool empfiehlt keine virtuellen Assets, Produkte oder Aktionen dieser Plattform und übernimmt dafür keine Garantie. Virtuelle Assets schwanken stark; Investieren und Handeln birgt hohe Risiken. **Investiere vorsichtig.**
