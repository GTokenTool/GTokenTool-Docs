---
description: Kaufaufträge eines Tokens nach eigenen Regeln beobachten und per Telegram-Hinweis oder automatisch einfrieren.
---

# Automatisches Einfrieren auf Solana

Das automatische Einfrieren beobachtet die von dir gewählten Solana-Token und behandelt passende Holder-Konten nach deinen Regeln; auf Wunsch kommt zuerst ein Hinweis per Telegram, und du bestätigst. Entweder überwacht ein Wallet die ganze Token-Warteschlange, oder Wallets und Token werden der Reihe nach einander zugeordnet. Lass die Seite nach dem Start offen.

## Vorbereitung

1. Ein Rechner oder Handy mit Solana-Wallet ([Phantom-Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Die Adresse der Token, die überwacht werden sollen.
3. Das Wallet, das einfriert – importiere es unter „Wallet zum Ausführen des Einfrierens“. Gib deinen privaten Schlüssel niemandem weiter und zeige ihn nicht in Chats oder Screenshots.
4. Im überwachenden Wallet genug SOL und Token sowie etwas USDC. Laut „Hinweis“ auf der Seite werden derzeit USDC-Liquiditätspools von Raydium CLMM beim Hinzufügen und Überwachen unterstützt.
5. Willst du Telegram-Hinweise erhalten, bereite die Gruppen-ID nach [Auto-Freeze-Broadcasts einrichten](set-up-auto-freeze-broadcasts-tutorial.md) vor. Auf dieser Seite ist „Telegram-Benachrichtigung“ standardmäßig aus und muss eingeschaltet werden.
6. Die Seite nennt eine Gebühr von 5 %; Solana-Netzwerk- und Prioritätsgebühr kommen separat dazu.

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne die Seite: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Klicke oben rechts auf **Connect** und prüfe, dass das Netzwerk **Solana Mainnet** ist.

<figure><img src="../../.gitbook/assets/autofreeze-enter.png" alt="Seite Automatisches Einfrieren, oben rechts Connect und Solana Mainnet"><figcaption><p>Seite öffnen, Wallet verbinden und Netzwerk Solana Mainnet prüfen</p></figcaption></figure>

### 2. Überwachungsmodus wählen

Wähle unter „Überwachungseinstellungen“ den Modus. Standardmäßig ist „Ein-zu-viele-Überwachung“ aktiv: Ein einziges Wallet überwacht alle gewählten Token. Bei „Mehr-zu-mehr-Überwachung“ sind Wallet und Token einander zugeordnet, das 1. Wallet gehört zum 1. Token, und so weiter. Teilen sich alle Token ein Signatur-Wallet, nimm „Ein-zu-viele“; braucht jeder Token ein eigenes Wallet, nimm „Mehr-zu-mehr“.

<figure><img src="../../.gitbook/assets/b2-autofreeze-monitor-settings.png" alt="Überwachungseinstellungen: Ein-zu-viele, automatisches Einfrieren, automatisch anhängen, erweiterte Einstellungen"><figcaption><p>Standardmäßig „Ein-zu-viele-Überwachung“. Automatisches Einfrieren und automatisches Anhängen sind standardmäßig aus</p></figcaption></figure>

### 3. Bei Bedarf „Automatisches Einfrieren“ und „Automatisch anhängen“ einschalten

„Automatisches Einfrieren“ ist standardmäßig aus; der Hinweis lautet: standardmäßig halbautomatisch über den TG-Bot einfrieren.

„Automatisch anhängen“ ist standardmäßig aus; der Hinweis lautet: wird zusammen mit automatisiertem Market-Making genutzt, synchronisiert beim Einschalten die Token-Infos und hängt sie an die Überwachung, ohne dass du manuell starten musst – vorher am besten die Token-Liste leeren. Nutzt du kein begleitendes automatisiertes Market-Making, lass es aus.

Automatisches Einfrieren und Telegram-Hinweise sind zwei getrennte Schalter: nur eines einschalten oder beides.

### 4. Bei Bedarf „Erweiterte Einstellungen“ öffnen (optional)

„Erweiterte Einstellungen“ sind als optional markiert und standardmäßig eingeklappt. Geöffnet lassen sich Benachrichtigung, Auslöser und Whitelist einstellen.

**Telegram-Benachrichtigung:** auf dieser Seite standardmäßig aus. Eingeschaltet erscheint „Gruppen-ID“ mit dem Platzhalter „Deine Telegram-Gruppen-ID eingeben“. Wie du die ID bekommst und den Broadcast-Bot einlädst, steht unter [Auto-Freeze-Broadcasts einrichten](set-up-auto-freeze-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Eingeschaltete Telegram-Benachrichtigung und Gruppen-ID"><figcaption><p>Auf dieser Seite ist die Telegram-Benachrichtigung standardmäßig aus; einschalten und „Gruppen-ID“ eintragen</p></figcaption></figure>

**Auslöser:** standardmäßig alles. „Nach Kaufgröße filtern“ ist standardmäßig aus. Eingeschaltet erscheinen „SOL-Kaufmenge ≥“ und „TOKEN-Kaufmenge ≥“ mit dem Platzhalter „Leer lassen, wenn diese Bedingung nicht gilt“. Ein USDC-Feld gibt es hier nicht.

<figure><img src="../../.gitbook/assets/b4-autofreeze-trigger-fields.png" alt="Nach Kaufgröße filtern: SOL-Kaufmenge und TOKEN-Kaufmenge"><figcaption><p>Nach dem Einschalten von „Nach Kaufgröße filtern“ Bedingungen über SOL- oder TOKEN-Kaufmenge setzen</p></figcaption></figure>

**Freeze-Whitelist:** Adressen auf der Whitelist werden nicht eingefroren. Eingeschaltet trägst du sie nach „eine Wallet-Adresse pro Zeile“ ein.

<figure><img src="../../.gitbook/assets/b5-autofreeze-whitelist-empty.png" alt="Freeze-Whitelist, Platzhalter eine Wallet-Adresse pro Zeile"><figcaption><p>Freeze-Whitelist: eine Wallet-Adresse pro Zeile</p></figcaption></figure>

**DEX-Auswahl / Pool-Route:** Standardwert ist PumpFun Swap, zur Wahl stehen derzeit Raydium CLMM und PumpFun Swap. Gleichzeitig schreibt der „Hinweis“ der Seite: „Derzeit werden USDC-Liquiditätspools von Raydium CLMM beim Hinzufügen und Überwachen unterstützt; achte darauf, dass das überwachende Wallet genug SOL, Token und etwas USDC hat.“ sowie „Willst du Token nachlegen, stoppe zuerst die Überwachung. Klappt das Stoppen nicht, lade die Seite neu.“ Im Dropdown steht PumpFun Swap, im Hinweis derzeit nur Raydium CLMM. Richte dich nach dem Pool, den du tatsächlich überwachen willst, wähle den passenden DEX auf der Seite und beachte die Hinweise.

<figure><img src="../../.gitbook/assets/b6-autofreeze-dex-dropdown.png" alt="DEX-Dropdown: Raydium CLMM und PumpFun Swap"><figcaption><p>Die DEX-Auswahl umfasst derzeit Raydium CLMM und PumpFun Swap, Standard ist PumpFun Swap</p></figcaption></figure>

### 5. Token in die Warteschlange aufnehmen

Die „Token-Warteschlange“ bietet „Token hinzufügen“, „Auswahl löschen“, „Auswahl ausführen“ und „Auswahl stoppen“. Die Spalten sind: Token-Adresse, erfasste Kaufaufträge, Status. Ist die Warteschlange leer, steht dort: noch keine Token in der Warteschlange, bitte zuerst hinzufügen oder im Batch importieren; Token-Adresse eingeben, eine pro Zeile.

Nach „Token hinzufügen“ oder „+ Token hinzufügen“ öffnet sich dasselbe Fenster „Token-Überwachung hinzufügen“ wie auf der Copy-Sell-Seite: Token-Adresse eingeben, eine pro Zeile, unten die Zahl nach dem Entdoppeln, dann „Leeren“ oder „Bestätigen“.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Fenster Token-Überwachung hinzufügen"><figcaption><p>Token in die Warteschlange aufnehmen, eine Adresse pro Zeile</p></figcaption></figure>

Willst du Token nachlegen, stoppe zuerst die Überwachung. Klappt das Stoppen nicht, lade die Seite neu.

### 6. Wallet zum Ausführen des Einfrierens importieren

Klicke unter „Wallet zum Ausführen des Einfrierens“ auf „Wallet importieren“. Daneben stehen „Wallets aktualisieren“, „Alle löschen“ sowie „Überweisen“ und „Zusammenführen“. Die Spalten sind: #, Adresse, SOL-Bestand, Basis-Token, Aktion. Im leeren Zustand steht: noch keine Wallets importiert, „Wallet importieren“ klicken. Die Seite erklärt: „Importiere nach Bedarf, doppelte Wallets sind erlaubt.“

Im Ein-zu-viele-Modus nutzen alle gewählten Token ein Signatur-Wallet. Im Mehr-zu-mehr-Modus gehört das 1. Wallet zum 1. Token; die Zahl der angehakten Wallets darf die Zahl der gewählten Token nicht übersteigen. Entfernst du Token, werden überzählige Wallets automatisch abgehakt.

<figure><img src="../../.gitbook/assets/b8-autofreeze-wallets-empty.png" alt="Wallet zum Ausführen des Einfrierens, leerer Zustand"><figcaption><p>Wallet zum Ausführen des Einfrierens importieren. Ohne Import ist die Liste leer</p></figcaption></figure>

### 7. Auf „Auswahl ausführen“ klicken und die Seite offen lassen

Hake zuerst die Token und die zugehörigen Wallets an, prüfe die Überwachungsregeln und klicke dann auf „Auswahl ausführen“. Zum Beenden klickst du auf „Auswahl stoppen“. Während des Laufs bleibt die Seite offen.

Ohne Ereignisse weist das Ausführungslog darauf hin, dass nach dem Start erfasste Kaufaufträge und Ergebnisse sichtbar sind. Mit „Log leeren“ räumst du die Liste auf. Darunter steht „Gebühr: 5 %“.

<figure><img src="../../.gitbook/assets/b9-autofreeze-run-and-logs.png" alt="Token-Warteschlange und Ausführungslog, Gebühr 5 %"><figcaption><p>In der Token-Warteschlange „Auswahl ausführen“ klicken und die Ergebnisse im Ausführungslog verfolgen. Unten steht Gebühr 5 %</p></figcaption></figure>

Ist die Telegram-Benachrichtigung eingeschaltet, kommen die Hinweise auch in der Gruppe an. Der Screenshot dient nur dem Abgleich des Formats, nicht dem Ergebnis dieses Durchlaufs.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Beispiel eines Telegram-Hinweises zum automatischen Einfrieren"><figcaption><p>Beispiel für das Telegram-Format (nicht das Ergebnis dieses Durchlaufs)</p></figcaption></figure>

## Ergebnis und Hinweise

* Während des Laufs muss die Seite offen bleiben, sonst kann die Überwachung abbrechen.
* Automatisches Einfrieren und Telegram-Hinweise sind unabhängig voneinander: nur eines einschalten oder beides.
* Die Seite nennt eine Gebühr von 5 %; Solana-Netzwerk- und Prioritätsgebühr kommen separat dazu.
* Die „DEX-Auswahl“ enthält derzeit PumpFun Swap und Raydium CLMM, der „Hinweis“ nennt aber nur die USDC-Pools von Raydium CLMM. Lies beides zusammen, wähle nach dem Pool, den du überwachen willst, und ignoriere die Hinweise zur Kapitalausstattung nicht.
* Willst du Token nachlegen, stoppe zuerst die Überwachung; klappt das nicht, lade die Seite neu.

## FAQ

### F: Was kostet das automatische Einfrieren?

**A:** Die Seite nennt 5 % Servicegebühr. Solana-Netzwerk- und Prioritätsgebühr kommen separat dazu.

### F: Welche Pools werden unterstützt?

**A:** Das Dropdown „DEX-Auswahl / Pool-Route“ umfasst derzeit Raydium CLMM und PumpFun Swap, Standard ist PumpFun Swap. Der „Hinweis“ der Seite nennt zusätzlich, dass derzeit USDC-Liquiditätspools von Raydium CLMM beim Hinzufügen und Überwachen unterstützt werden. Schau beide Stellen an.

### F: Wie richte ich Telegram-Hinweise ein?

**A:** Siehe [Auto-Freeze-Broadcasts einrichten](set-up-auto-freeze-broadcasts-tutorial.md). Auf dieser Seite „Erweiterte Einstellungen“ öffnen, „Telegram-Benachrichtigung“ einschalten und die Gruppen-ID eintragen. Automatisches Einfrieren und Telegram-Hinweise sind zwei getrennte Schalter.

### F: Worin unterscheiden sich Ein-zu-viele und Mehr-zu-mehr?

**A:** Im Ein-zu-viele-Modus überwacht ein Signatur-Wallet alle gewählten Token; im Mehr-zu-mehr-Modus gehört das 1. Wallet zum 1. Token, und die Zahl der angehakten Wallets darf die Zahl der gewählten Token nicht übersteigen.

### F: Kann ich im Mehr-zu-mehr-Modus mehr Wallets anhaken als Token?

**A:** Nein. Die Zahl der angehakten Wallets folgt der Zahl der gewählten Token; entfernst du Token, werden überzählige Wallets automatisch abgehakt.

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
