---
description: "Cetus-Pool auf Sui anlegen: CLMM-Pool erstellen und mit Startliquidität befüllen."
---

# Sui: Cetus-Pool anlegen und Liquidität hinzufügen

Cetus ist einer der größeren dezentralen Börsen (DEX) im Sui-Ökosystem und arbeitet ähnlich wie Uniswap V3 mit dem Kernprotokoll CLMM (konzentrierte Liquidität). Diese Anleitung zeigt den kompletten Ablauf, um bei Cetus einen Pool anzulegen und mit Startliquidität zu befüllen.

Hinweis: Cetus kann keine AMM-Pools anlegen, nur CLMM-Pools.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush) und sichern: [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Genug SUI in der Wallet für das Gas.
3. Die beiden Token für das Paar, mit ausreichendem Guthaben für die Startliquidität.

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## Schritte

### 1. Wallet verbinden

Öffne die Cetus-Website: [https://app.cetus.zone/](https://app.cetus.zone/) und klicke oben rechts auf „Wallet verbinden“.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

Wähle deine Wallet-App:

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

Nach dem Verbinden erscheint deine Adresse oben rechts. Klicke oben links auf **Earn** → **Pools** oder öffne direkt [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. Seite zum Anlegen des Pools öffnen

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. Token-Paar wählen

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

Paar bearbeiten: Klicke auf den Token, den du ändern willst, und wähle einen anderen; über die Token-Adresse kannst du suchen. Im Beispiel SUI und GToken (ein eigener Token).

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

Weiter geht es mit `continue`:

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. Einzahlungsbetrag wählen und Token in den Pool geben

Lege den Einzahlungsbetrag fest – diese Token gehen beim Anlegen in den Pool:

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

Klicke auf Erstellen:

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

Prüfe die eben gesetzten Pool-Daten und klicke dann auf die Schaltfläche:

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

Es öffnet sich die Transaktionsbestätigung der Wallet:

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

Nach der Bestätigung sind Pool und Liquidität angelegt:

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. Neuen Pool suchen

Kehre zur Seite aus Schritt 1 zurück, gib die Token-Adresse ein und klicke auf „Alle Pools“. Das Cetus-Frontend braucht meist rund 3 Minuten, bis der neue Pool erscheint:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Dann findest du die Daten des gerade angelegten Pools:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## Ergebnis und Hinweise

* Mit der Bestätigung ist der Pool da; die Liquidität wird beim Bestätigen der Transaktion eingezahlt.
* Cetus kann nur CLMM-Pools anlegen; für AMM-Pools brauchst du eine andere Plattform.
* Neue Pools erscheinen im Frontend mit rund 3 Minuten Verzögerung – das ist normal.
* Der Ablauf findet auf der Drittplattform Cetus statt; Gas und Pool-Regeln richten sich nach den Hinweisen auf der Cetus-Seite.

## FAQ

### F: Warum kann ich keinen AMM-Pool anlegen?

**A:** Cetus unterstützt nur CLMM-Pools mit konzentrierter Liquidität, keine klassischen AMM-Pools. Für AMM-Pools brauchst du eine Plattform, die das anbietet.

### F: Nach dem Anlegen ist der Pool im Frontend nicht sichtbar?

**A:** Das Cetus-Frontend braucht rund 3 Minuten; warte kurz und suche die Token-Adresse erneut.

### F: Geht der Einzahlungsbetrag sofort in den Pool?

**A:** Ja. Beim Bestätigen der Erstell-Transaktion gehen die angegebenen Token mit in den Pool.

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
