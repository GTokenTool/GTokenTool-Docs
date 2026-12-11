---
description: "Ausgewählte Token aus der Wallet mit einem Klick in SOL verkaufen; Servicegebühr 1 % der erhaltenen SOL."
---

# Alle Wallet-Token verkaufen

Das Tool **Alles verkaufen** von GTokenTool durchsucht den Wallet-Bestand und verkauft nach dem Anhaken die Token in SOL. Es unterstützt die Quellen **Wallet** (aktuell verbunden) und **privater Schlüssel**; mit „Automatisch anhaken ≥ $“ hakst du per Dollarwert gleich mehrere Token an.

Servicegebühr der Plattform: **1 %** der je Trade erhaltenen SOL, zusammen mit der Transaktion abgeführt; **bei fehlgeschlagenem Tausch fällt keine Gebühr an**. Natives SOL bleibt in der Wallet; SPL und Token-2022 werden unterstützt. Das Verkaufen schließt **keine** leeren Token-Konten automatisch (je etwa 0,00204 SOL Miete; dafür separat [Miete zurückholen](rent-withdrawal.md)).

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) oder der private Schlüssel des Wallets, das verkauft werden soll.
2. Genug SOL im Wallet für Netzwerkgebühr und Servicegebühr.
3. Stelle sicher, dass die zu verkaufenden Token Liquidität haben; ohne Liquidität kann der Tausch scheitern.
4. Netzwerk **Solana Mainnet** wählen. Demo-Screenshots können „Connect“ ohne echte Verbindung zeigen – verbinde in der Praxis und wähle Mainnet.

## Schritte

### 1. Seite öffnen und Quelle wählen

Öffne: [https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)

Standardmäßig ist der Modus „Wallet“ aktiv: Wallet verbinden und auf „Liste aktualisieren“ klicken.

<figure><img src="../../.gitbook/assets/en-solwal-swap-source.png" alt="Alles verkaufen im Wallet-Modus"><figcaption><p>Quelle: Wallet oder privater Schlüssel</p></figcaption></figure>

Im Modus „Privater Schlüssel“ importierst du den Schlüssel wie angezeigt (nicht in einer unsicheren Umgebung).

<figure><img src="../../.gitbook/assets/en-solwal-swap-private-key.png" alt="Alles verkaufen im Modus mit privatem Schlüssel"><figcaption><p>Modus „Privater Schlüssel“: Schlüssel importieren und Liste aktualisieren</p></figcaption></figure>

### 2. Zu verkaufende Token anhaken

Die Liste zeigt Kürzel, Adresse, Wert und Guthaben der Token. Du hakst manuell an oder setzt „Automatisch anhaken ≥ $“ und klickst auf „Anhaken“ (im Beispiel 1, nach Bedarf anpassen). Die Seite fasst Anzahl und Wert der gewählten Token sowie den Gesamtwert des Wallets zusammen.

<figure><img src="../../.gitbook/assets/en-solwal-swap-list.png" alt="Token-Liste und automatisches Anhaken"><figcaption><p>Token-Liste, Schwelle für automatisches Anhaken und Zusammenfassung</p></figcaption></figure>

{% hint style="warning" %}
Verkaufen heißt verkaufen – Slippage und fehlgeschlagene Trades sind möglich. Prüfe die Liste vor dem Absenden; bei großen Beträgen zuerst einen kleinen Test durchführen.
{% endhint %}

### 3. Bestätigen und signieren

Prüfe die Gebührenzeile (**Gebühr: 1 %**), starte die Transaktion und bestätige in der Wallet. Bei einem fehlgeschlagenen Tausch fällt keine Plattformgebühr an, Netzwerkgebühren können aber trotzdem entstehen.

<figure><img src="../../.gitbook/assets/en-solwal-swap-submit.png" alt="Bestätigung und Gebührenzeile"><figcaption><p>Zusammenfassung und Gebührenzeile: nach Connect signieren und absenden</p></figcaption></figure>

## Ergebnis und Hinweise

* Die Seite meldet Erfolg und das SOL-Guthaben steigt; prüfbar auf [Solscan](https://solscan.io).
* Die Servicegebühr beträgt 1 % der erhaltenen SOL.
* Leere Konten werden nicht automatisch geschlossen; nutze bei Bedarf das Zurückholen der Miete.

## FAQ

### F: Werden alle Token zwangsweise verkauft?

**A:** Nein. Verkauft wird nur, was angehakt ist; über einen Wertschwellenwert hakst du mehrere Token auf einmal an.

### F: Warum sollte ich etwas SOL behalten?

**A:** Für Netzwerkgebühr und die 1 % Servicegebühr. Bei zu wenig Guthaben lässt sich die Transaktion eventuell nicht absenden.

### F: Was tun, wenn die Liste leer ist?

**A:** Klicke auf „Liste aktualisieren“. Bleibt sie leer, gibt es eventuell keinen Bestand, der Node ist verzögert oder die Token sind gerade nicht handelbar.

### F: Fällt bei einer fehlgeschlagenen Transaktion die Servicegebühr an?

**A:** Bei einem fehlgeschlagenen Tausch fällt keine Plattformgebühr an; On-Chain-Gas kann trotzdem anfallen.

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
