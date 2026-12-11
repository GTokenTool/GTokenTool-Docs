---
description: Kaufaufträge bestimmter Token beobachten und nach festen Regeln automatisch verkaufen.
---

# Copy-Sell-Bot auf Solana

Der Copy-Sell-Bot beobachtet die Kaufaufträge der von dir gewählten Solana-Token und verkauft nach deinen Verkaufsregeln. Entweder überwacht ein Wallet alle gewählten Token, oder Wallets und Token werden der Reihe nach einander zugeordnet. Lass die Seite nach dem Start offen.

## Vorbereitung

1. Ein Rechner oder Handy mit Solana-Wallet ([Phantom-Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Die Adresse der Token, die überwacht werden sollen. In den „Verkaufsregeln“ dieser Seite ist die Pool-Route RAYDIUM CLMM (aktuell unterstützt), Basis-Token ist USDC.
3. Das Wallet, das die Verkäufe ausführt. Importiere es unter „Ausführendes Wallet“. Die Seite weist auf „Lokale Sitzung · keine Verwahrung privater Schlüssel“ hin. Gib deinen privaten Schlüssel niemandem weiter und zeige ihn nicht in Chats oder Screenshots.
4. Im ausführenden Wallet genug SOL (für Netzwerk- und Prioritätsgebühr), die Token zum Verkaufen und etwas USDC.
5. Willst du die Verkäufe nach Telegram schicken, bereite die Gruppen-ID vorher nach [Copy-Sell-Broadcasts einrichten](set-up-follow-up-selling-broadcasts-tutorial.md) vor.
6. Die Seite nennt eine Verkaufsgebühr von 5 %.

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne die Seite des Copy-Sell-Bots: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Klicke oben rechts auf **Connect** und prüfe, dass das Netzwerk **Solana Mainnet** ist.

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="Seite des Copy-Sell-Bots, oben rechts Connect und Solana Mainnet"><figcaption><p>Seite öffnen, Wallet verbinden und Netzwerk Solana Mainnet prüfen</p></figcaption></figure>

### 2. Überwachungsmodus wählen und Token hinzufügen

Wähle unter „Überwachte Token“ den Modus. Standardmäßig ist „Mehr-zu-mehr-Überwachung“ aktiv: Wallet und Token sind einander zugeordnet, das 1. Wallet gehört zum 1. Token, und so weiter. Bei „Ein-zu-viele-Überwachung“ reicht ein einziges Wallet, um alle gewählten Token zu überwachen.

Solange keine Token eingetragen sind, steht in der Liste: „Noch keine Token. Füge eine Token-Adresse hinzu, um die erste Überwachung anzulegen.“

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="Überwachte Token: Ein-zu-viele- und Mehr-zu-mehr-Überwachung, Liste leer"><figcaption><p>„Ein-zu-viele“ oder „Mehr-zu-mehr“ wählen und dann Token hinzufügen</p></figcaption></figure>

Klicke auf „+ Token hinzufügen“ und trage im Fenster „Token-Überwachung hinzufügen“ die Adressen nach dem Hinweis „Token-Adresse eingeben, eine pro Zeile“ ein. Unten steht die Zahl der Adressen nach dem Entdoppeln. Mit „Leeren“ startest du neu, mit „Bestätigen“ übernimmst du die Liste.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Fenster Token-Überwachung hinzufügen"><figcaption><p>Token-Adresse eingeben, eine pro Zeile, und bestätigen</p></figcaption></figure>

### 3. Verkaufsregeln setzen

In den „Verkaufsregeln“ ist die Pool-Route derzeit RAYDIUM CLMM, markiert mit „aktuell unterstützt“; Basis-Token ist USDC.

„Nach Kaufgröße filtern“ und „Alles verkaufen und weiter folgen“ lassen sich bei Bedarf einschalten. Mit „Nach Kaufgröße filtern“ erscheinen „USDC-Betrag mindestens“ und „Token-Menge mindestens“; leere Felder bedeuten keine Grenze. Mit „Alles verkaufen und weiter folgen“ erscheint eine „USDC-Schwelle“: Ist sie erreicht, wird zuerst die ganze Position verkauft und danach weiter den Kaufaufträgen gefolgt. Ohne Filter reagiert der Bot auf jeden erfassten Kaufauftrag.

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="Verkaufsregeln: RAYDIUM CLMM, Basis-Token USDC"><figcaption><p>Verkaufsregeln: Pool-Route RAYDIUM CLMM, Basis-Token USDC</p></figcaption></figure>

### 4. Telegram-Benachrichtigung einrichten (optional)

„Benachrichtigungen und Infrastruktur“ ist optional – ohne Angaben läuft die Überwachung trotzdem. Auf der Copy-Sell-Seite ist „Telegram-Benachrichtigung“ standardmäßig an. Trage unter „Gruppen-ID“ deine Telegram-Gruppen-ID ein; der Platzhalter lautet „Deine Telegram-Gruppen-ID eingeben“. Wie du die ID bekommst und den Broadcast-Bot einlädst, steht unter [Copy-Sell-Broadcasts einrichten](set-up-follow-up-selling-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Telegram-Benachrichtigung und Gruppen-ID"><figcaption><p>Auf der Copy-Sell-Seite ist die Telegram-Benachrichtigung standardmäßig an; Gruppen-ID eintragen</p></figcaption></figure>

### 5. Ausführendes Wallet importieren

Klicke unter „Ausführendes Wallet“ auf „Wallet importieren“. Daneben stehen „Wallets aktualisieren“, „Alle löschen“ sowie „Überweisen“ und „Zusammenführen“. Die Tabelle hat die Spalten #, Adresse, SOL-Bestand, USDC-Bestand, Aktion. Im leeren Zustand steht: noch keine Wallets importiert, „Wallet importieren“ klicken. Die Seite erklärt: „Importiere nach Bedarf, doppelte Wallets sind erlaubt.“

Klicke vor jeder Nutzung auf „Wallets aktualisieren“, um die aktuellen Bestände zu sehen. Klebe private Schlüssel nicht in Tutorials oder Chats.

Im Ein-zu-viele-Modus überwacht ein Wallet alle gewählten Token. Im Mehr-zu-mehr-Modus gehört das 1. Wallet zum 1. Token; die FAQ der Seite verlangen, dass die Zahl der angehakten Wallets der Zahl der gewählten Token entspricht, und die Hinweise ergänzen, dass sie sie nicht überschreiten darf.

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="Ausführendes Wallet, leerer Zustand"><figcaption><p>Ausführendes Wallet importieren. Ohne Import ist die Liste leer</p></figcaption></figure>

### 6. Startprüfung kontrollieren und „Nicht überwachte Token starten“ klicken

Unter „Überwachung starten“ siehst du die „Prüfung vor dem Start“. Fehlt etwas, steht dort bei den Token „mindestens einen auswählen“, bei den Wallets „Wallet importieren“ und auf der Seite der Verkaufsregeln „jeder erfasste Kaufauftrag“. Passt alles, klicke auf „Nicht überwachte Token starten“. Zum Beenden klickst du auf „Auswahl stoppen“.

Solange Token oder Wallets fehlen, ist „Nicht überwachte Token starten“ nicht verfügbar.

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="Prüfung vor dem Start, Nicht überwachte Token starten, Auswahl stoppen"><figcaption><p>Prüfung vor dem Start kontrollieren, dann „Nicht überwachte Token starten“</p></figcaption></figure>

### 7. Seite offen lassen und das Ausführungslog verfolgen

Nach dem Start muss die Seite offen bleiben. Ohne Ereignisse steht im Ausführungslog: „Noch keine Ereignisse. Nach dem Start erscheinen hier erfasste Kaufaufträge, Verkaufsergebnisse und Transaktionslinks.“ Mit „Log leeren“ räumst du die Liste auf. Darunter stehen „Verkaufsgebühr · 5 %“ und „Lokale Sitzung · keine Verwahrung privater Schlüssel“.

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="Leeres Ausführungslog, unten Verkaufsgebühr 5 %"><figcaption><p>Ausführungslog. Unten Verkaufsgebühr 5 % sowie lokale Sitzung, keine Verwahrung privater Schlüssel</p></figcaption></figure>

Hast du Telegram-Broadcasts eingerichtet, kommen die Verkaufsmeldungen auch in der Gruppe an. Der Screenshot dient nur dem Abgleich des Formats, nicht dem Ergebnis dieses Durchlaufs.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Beispiel einer Telegram-Verkaufsmeldung"><figcaption><p>Beispiel für das Telegram-Format (nicht das Ergebnis dieses Durchlaufs)</p></figcaption></figure>

## Ergebnis und Hinweise

* Jeder Verkauf ist eine echte On-Chain-Transaktion. Prüfe vor dem Start Überwachungsmodus, Verkaufsregeln, Schwellen und die Zuordnung der Wallets.
* Während des Laufs muss die Seite offen bleiben, sonst kann die Überwachung abbrechen.
* Die Verkaufsgebühr beträgt 5 %.
* Ein-zu-viele und Mehr-zu-mehr ordnen Wallets unterschiedlich zu – prüfe den aktiven Modus, bevor du Wallets importierst oder anhakt.

## FAQ

### F: Was kostet der Copy-Sell-Bot?

**A:** Die Seite nennt 5 % Servicegebühr (Verkaufsgebühr 5 %).

### F: Welche Wallets nutzt der Bot?

**A:** Im Ein-zu-viele-Modus überwacht ein Wallet alle gewählten Token; im Mehr-zu-mehr-Modus gehört das 1. Wallet zum 1. Token, und die Zahl der angehakten Wallets muss der Zahl der gewählten Token entsprechen.

### F: Verkauft der Bot automatisch?

**A:** Ja. Sobald die Verkaufsregel greift, verkauft der Bot automatisch. Jeder Verkauf ist eine echte On-Chain-Transaktion – prüfe deshalb vor dem Start Auslöser, Schwellen und die Zuordnung der Wallets.

### F: Welche Pools werden derzeit unterstützt?

**A:** In den aktuellen „Verkaufsregeln“ ist die Pool-Route RAYDIUM CLMM (aktuell unterstützt), Basis-Token ist USDC.

### F: Wie richte ich Telegram-Broadcasts ein?

**A:** Siehe [Copy-Sell-Broadcasts einrichten](set-up-follow-up-selling-broadcasts-tutorial.md). Auf dieser Seite „Telegram-Benachrichtigung“ einschalten und die Gruppen-ID eintragen.

### F: Verwahrt die Plattform meinen privaten Schlüssel?

**A:** Die Seite weist auf „Lokale Sitzung · keine Verwahrung privater Schlüssel“ hin. Importiere nur über „Wallet importieren“ auf der offiziellen Seite und gib deinen privaten Schlüssel niemandem weiter.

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
