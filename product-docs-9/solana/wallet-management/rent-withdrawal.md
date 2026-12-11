---
description: "Token-Konten der aktuellen Wallet schließen und die Miete zurückholen; Servicegebühr 5 % des zurückgeholten Betrags."
---

# Miete zurückholen

Auf Solana bindet jedes Token-Konto etwa **0,00204 SOL** Miete. Das Tool **Miete zurückholen** von GTokenTool durchsucht die Wallet nach leeren oder nicht mehr benötigten Token-Konten, schließt sie und schickt die Miete zurück in die Wallet. Token-2022 wird unterstützt. Die Seite bietet die Modi „Aktuelles Wallet“ und „Wallets im Batch importieren“; die Batch-Nutzung steht im [Tutorial zum Zurückholen der Miete im Batch](rent-bulk-withdrawal.md).

Die Servicegebühr beträgt **5 %** des zurückgeholten Betrags (etwa **0,0001 SOL** pro Konto). Das Wallet-Guthaben muss über **0,001 SOL** liegen, damit die Miete zurückgeholt werden kann (für die Netzwerkgebühr).

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Ein Wallet, das schon Token empfangen hat und leere oder schließbare Konten besitzt.
3. Mindestens etwa **0,001 SOL** im Wallet für die Netzwerkgebühr.
4. Netzwerk **Solana Mainnet** wählen. Demo-Screenshots können „Connect“ ohne echte Verbindung zeigen – verbinde in der Praxis und wähle Mainnet.

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne: [https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)

Wähle **Solana Mainnet** und klicke auf „Connect“. Standardmäßig ist der Tab „Aktuelles Wallet“ aktiv.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-top.png" alt="Miete zurückholen im aktuellen Wallet"><figcaption><p>Konten schließen und Solana-Miete zurückholen (aktuelles Wallet)</p></figcaption></figure>

### 2. Sicherheitshinweise lesen und Konten filtern

Öffne zuerst unbedingt „Sicherheitshinweise – bitte einmal lesen“:

1. Leere Konten zu schließen ist in der Regel harmlos; die zugehörige Miete kannst du bedenkenlos abholen.
2. Bei **nicht leeren Konten** werden Token bzw. NFTs vor dem Schließen verbrannt – prüfe, dass sie keinen Wert mehr haben.
3. Der zurückgeholte Betrag stammt aus dem geschlossenen Konto selbst und hängt nicht von der Zahl der Token darin ab (bei 1 oder 100.000 Token ist die Miete gleich).
4. Die geschätzte Summe kann leicht von der tatsächlichen abweichen; maßgeblich ist die Ausführung.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-safety-notice.png" alt="Sicherheitshinweise"><figcaption><p>Overlay mit den Sicherheitshinweisen</p></figcaption></figure>

Nutze den Filter „Alle / Leere Konten“ und dann „Alles auswählen“ oder einzelne Haken. Mit „Leere Konten zurückholen“ schließt du leere Konten gleich mit.

### 3. Zurückholen bestätigen und signieren

Prüfe „Voraussichtlich zurückholbar“ und die Zahl der zu schließenden Konten, starte das Zurückholen über den Button auf der Seite und bestätige in der Wallet. Die Gebührenzeile weist darauf hin, dass die Servicegebühr 5 % beträgt.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-list.png" alt="Token-Liste und Schalter für leere Konten"><figcaption><p>Token-Liste und Schalter „Leere Konten zurückholen“</p></figcaption></figure>

{% hint style="danger" %}
Sind nicht leere Konten einmal verbrannt, lässt sich das nicht rückgängig machen. Prüfe noch einmal, dass in der Liste keine Token oder NFTs mit Wert stehen.
{% endhint %}

### 4. Bei mehreren privaten Schlüsseln

Wechsle zum Tab „Wallets im Batch importieren“ (die URL wird zu `rentRecovery?mode=batch`); den Ablauf beschreibt das Batch-Tutorial. Du kannst auch über den [Batch-Einstieg](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery) hineingehen (leitet in den Batch-Modus derselben Seite um).

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-batch-mode.png" alt="Tab „Wallets im Batch importieren“"><figcaption><p>Modus „Wallets im Batch importieren“ derselben Seite</p></figcaption></figure>

## Ergebnis und Hinweise

* Die Seite meldet Erfolg, das SOL-Guthaben steigt; die Transaktion lässt sich auf [Solscan](https://solscan.io) prüfen.
* Pro geschlossenem Konto kommen etwa **0,00204 SOL** zurück, davon etwa 5 % als Servicegebühr.
* Regeln für USDC usw. stehen im Hinweis des Batch-Modus; im Modus „Aktuelles Wallet“ gelten die in der Liste wählbaren Konten.

## FAQ

### F: Was ist die Konto-Miete auf Solana?

**A:** Jedes Token-Konto muss eine bestimmte Menge SOL hinterlegen, um zu bestehen; wird das Konto geschlossen, kommt diese Miete zurück.

### F: Worin unterscheiden sich leere und nicht leere Konten?

**A:** Leere Konten haben ein Guthaben von 0; Schließen holt die Miete zurück. Bei nicht leeren Konten wird das Guthaben vor dem Schließen verbrannt – das ist unumkehrbar.

### F: Warum meldet die Seite zu wenig Guthaben?

**A:** Das Wallet braucht mehr als etwa 0,001 SOL für die Netzwerkgebühr. Sende zuerst etwas SOL hin und versuche es erneut.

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
