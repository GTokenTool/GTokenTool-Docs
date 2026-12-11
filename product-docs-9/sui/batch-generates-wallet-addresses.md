---
description: "Sui-Wallets im Batch erzeugen: Adressen und Schlüssel lokal generieren, als Excel sichern."
---

# Sui-Wallets im Batch erstellen

Viele Sui-Wallets von Hand zu erstellen kostet viel Zeit, vor allem das Sichern der Seed-Phrasen. Der Wallet-Generator von GTokenTool braucht nur eine Anzahl: Adressen und private Schlüssel entstehen lokal im Browser und lassen sich als Excel exportieren – praktisch für Batch-Transfer oder Market-Making-Tools.

Die Erzeugung läuft komplett im Browser, ohne Server und ohne Gebühr.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Ein vertrauenswürdiger Rechner; trenne vor der Erzeugung am besten die Internetverbindung.
2. Chrome, Edge oder ein vergleichbarer Browser für [https://sui.gtokentool.com](https://sui.gtokentool.com/).
3. Das Tool braucht keine Wallet-Verbindung und verbraucht kein SUI.
4. Exportiere direkt nach der Erzeugung die Excel-Datei und sichere die Schlüssel offline; nach einem Neuladen der Seite sind nicht exportierte Wallets verloren.

## Schritte

### 1. Seite für die Batch-Erstellung öffnen

Öffne: [https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-form.png" alt="Seite zum Erstellen von Wallets"><figcaption><p>Wallets im Batch erstellen: Anzahl eingeben</p></figcaption></figure>

### 2. Anzahl eingeben und Wallets erzeugen

Trage die gewünschte Anzahl ein und klicke auf „Wallets erzeugen“. Der Browser generiert Adressen und Schlüssel lokal und zeigt sie in der Tabelle darunter an.

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-generated.png" alt="Erzeugte Wallets"><figcaption><p>Wallets erzeugen: Liste mit Adressen und Schlüsseln</p></figcaption></figure>

### 3. Excel exportieren und sichern

Klicke auf „Excel exportieren“, um Adressen und Schlüssel lokal zu speichern. Am besten offline sichern, nicht in Cloud-Laufwerke oder Chat-Tools hochladen.

## Ergebnis und Hinweise

* Der Wallet-Generator ist ein kostenloses Angebot und **kostet nichts**.
* Die Schlüssel dienen nur der Erzeugung und dem späteren Import; die Erzeugung läuft lokal im Browser, die Plattform speichert nichts.
* Nutze die erzeugten Wallets am besten als temporäre Wallets und lege keine Kernassets darauf.
* Nach einem Neuladen oder Schließen der Seite sind nicht exportierte Wallets verloren – exportiere vorher.
* Nach dem Import in Batch-Transfer oder Markt-Bot erst mit kleinen Beträgen testen.

## FAQ

### F: Werden die Wallets lokal erzeugt?

**A:** Ja. Adressen und Schlüssel entstehen im Browser, ohne Server. Trotzdem am besten offline arbeiten und ein vertrauenswürdiges Gerät verwenden.

### F: In welchem Format liegen die exportierten Schlüssel?

**A:** Die Tabelle enthält zwei Spalten: Wallet-Adresse und privaten Schlüssel in Base64 – direkt importierbar in die Batch-Tools der Plattform.

### F: Ist die Batch-Erzeugung sicher?

**A:** Die Erzeugung läuft lokal, die Plattform speichert keine Schlüssel; das Risiko liegt vor allem im Gerät und im Umgang mit den Schlüsseln. Dediziertes Gerät nutzen, sofort exportieren, offline sichern und keine Screenshots oder Weiterleitungen der Schlüssel.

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
