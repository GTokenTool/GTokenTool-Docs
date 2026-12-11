---
description: Token direkt in vorgegebene Wallet-Adressen kaufen, ohne Umweg über ein Finanzierungswallet.
---

# Gezielter Kauf

Der gezielte Kauf kauft Token direkt in die von dir eingetragenen Wallet-Adressen, eine pro Zeile; der Token landet nicht zuerst im Finanzierungswallet. Bezahlt wird mit SOL, USDC oder USDT, den Handelsplatz wählst du selbst. Pro Kauf fallen 0,001 SOL Servicegebühr an, die in der jeweiligen Kauftransaktion steckt. Nachdem jede Adresse einmal versucht wurde, stoppt der Lauf automatisch.

## Vorbereitung

1. Ein Rechner oder Handy mit Solana-Wallet ([Phantom-Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Die Adresse des Tokens, der gekauft werden soll, und die Empfängeradressen (eine pro Zeile).
3. Ein Finanzierungswallet. Auf dieser Seite wird es unter „Finanzierungswallet“ per „Privater Schlüssel“ importiert; einen Button „Lokal importieren“ gibt es nicht. Gib deinen privaten Schlüssel niemandem weiter und zeige ihn nicht in Chats oder Screenshots. Diese Anleitung zeigt keine ausgefüllten Schlüsselfelder.
4. Im Finanzierungswallet genug Zahlungsmittel (beim Öffnen der Seite SOL, alternativ USDC oder USDT) und genug SOL für die 0,001 SOL Servicegebühr, die Netzwerkgebühr und die Miete, falls für eine Empfängeradresse noch ein Token-Konto angelegt werden muss.
5. Die alte Adresse `https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress` leitet auf den aktuellen Einstieg um.

## Schritte

### 1. Seite öffnen und Netzwerk prüfen

Öffne die Seite: [https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress](https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress)

Klicke oben rechts auf **Connect** und prüfe Netzwerk **Solana Mainnet** und Sprache Deutsch. Die Screenshots hier zeigen den leeren Zustand ohne verbundenes Wallet.

<figure><img src="../../.gitbook/assets/en-solal-tb-enter.png" alt="Seite Gezielter Kauf, oben rechts Connect und Solana Mainnet"><figcaption><p>Seite öffnen, Wallet verbinden und Netzwerk Solana Mainnet prüfen</p></figcaption></figure>

### 2. „Zu kaufender Token“, Zahlungs-Token und DEX wählen

Trage unter „01 Zu kaufender Token“ die Token-Adresse ein; der Platzhalter lautet „Token-Adresse eingeben“.

Als Zahlungs-Token stehen zur Wahl: SOL (nativ, beim Öffnen Standard), USDC (Stablecoin), USDT (Stablecoin).

Die „DEX-Auswahl“ steht beim Öffnen auf Raydium CLMM. Das Dropdown hat 10 Einträge, in dieser Reihenfolge: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump (offizielle Seite), PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca. Im Seitentext kann auch Pump.fun oder Boop.fun stehen – maßgeblich sind die Menülabels. Nach der Auswahl zeigt „Aktueller Handelspfad“ den Weg vom Zahlungs-Token zum „Ziel-Token“ samt Abzeichen des Handelsplatzes.

Der Seitentext hält fest: Die Slippage ist fest auf 10 % (1000 bps) gesetzt. Ein Eingabefeld dafür gibt es auf dieser Seite nicht.

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-top.png" alt="Zahlungs-Token und DEX-Auswahl, erste Hälfte des Dropdowns"><figcaption><p>Zahlungs-Token standardmäßig SOL; DEX-Auswahl standardmäßig Raydium CLMM. Erste Hälfte: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump (offizielle Seite)</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-bottom.png" alt="Zweite Hälfte des DEX-Dropdowns"><figcaption><p>Zweite Hälfte: PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca</p></figcaption></figure>

### 3. Finanzierungswallet importieren

Unter „02 Finanzierungswallet“ heißt das Feld „Privater Schlüssel“; im leeren Zustand steht das Abzeichen „Noch nicht importiert“, der Platzhalter lautet „Privaten Schlüssel im Base58-Format eingeben“. „Wallet lesen“ rechts ist ohne Import nicht verfügbar. Nach dem Import siehst du Wallet-Adresse, SOL-Bestand und TOKEN-Bestand.

Trage den privaten Schlüssel nur auf der offiziellen Seite ein und gib ihn niemandem weiter. Die Screenshots hier bleiben im nicht importierten Zustand und zeigen keine ausgefüllten Schlüsselfelder.

Alle Kosten trägt das Finanzierungswallet: die 0,001 SOL Servicegebühr pro Kauf, die Netzwerkgebühr und die Miete, falls für eine Empfängeradresse noch ein Token-Konto fehlt.

<figure><img src="../../.gitbook/assets/en-solal-tb-funding-wallet.png" alt="Finanzierungswallet: Privater Schlüssel, noch nicht importiert, Wallet lesen"><figcaption><p>Das Finanzierungswallet wird per „Privater Schlüssel“ importiert. Ohne Import steht „Noch nicht importiert“, „Wallet lesen“ ist nicht verfügbar</p></figcaption></figure>

### 4. Empfängeradressen eintragen

Trage unter „03 Kaufparameter“ im Feld „Wallet-Adressen für den Token-Kauf“ die Empfängeradressen ein; der Platzhalter lautet „Eine Wallet-Adresse pro Zeile“. Darunter steht „Eine Wallet-Adresse pro Zeile · Anzahl nach dem Entdoppeln“, im leeren Zustand 0.

<figure><img src="../../.gitbook/assets/en-solal-tb-receivers.png" alt="Wallet-Adressen für den Token-Kauf, leerer Zustand"><figcaption><p>Eine Empfängeradresse pro Zeile; die Zahl nach dem Entdoppeln steht darunter</p></figcaption></figure>

### 5. Kaufbetrag festlegen

Standardmäßig ist „Kaufbetrag · zufällig“ aus, und das Feld „Kaufbetrag“ steht auf 0,00001 SOL (fester Wert). Passe den Betrag an deinen Bedarf an und übernimm den Standardwert nur, wenn du wirklich so wenig kaufen willst.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-default.png" alt="Standardmäßig fester Kaufbetrag 0,00001 SOL"><figcaption><p>„Kaufbetrag · zufällig“ ist standardmäßig aus, „Kaufbetrag“ steht auf 0,00001 SOL</p></figcaption></figure>

Für zufällige Beträge schaltest du „Kaufbetrag · zufällig“ ein und trägst „Minimum“ und „Maximum“ ein. Laut Seitentext wird der Betrag nur einmal gezogen: In diesem Durchlauf nutzt jede Adresse dieselbe Zahl. Wer genaue Mengen braucht, nimmt den festen Betrag.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-random.png" alt="Minimum und Maximum nach dem Einschalten von Kaufbetrag · zufällig"><figcaption><p>Nach dem Einschalten von „Kaufbetrag · zufällig“ Minimum und Maximum eintragen</p></figcaption></figure>

### 6. Auf „Start“ klicken und das Ausführungslog ansehen

Unter „04 Ausführungsparameter“ steht im Ruhezustand der Button „Start“, rechts daneben „Gebühr 0,001 SOL“. Die Spalten des „Ausführungslogs“ sind #, Zeit, Wallet-Adresse, HASH. Im leeren Zustand steht: „Jede Ausführung erscheint hier mit Wallet, Zeit und Transaktionshash.“

Nach „Start“ werden die Adressen der Reihe nach gekauft. Nach der letzten Adresse stoppt der Lauf automatisch; laut Seitentext lässt er sich auch vorher stoppen. Schlägt eine Zeile fehl, steht das im Log, und es geht mit der nächsten Adresse weiter. Lass die Seite bis zum Ende offen. Screenshots von Ergebnissen gibt es hier nicht.

<figure><img src="../../.gitbook/assets/en-solal-tb-execution.png" alt="Ausführungsparameter: Start, Gebühr 0,001 SOL, leeres Ausführungslog"><figcaption><p>„Start“ klicken. Gebühr 0,001 SOL, das Ausführungslog zeigt im leeren Zustand den Hinweistext</p></figcaption></figure>

## Ergebnis und Hinweise

* Die Token gehen direkt an die von dir gelisteten Empfängeradressen und laufen nicht erst durch das Finanzierungswallet.
* Pro Kauf fallen 0,001 SOL Servicegebühr an, enthalten in der jeweiligen Kauftransaktion; dazu kommt die Solana-Netzwerkgebühr. Fehlt für eine Empfängeradresse noch ein Token-Konto, zahlt das Finanzierungswallet auch die Miete dafür.
* Die Slippage ist fest auf 10 % (1000 bps) gesetzt und auf dieser Seite nicht änderbar.
* Gib den privaten Schlüssel des Finanzierungswallets niemandem weiter und zeige ihn nicht in Screenshots.
* Während des Laufs muss die Seite offen bleiben. Jede Transaktion geht echt on-chain.

## FAQ

### F: Was kostet der gezielte Kauf?

**A:** 0,001 SOL Servicegebühr pro Kauf, enthalten in der jeweiligen Kauftransaktion. Dazu kommt die Solana-Netzwerkgebühr; fehlt für eine Empfängeradresse noch ein Token-Konto, zahlt das Finanzierungswallet die Miete.

### F: Womit kann ich bezahlen, und welche DEX werden unterstützt?

**A:** Zahlungs-Token sind SOL, USDC oder USDT, beim Öffnen der Seite SOL. Die Menülabels der DEX-Auswahl sind: Raydium AMM, Raydium CPMM, Raydium CLMM (Standard), Bonk, Pump (offizielle Seite), PumpFun Swap, BoopFun, Moonit, Meteora (Believe) und Orca. Die Slippage ist fest auf 10 % gesetzt.

### F: Gibt es einen Button „Lokal importieren“?

**A:** Nein. Im Bereich Finanzierungswallet siehst du „Privater Schlüssel“, das Abzeichen „Noch nicht importiert“, den Platzhalter „Privaten Schlüssel im Base58-Format eingeben“ und „Wallet lesen“, das ohne Import nicht verfügbar ist.

### F: Bekommt bei zufälligem Betrag jede Adresse einen anderen Betrag?

**A:** Nein. Die Spanne wird vor dem ersten Kauf nur einmal gezogen; in diesem Durchlauf nutzt jede Adresse diesen Wert. Für genaue Mengen nimm den festen Betrag.

### F: Was passiert, wenn eine Adresse fehlschlägt?

**A:** Die Zeile wird im Log als fehlgeschlagen markiert, danach geht es mit der nächsten Adresse weiter. Der Durchlauf endet erst nach der letzten Adresse oder wenn du ihn stoppst.

### F: Wird der private Schlüssel des Finanzierungswallets hochgeladen?

**A:** Trage ihn nur auf der offiziellen Seite ein. Gib ihn niemandem weiter. Diese Anleitung zeigt keine ausgefüllten Schlüsselfelder.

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
