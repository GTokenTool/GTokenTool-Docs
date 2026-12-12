---
description: Token von einer Adresse an viele Empfänger senden. CSV-Import, gleiche oder variable Beträge, mehrere Überweisungen pro Transaktion – bis zu 90 % weniger Gas.
---

# Batch-Überweisung / Airdrop

Das Tool ist für Entwickler und Projektteams gedacht, die Token regelmäßig in großen Mengen verteilen. Über eine schlichte Oberfläche bist du in unter einer Minute vom Adress-Import bis zur bestätigten Überweisung durch.

## Video-Tutorial

{% embed url="https://youtu.be/_h8hc6uVms8" %}

## Vorbereitung

* Wallet verbinden und Netzwerk prüfen; native Währung für Gas und Servicegebühr bereithalten.
* Asset festlegen: Token-Adresse leer lassen für die native Währung, sonst ERC-20- bzw. BEP-20-Vertragsadresse eintragen.
* Adressen und Beträge vorbereiten: CSV-/TXT-Datei oder direkt „Adresse,Betrag“ einfügen, eine Zeile pro Empfänger.
* Servicegebühr 0,01 in nativer Währung pro 200 Adressen, abgerechnet pro Batch.

## Schritte

### 1. Wallet verbinden

Öffne [Batch-Airdrop](https://gtokentool.com/sendertoken?chainId=56), verbinde deine Wallet und prüfe das Netzwerk.

<figure><img src="../.gitbook/assets/en-batch2-send-connect.png" alt=""><figcaption><p>Wallet verbinden und Netzwerk prüfen</p></figcaption></figure>

### 2. Empfänger und Liste eintragen

Bleibt die Token-Adresse leer, versendest du die native Währung; bei einer ERC-20-Adresse wird einmal die Gesamtsumme freigegeben. Adressen und Beträge lädst du als CSV/TXT hoch oder fügst sie direkt ein, eine Zeile pro Eintrag.

<figure><img src="../.gitbook/assets/en-batch2-send-list.png" alt=""><figcaption><p>Adressen und Beträge eintragen, rechts steht die Zahl der gültigen Zeilen</p></figcaption></figure>

### 3. Servicegebühr prüfen und senden

Ab 200 Adressen wird automatisch in Batches aufgeteilt, die Gebühr fällt pro Batch an. Betrag prüfen, senden und jeden Batch in der Wallet bestätigen.

<figure><img src="../.gitbook/assets/en-batch2-send-submit.png" alt=""><figcaption><p>Servicegebühr prüfen und senden</p></figcaption></figure>

## Ergebnis und Hinweise

* Maximal 200 Adressen pro Batch, darüber wird automatisch geteilt – ein Klick zum Bestätigen pro Batch.
* ERC-20 wird nur im ersten Batch einmal freigegeben und danach wiederverwendet; native Währung braucht keine Freigabe.
* Die Servicegebühr fällt pro Batch an, unabhängig von der Adresszahl; Gas kommt extra.
* Vor dem Senden werden Adressen und Beträge geprüft, fehlerhafte Formate werden vor der Zahlung markiert.

## FAQ

### F: Was ist eine Batch-Überweisung?

**A:** Mehrere Adressen bekommen in einem Rutsch Token – schnell und gasgünstig.

### F: Wie hoch ist die Gebühr?

**A:** 0,01 BNB pro 200 Adressen, deutlich billiger als einzelne Überweisungen.

### F: Kann ich auch BNB senden?

**A:** Ja, Token und BNB gehen beide im Batch.

### F: Kommt Geld aus fehlgeschlagenen Sendungen zurück?

**A:** Fehlgeschlagene Beträge werden automatisch zurückgebucht, bereits erfolgreiche Überweisungen bleiben bestehen.

GTokenTool ist ein effizientes, sicheres Automatisierungstool für die Solana-Chain: SOL und SPL-Token ohne Code in großem Umfang per Airdrop an viele Adressen verteilen.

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

