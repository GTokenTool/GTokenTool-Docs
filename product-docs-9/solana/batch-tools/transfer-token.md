---
description: >-
  Solana-Sammeltransfer: einmal signieren und SOL oder SPL-Token an viele
  Adressen senden.
icon: list
---

# Solana-Sammeltransfer-Tutorial

Das Sammeltransfer-Tool von GTokenTool sendet SOL oder SPL-Token von **einer Wallet** an viele Adressen: Token angeben, Empfänger und Beträge einfügen/hochladen, bestätigen und in Batches signieren. Ideal für Airdrops, Belohnungen und Multi-Wallet-Funding.

Plattformgebühr: **0,004 SOL pro Transaktion**. SOL bis **19** Adressen/Tx; SPL bis **8**. Längere Listen werden aufgeteilt und brauchen mehrere Signaturen.

## Video-Tutorial

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Voraussetzungen

1. Eine Solana-Wallet ([Phantom-Wallet Installationsanleitung](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Die zu sendenden SOL oder SPL-Token sowie die Empfängeradressen.
3. Genug SOL lassen: Servicegebühr und Netzwerkgebühren; neue Empfänger brauchen beim SOL-Empfang etwa **0,001 SOL** Rent.
4. Netzwerk **Mainnet (Main)** wählen. Demo-Screenshots können 「Connect」 ohne echte Verbindung zeigen — Wallet verbinden und Mainnet nutzen.

## Schritte

### 1. Sammeltransfer öffnen und Wallet verbinden

Öffnen: [https://sol.gtokentool.com/de/batchTool/batchTransfer](https://sol.gtokentool.com/de/batchTool/batchTransfer)

Oben rechts **Solana Mainnet** wählen und 「Connect」 klicken. Nach dem Verbinden zeigt der Bestätigungsbereich Salden an.

<figure><img src="../../.gitbook/assets/01-batch-transfer-form.png" alt="Sammeltransfer-Formular (Asset / Empfänger / Bestätigung)"><figcaption><p>Sammeltransfer-Formular (Asset / Empfänger / Bestätigung)</p></figcaption></figure>

### 2. Zu sendendes Asset wählen

In 「Vermögenswert übertragen」 die Token-Mint-Adresse einfügen; **Leer lassen, um SOL zu senden**. Danach erscheint der Saldo. SPL Token-2022-Fee-Token werden unterstützt.

Eine neue Adresse braucht beim ersten SOL-Empfang ca. **0,001 SOL** Rent; an neue Adressen besser mehr als **0,002 SOL** senden.

### 3. Empfängeradressen und Beträge eingeben

Im Editor 「Empfänger」 eine Zeile pro Empfänger:

```
Adresse,Betrag
```

Oder nur Adressen einfügen und 「Betrag automatisch ausfüllen」 klicken.

* **Datei hochladen**: Adressen oder `Adresse,Betrag`-Listen importieren
* **Leeren**: Editor leeren
* **+ Zufällige Adresse**: Zufällige Beispieladressen erzeugen (vor dem echten Versand ersetzen)

Duplikate werden entfernt und 「Wallets insgesamt」 angezeigt. Rechts fasst 「Bestätigen」 Summe, Saldo und Adressanzahl zusammen.

### 4. Beträge automatisch ausfüllen (optional)

「Betrag automatisch ausfüllen」 klicken und wählen:

* **Gleicher Betrag für alle**: gleicher Betrag für alle Adressen
* **Zufällig im Bereich**: Zufallsbetrag zwischen Min und Max je Adresse

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-modal.png" alt="Auto-Fill: gleicher Betrag"><figcaption><p>Auto-Fill: gleicher Betrag</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-random-range.png" alt="Auto-Fill: Zufall im Bereich"><figcaption><p>Auto-Fill: Zufall im Bereich</p></figcaption></figure>

### 5. Prüfen und senden

Rechte Zusammenfassung prüfen und den Senden-Button neben 「Connect」 klicken. Jeden Batch in der Wallet bestätigen.

* SOL: bis 19 Adressen pro Transaktion
* SPL: bis 8 Adressen pro Transaktion

Über dem Limit mehrfach signieren. Danach zeigt die Seite das Ergebnis.

{% hint style="info" %}
Private Keys und Signaturen bleiben im Browser; die Plattform speichert Ihren Private Key nicht. Im Zweifel eine neue Wallet mit kleinem Saldo nutzen.
{% endhint %}

## Ergebnisse & Hinweise

* Erfolg auf der Seite plus Eintrag auf [Solscan](https://solscan.io) (Hash oder Empfänger) = Batch on-chain.
* Gebühren/Limits laut Seitenfuß (aktuell 0,004 SOL/Tx; SOL 19, SPL 8).
* Neue SOL-Empfänger zahlen Rent; sehr kleine Beträge können die Adresse später kaum nutzbar machen.

## FAQ

### Q: Kann jede Adresse einen anderen Betrag bekommen?

**A:** Ja. `Adresse,Betrag` pro Zeile oder 「Zufällig im Bereich」.

### Q: Wie importiere ich Empfänger?

**A:** Einfügen oder Datei hochladen. Reine Adresslisten und `Adresse,Betrag` werden unterstützt.

### Q: Adresse und Saldo stimmen — warum Fehler?

**A:** Oft Node/Netzwerk. RPC wechseln, neu laden, erneut versuchen; SOL für Service- und Netzwerkgebühr prüfen.

## Mit GTokenTool verbinden

* **Telegram**: [Offizielle Gruppe beitreten](https://t.me/gtokentool)
* **Twitter (X)**: [Updates folgen](https://x.com/gtokentool)
* **Docs**: [GitBook-Dokumentation](https://docs.gtokentool.com/)
* **GitHub**: [GitHub-Repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [YouTube abonnieren](https://www.youtube.com/@GTokenTool)

> **Risikohinweis & Haftungsausschluss**
>
> GTokenTool kann diesen Hinweis jederzeit ohne Vorankündigung ändern oder streichen.
>
> Nur zu Informationszwecken. GTokenTool empfiehlt oder garantiert keine virtuellen Assets, Produkte oder Aktionen. Preise sind hochvolatil, Risiko ist groß. **Sorgfältig investieren.**
