---
description: "Pump.fun-Token mit mehreren importierten Wallets im selben Jito-Bundle kaufen."
---

# Pump: Ein-Klick-Kauf

„Importierte Wallets im Batch kaufen“ kauft mit mehreren Wallets über Routing im selben Jito-Bundle. Laut Seitenbeschreibung sind auf Pump intern und auf PumpSwap bis zu **10** Wallets möglich, auf Raydium etwa **15**; die Servicegebühr beträgt **0,005 SOL pro Wallet** (Mitglieder 0,001 SOL) und wird zusammen mit dem Jito-Trinkgeld vom **ersten importierten Wallet** gezahlt; der Slippage liegt fest bei 100 %.

## Videotutorial

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)), Netzwerk **Solana Mainnet**.
2. Die Adresse des Tokens, den du kaufen willst, und die importierten Wallets für den Kauf.
3. Pro Wallet laut Leitfaden auf der Seite: Kaufbetrag der Zeile × 1,01 plus etwa 0,007 SOL Gas; das erste importierte Wallet muss zusätzlich die gesamte Servicegebühr und das Jito-Trinkgeld abdecken.
4. **Gebühren (maßgeblich ist die aktuelle Anzeige auf der Seite)**: Die Gebühr wird mit **0,005 SOL** angezeigt; Stufen für das Bribe-Trinkgeld standardmäßig **0,0001** / schnell **0,0003** / sehr schnell **0,0008** SOL.

## Schritte

### 1. Seite „Importierte Wallets im Batch kaufen“ öffnen

Öffne: [https://sol.gtokentool.com/zh-CN/pump/pumpBuy](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)

Der Seitentitel lautet „Importierte Wallets im Batch kaufen“. Klicke auf **Connect**, um die Wallet zu verbinden.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-01-full.png" alt="Ganze Seite „Importierte Wallets im Batch kaufen“ ohne verbundene Wallet"><figcaption><p>Ganze Seite ohne Verbindung: Kauftoken, Wallet-Liste und Beschleunigungs-Trinkgeld</p></figcaption></figure>

### 2. Kauftoken eintragen

Trage unter „01 Kauftoken“ gemäß „Token-Adresse auswählen oder eingeben“ den Token ein oder wähle ihn aus.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-02-token.png" alt="Leeres Eingabefeld für den Kauftoken"><figcaption><p>Die Adresse des Tokens auswählen oder eingeben, den du kaufen willst</p></figcaption></figure>

### 3. (Optional) An eine bestimmte Adresse kaufen

Der Platzhalter von „Token an eine bestimmte Adresse kaufen (optional)“ sagt: Die gekauften Token gehen an die angegebene Adresse; ohne Angabe wird auf das jeweilige Konto gekauft. Der Button „Aktuelles Wallet“ lässt sich wie auf der Seite beschrieben nutzen.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-03-recv-optional.png" alt="Optionales Feld für die Zieladresse"><figcaption><p>Optional eine Empfängeradresse eintragen; ohne Angabe wird auf das jeweilige importierte Konto gekauft</p></figcaption></figure>

### 4. Wallets importieren und Kaufmengen eintragen

Klicke unter „02 Wallet-Liste“ auf „Wallet importieren“. Der Leerzustand meldet: Noch keine Wallets importiert, zum Hinzufügen auf „Wallet importieren“ klicken. Die Tabelle enthält die Spalten #, Adresse, SOL-Guthaben, Kaufmenge und Aktion. Der Summenbereich zeigt Anzahl der Adressen, SOL-Guthaben und Gesamtkaufmenge.

{% hint style="warning" %}
Private Schlüssel werden nur lokal zum Signieren verwendet. Gib sie niemals weiter. Nach dem Import kannst du mit „Wallets aktualisieren“ die Guthaben prüfen und dann die Kaufmenge je Zeile eintragen.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-04-wallets-empty.png" alt="Leerzustand der Wallet-Liste im Batch-Kauf"><figcaption><p>Nach dem Import die Kaufmenge je Zeile eintragen; ohne Import bleibt die Liste leer</p></figcaption></figure>

### 5. Bribe-Trinkgeld festlegen und absenden

Wähle unter „03 Beschleunigungs-Trinkgeld“ Standard / Schnell / Sehr schnell oder ein eigenes Trinkgeld. Ohne Verbindung zeigt der Button **Connect**; nach dem Verbinden und Prüfen der Gesamtkaufmenge sendest du über den Button auf der Seite ab und bestätigst in der Wallet. Landet das Bundle nicht on-chain, fallen laut Leitfaden weder Servicegebühr noch Trinkgeld an (dieses Tutorial zeigt keinen Screenshot eines erfolgreichen Hashes).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-05-tip-fee.png" alt="Beschleunigungs-Trinkgeld und Gebühr 0,005 SOL"><figcaption><p>Stufe für das Bribe-Trinkgeld wählen; die Gebühr wird mit 0,005 SOL angezeigt</p></figcaption></figure>

## Ergebnis und Hinweise

* Alle Kaufaufträge gehen als ein Jito-Bundle raus: alles oder nichts.
* Das erste importierte Wallet muss Servicegebühr × Anzahl der Wallets, das Jito-Trinkgeld und – wenn eine Empfängeradresse eingetragen ist – mögliche Miete für das Token-Konto abdecken.
* Die Kaufbeträge der Wallets dürfen unterschiedlich sein; leere Zeilen verhindern in der Regel das Absenden.
* Die Seite erkennt automatisch, ob der Token noch auf der Bonding-Curve liegt oder schon auf PumpSwap ist; Token mitten in der Migration lassen sich eventuell nicht kaufen.

## FAQ

### F: Wie viel SOL braucht jedes Wallet?

**A:** Laut Leitfaden auf der Seite mindestens Betrag der Zeile × 1,01 plus 0,007 SOL Gas. Das erste importierte Wallet zahlt zusätzlich Servicegebühr und Jito-Trinkgeld.

### F: Müssen alle Wallets denselben Betrag kaufen?

**A:** Nein. Jede importierte Adresse hat ein eigenes Feld für die Kaufmenge.

### F: Wie viele Wallets sind maximal möglich?

**A:** Beschreibung und Leitfaden nennen: Pump intern und PumpSwap 10; Raydium 15. Maßgeblich ist die aktuelle Anzeige auf der Seite.

### F: Fallen bei einem fehlgeschlagenen Bundle Servicegebühr und Trinkgeld an?

**A:** Laut Seite stecken Servicegebühr und Trinkgeld in der gebündelten Transaktion; landet das Bundle nicht on-chain, wird nichts abgezogen. Nur tatsächlich bestätigte Transaktionen zahlen ihre jeweilige Netzwerkgebühr.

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
