---
description: "NFT-Staking-Pool anlegen: Nutzer staken NFTs einer bestimmten Kollektion, verdienen pro Sekunde Belohnung – mit Sperrfrist und Empfehlungsbeteiligung."
---

# NFT-Staking-Mining erstellen

Beim NFT-Staking-Mining landen NFTs in einem Pool und produzieren laufend Belohnungs-Token. Nutzer können mehrere NFTs auf einmal staken, die Belohnung wächst pro Sekunde, ist jederzeit abholbar, und beim Unstaken kommen dieselben NFTs zurück.

Der Ablauf entspricht [Staking-Mining erstellen](create-mining.md); der Unterschied: Staking-Asset ist eine NFT-Kollektion statt eines ERC-20.



## Vorbereitung

1. Eine EVM-Wallet ([MetaMask installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) mit nativer Währung für Deployment-Gebühr und Gas.
2. Die **NFT-Vertragsadresse**, die akzeptiert wird. Der Pool nimmt nur NFTs dieser Kollektion; Nutzer müssen ihre NFTs vorher freigeben.
3. **Belohnungs-Token**: kommt aus der Ersteller-Wallet. Kalkuliere „Tagesbelohnung × Tage“.
4. Entscheiden, ob Sperrfrist und Empfehlungsbeteiligung gesetzt werden.

## Schritte

### 1. Wallet verbinden und Netzwerk wählen

Öffne [https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56), verbinde die Wallet und wähle das Netzwerk.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-form.png" alt=""><figcaption><p>NFT-Staking-Parameter eintragen</p></figcaption></figure>

### 2. Mining-Parameter eintragen

<figure><img src="../.gitbook/assets/en-ft-nftstaking-fields.png" alt=""><figcaption><p>NFT-Vertrag, Belohnungs-Token und Tagesbelohnung eintragen</p></figcaption></figure>

* **Startzeit**: erst dann beginnt die Verzinsung.
* **Laufzeit (Tage)**: wie viele Tage der Pool läuft.
* **NFT-Vertragsadresse**: akzeptiert nur NFTs dieser Kollektion.
* **Belohnungs-Token**: Adresse des Tokens, den Nutzer verdienen.
* **Owner-Adresse**: Pool-Admin, kann Projektinfos und Sperrfrist ändern; Standard ist die aktuelle Wallet.
* **Tagesbelohnung**: wie viel Belohnungs-Token pro Tag, Nachkommastellen erlaubt.

### 3. Optionale Limits

<figure><img src="../.gitbook/assets/en-ft-nftstaking-limits.png" alt=""><figcaption><p>Sperrfrist, Limit pro Adresse und weitere optionale Grenzen</p></figcaption></figure>

Nach dem Aktivieren des jeweiligen Schalters lässt sich einstellen:

* **Höchst- / Mindeststake**: begrenzt die Zahl der NFTs pro Adresse.
* **Empfehlungsbeteiligung (%)**: Einlader erhalten einen Anteil an den Mining-Erträgen ihrer Ebene.
* **Sperrfrist (Tage)**: nach dem Staken so viele Tage warten; 0 heißt keine Sperre.

Die Seite berechnet live die Gesamtbelohnung; vor dem Absenden das Guthaben an Belohnungs-Token prüfen.

### 4. Gebühren prüfen und erstellen

Parameter bestätigen, `NFT-Staking erstellen bestätigen` klicken und in der Wallet die Freigabe der Belohnungs-Token plus Deployment-Gebühr und Gas bestätigen. Danach steht der Pool sofort in der [NFT-Staking-Liste](https://www.gtokentool.com/miningListnft).

<figure><img src="../.gitbook/assets/en-ft-nftstaking-submit.png" alt=""><figcaption><p>Gebühren prüfen und das NFT-Staking erstellen</p></figcaption></figure>

## Ergebnis und Hinweise

* Nutzer finden den Pool in der [NFT-Staking-Liste](https://www.gtokentool.com/miningListnft) und können dort mehrere NFTs auf einmal staken, unstaken und Belohnungen abholen.
* Die Pool-Seite zeigt Teilnehmerzahl, Gesamtstake, Start und Ende, Gesamtausschüttung, Sperrdauer sowie akzeptierte NFT-Kollektion und Belohnungs-Token.
* Als Owner kannst du in der [Pool-Verwaltung](https://www.gtokentool.com/mining/info?chainId=56) Projektname, Kurzbeschreibung, Social-Links und Sperrdauer ändern; Belohnung, Laufzeit und Limits sind nach dem Erstellen fix.
* Während des Stakings liegen die NFTs im Pool; beim Unstaken kommen dieselben tokenIds zurück.

## FAQ

### F: Welche NFTs lassen sich staken?

**A:** Nur die Kollektion, die beim Deployment des Pools angegeben wurde. Die Pool-Seite zeigt die Kollektionsadresse – vor dem Staken prüfen.

### F: Wie viele NFTs gehen auf einmal?

**A:** Mehrere gleichzeitig. Die Obergrenze hängt davon ab, wie viele NFTs dieser Kollektion du hältst; pro Adresse gelten weiter die Einstellungen für Mindest- und Höchststake.

### F: Kommt dieselbe NFT-Reihe zurück?

**A:** Ja. Während des Stakings liegen sie im Pool-Vertrag, beim Unstaken kommen dieselben tokenIds zurück.

### F: Ist Unstaken während der Sperrfrist möglich?

**A:** Nein. Die Sperrfrist zählt ab dem letzten Stake; erst danach ist Unstaken möglich, erwirtschaftete Belohnungen lassen sich vorher abholen.

### F: Was passiert bei leerem Belohnungspool?

**A:** Staken geht weiter, aber es entstehen keine neuen Erträge, bis das Team Belohnungs-Token nachlegt.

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
