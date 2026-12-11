---
description: "Copy-Trading: beobachtet die V2/V3-Pools eines Tokens und kopiert On-Chain-Käufe und -Verkäufe automatisch nach Whitelist, Betragsbereich, Ratio und Richtung."
---

# Copy-Trading

Copy-Trading beobachtet nicht das Konto eines KOLs, sondern **alle V2/V3-Pools eines Tokens** über die Börsen hinweg (PancakeSwap, Uniswap und ihre Deployments auf den einzelnen Chains). Taucht im Pool ein Kauf oder Verkauf auf, der zu den Regeln passt, wird er anteilig nachgezogen – oder genau umgekehrt: andere kaufen, du verkaufst; andere verkaufen, du kaufst.

Die vier Stellschrauben: Die Whitelist legt fest, **wem** du folgst, der Betragsbereich, **ab welcher Ordergröße** du folgst, die Ratio, **wie viel** du mitziehst, und die Richtung, ob du Käufe oder Verkäufe kopierst. Passt eine Order, geht die Transaktion direkt raus, ohne zweite Bestätigung – deshalb sind die Standardwerte konservativ. Erst klein testen, dann hochskalieren.

Die Ausführungs-Wallets sind dieselben, die du im [Market-Cap-Bot](market-cap-robot.md) importiert hast – kein zweiter Bestand. Copy-Trading ist eine eigene Seite; der Wechsel auf andere Seiten der Plattform stoppt es nicht.

## Vorbereitung

1. Eine Browser-Wallet, das Netzwerk auf eine unterstützte Chain gestellt. Aktuell: BNB Chain, BSC-Testnet, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, Arc; andere Chains melden direkt „Copy-Trading wird für diese Chain noch nicht unterstützt“. Installation: [MetaMask installieren](../fu-zhu-xin-xi/metamask-installation.md).
2. Ausführungs-Wallets: im Wallet-Panel des [Market-Cap-Bots](market-cap-robot.md) oder auf dieser Seite unter „Wallets verwalten“ erzeugen bzw. importieren. Jedes Wallet braucht drei Beträge: den Copy-Betrag, 5 % Servicegebühr und mindestens 0,001 native Währung als Gas-Reserve.
3. Der Token hat einen Pool: auf einer V2- oder V3-Börse wie PancakeSwap oder Uniswap. Nach Eingabe der Vertragsadresse sucht die Seite die Pools selbst, du musst keine Pooladresse heraussuchen.
4. Gebühren: **5 %** des Handelsvolumens pro Transaktion, in der Kurswährung (bei einem Pool mit nativer Währung also BNB, bei USDT-Basis USDT); bei Käufen aus der Wallet, bei Verkäufen aus dem Erlös. Keine chainabhängige Fixgebühr, auch ohne Mitgliedschaft nutzbar.

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne [Copy-Trading](https://www.gtokentool.com/bot/follow?chainId=56), prüfe im Menü oben, dass BNB Chain gewählt ist, und klick rechts oben auf „Wallet verbinden“, dann **Injected**. Erst danach siehst du die Ausführungs-Wallets und kannst senden.

<figure><img src="../.gitbook/assets/en-ct-01-connect-injected.png" alt=""><figcaption><p>Beim Verbinden Injected wählen</p></figcaption></figure>

### 2. DEX wählen, Token-Adresse eintragen, Fee-Tier wählen

Unter „Copy-Einstellungen“ zuerst die DEX wählen (auf der BNB Chain PancakeSwap V2/V3 und Uniswap V2/V3), dann die Vertragsadresse des Tokens einfügen. Danach sucht das Panel die Pools und zeigt in der Zusammenfassung Paar, Referenzpreis und die überwachten Pools.

Bei einer V3-DEX kommt die Wahl des Fee-Tiers dazu: PancakeSwap V3 bietet 0,01 % / 0,05 % / 0,25 % / 1 %, Uniswap V3 0,01 % / 0,05 % / 0,3 % / 1 %; Tiers ohne Pool auf dieser DEX sind ausgegraut. Die Preise unterscheiden sich je Tier – welchen du nimmst, entscheidest du. Bleibt „Kurswährung (Basis)“ leer, ist es ein Pool mit nativer Währung (BNB); alternativ etwa USDT wählen.

<figure><img src="../.gitbook/assets/en-ct-02-dex-token-pool.png" alt=""><figcaption><p>DEX wählen, Token-Adresse einfügen – das Panel findet Paar und überwachte Pools</p></figcaption></figure>

### 3. Whitelist, Betragsbereich und Richtung

**Whitelist**: eine Adresse pro Zeile; nur deren Trades werden kopiert. Bleibt sie leer, zählt jeder Trade des ganzen Pools (die Seite warnt in Rot). **Ausgeschlossene Adressen** werden nicht kopiert; die Ausführungs-Wallets kommen automatisch dazu, damit du nicht dir selbst folgst.

**Ordergröße beobachten**: in Kurswährung (bei nativer Währung also BNB). Liegt die Quell-Order unter der Untergrenze oder über der Obergrenze, wird nicht kopiert; Obergrenze leer heißt unbegrenzt. **Copy-Ratio** ist der Prozentsatz der Quellmenge, Bereich 1–500: Beim Kauf richtet sie sich nach dem BNB-Betrag der Quell-Order – kauft die Quelle für 1 BNB und die Ratio ist 100 %, kaufst du für 1 BNB; bei 10 % für 0,1 BNB. Beim Verkauf zählt die verkaufte Token-Menge. **Slippage-Schutz** bestimmt die Mindestmenge dieser Transaktion, Standard 10 %.

Zum Schluss die Richtung: Bei Kauforders „mitkaufen“ oder „gegen verkaufen“, bei Verkaufsorders „mitverkaufen“ oder „gegen kaufen“; du kannst auch nur einen der beiden Schalter aktivieren. Wichtig ist, was darunter steht: Passt eine Order, geht die Transaktion direkt raus, ohne zweite Bestätigung, und pro Transaktion fallen 5 % des Handelsvolumens als Servicegebühr an.

<figure><img src="../.gitbook/assets/en-ct-03-rules-whitelist-ratio.png" alt=""><figcaption><p>Whitelist, Betragsbereich, Ratio, Slippage und Handelsrichtung</p></figcaption></figure>

### 4. Ausführungs-Wallets vorbereiten

Die Karte „Ausführungs-Wallets“ aufklappen: Das ist derselbe Wallet-Pool wie im Market-Cap-Bot, die Tabelle zeigt Adresse / Guthaben in nativer Währung / Token-Guthaben / Copy-Reihenfolge. Copy-Trading nutzt die Wallets der Reihe nach im Wechsel; jedes Wallet muss „diesen Betrag + 5 % Servicegebühr“ abdecken und noch etwas native Währung für Gas behalten.

Reichen die Wallets nicht oder soll es ein anderer Satz sein, rechts in der Karte auf „Wallets verwalten“ klicken – dort importierst du Schlüssel oder erzeugst neue Wallets. Während eines Laufs lässt sich der Wallet-Pool nicht ändern, dafür erst stoppen.

<figure><img src="../.gitbook/assets/en-ct-04-execution-wallets.png" alt=""><figcaption><p>Ausführungs-Wallets: Adresse, Guthaben und Copy-Reihenfolge</p></figcaption></figure>

### 5. Copy-Trading starten

Auf „Copy-Trading starten“ klicken, dann läuft die Überwachung. Während des Laufs erscheint oben im Panel die rote Leiste „Copy-Trading läuft“ mit den Zählern Scannen / Treffer / Ausführen / Übersprungen; die Einstellungen sind dann gesperrt, zum Ändern erst „Copy-Trading stoppen“. Der Wechsel auf andere Seiten der Plattform stoppt es nicht, Schließen oder Neuladen und ein Chain-Wechsel schon.

<figure><img src="../.gitbook/assets/en-ct-05-start-run.png" alt=""><figcaption><p>Auf „Copy-Trading starten“ klicken und die Pool-Trades beobachten</p></figcaption></figure>

## Ergebnis und Hinweise

Nach dem Start schreibt das Log Zeile für Zeile: das überwachte Paar und die Zahl der Pools, die tatsächlich aktiven Einstellungen und für jede Order, ob kopiert oder übersprungen wurde – und warum.

<figure><img src="../.gitbook/assets/en-ct-06-running-log.png" alt=""><figcaption><p>Lauf-Log: überwachte Pools, aktive Einstellungen und herausgefilterte Trades</p></figcaption></figure>

* Der Hash mit „Quell-Order“ ist der fremde Trade, der ausgelöst hat; der mit „Transaktion“ ist deine eigene. Beide öffnen direkt den Block-Explorer.
* Übersprünge stehen in zwei Formen: Filter wie „nicht in der Whitelist“, „ausgeschlossene Adresse“ oder „Richtung nicht aktiv“ werden zu einer Zeile „letzte Minute gefiltert“ mit Anzahl zusammengefasst; Betrag außerhalb des Bereichs, zu wenig Wallet-Guthaben oder zu knappe Gas-Reserve erscheinen sofort als einzelner Übersprung. „Übersprungene ausblenden“ blendet diese Zeilen aus.
* Die 5 % Servicegebühr sind nur ein Kostenposten; dazu kommen Poolgebühr (V2 rund 0,25 %–0,3 %, V3 je Tier), Slippage und Gas. Copy-Trading übernimmt fremde Trades nach Regeln – es garantiert nicht, dass du damit verdienst.
* Bleibt die Whitelist leer, löst jeder Kauf im Pool aus, der im Betragsbereich liegt; besser ein, zwei Adressen eintragen, die Ratio auf etwa 10 % setzen und erst klein einen Trade durchziehen, dann hochskalieren.
* Umgekehrtes Copy-Trading ist echtes Geld: andere kaufen, du verkaufst – in einem einseitigen Aufwärtstrend ist das Short gegen den Trend. Erst mit kleinen Beträgen testen.
* Ein Chain-Wechsel in der Kopfleiste stoppt das Copy-Trading sofort (es beobachtet die Pools der alten Chain); nach Wechsel von Token oder Fee-Tier die „überwachten Pools“ in der Zusammenfassung neu prüfen.
* Die Schlüssel der Ausführungs-Wallets signieren nur im lokalen Browser; Copy-Trading selbst speichert und überträgt keine Schlüssel. Der Wallet-Pool ist derselbe wie im Market-Cap-Bot.

## FAQ

### F: Braucht Copy-Trading private Schlüssel?

**A:** Die Ausführungs-Wallets werden im Panel des Market-Cap-Bots erzeugt oder importiert, signiert wird im lokalen Browser; Copy-Trading selbst speichert und überträgt keine Schlüssel.

### F: Welche Chains werden unterstützt?

**A:** BNB Chain, BSC-Testnet, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, Arc. Andere Chains melden nach dem Verbinden „Copy-Trading wird für diese Chain noch nicht unterstützt: für diese Chain sind keine V2/V3-Börsen zum Kopieren konfiguriert“.

### F: Darf die Whitelist leer bleiben?

**A:** Ja, dann folgst du aber dem ganzen Pool – jeder Kauf im Betragsbereich löst aus. Willst du nur bestimmten Leuten folgen, eine Adresse pro Zeile eintragen.

### F: Warum wurden manche Trades nicht mitgezogen?

**A:** Betragsbereich, Whitelist, ausgeschlossene Adressen und Richtung filtern schon einen Teil weg; auch danach kann ein Trade an zu wenig Guthaben, knapper Gas-Reserve oder Node-Verzögerung scheitern. Das Log nennt den Grund, Sammelgründe werden gezählt.

### F: Wie wird die Servicegebühr berechnet?

**A:** 5 % des Handelsvolumens pro Transaktion, in der Kurswährung. Beispiel: Pool mit nativer Währung, Ratio 100 %, du ziehst einen Kauf über 1 BNB mit – das kostet 1 BNB plus 0,05 BNB Servicegebühr (Gas extra); bei Verkäufen gehen 5 % vom Erlös ab.

### F: Wie hängt das mit dem Market-Cap-Bot zusammen?

**A:** Beide nutzen denselben Satz Ausführungs-Wallets und dieselbe Node-Liste; Copy-Trading ist aber eine eigene Seite (/bot/follow) und reagiert auf echte Pool-Trades, statt in Intervallen Volumen zu erzeugen. Ein Chain-Wechsel stoppt es.

### F: Was ist umgekehrtes Copy-Trading?

**A:** Die Richtung umdrehen: Die Quell-Order kauft, du verkaufst – und umgekehrt. Praktisch für Absicherung oder Rebound-Setups, aber es sind echte Orders mit echten Verlusten; erst klein testen.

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
