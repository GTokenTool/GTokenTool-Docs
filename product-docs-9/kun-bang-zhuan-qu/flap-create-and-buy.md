---
description: "Bei Flap einen Token erstellen und mit mehreren Wallets im selben Block erstkaufen – nur Innenpool oder direkt mit Außenpool, Standard- oder Steuer-Token, Vault und Vanity-Adresse."
---

# Flap: Token erstellen und im Bundle kaufen

Der **Flap-Innenpool von GTokenTool** bündelt „Flap-Token erstellen“ und „Innenpool-Kauf über mehrere Wallets“ in ein Paket; Erstellung und Käufe landen möglichst im selben Block. Die Seite bietet zwei Startarten:

* **Nur Innenpool bündeln**: Erstellung und Innenpool-Kauf im selben Block, ohne Wechsel in den Außenpool;
* **Erstellen und direkt in den Außenpool**: nach dem Auffüllen des Innenpools folgt der Erstkauf auf PancakeSwap (mindestens 3 Wallets nötig).

Der ganze Ablauf braucht **keine verbundene Browser-Wallet**: Zahlung und Erstellung laufen über die Wallets, die du auf der Seite importierst oder erzeugst; signiert wird nur lokal.

## Videotutorial

{% embed url="https://youtu.be/_ojrVjQIZ9g" %}

## Vorbereitung

1. Ein Rechner oder ein Handy.
2. Eine BSC-Wallet ([MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Mehrere **frische** Wallet-Adressen: Wallet 1 erstellt und zahlt; für „nur Innenpool“ mindestens 1, für den Außenpool mindestens 3 (1 Erstellung, 1 Innenpool, 1 Außenpool).
4. Wallet 1 braucht genug BNB: Servicegebühr + Erstellungsgebühr + Gas; die übrigen je etwa 0,001 BNB Gas.
5. Der Kaufbetrag je Wallet.

{% hint style="info" %}
Token-Namen, Adressen und Guthaben in den Screenshots dienen nur als Beispiel – ersetze sie durch deine eigenen Token und Wallets.
{% endhint %}

## Schritte

### 1. Flap-Innenpool öffnen und Startart wählen

Öffne `https://www.gtokentool.com/flap` und prüfe, dass oben rechts **BNB Chain** steht.

Unter „Startart“ wählst du:

* **Nur Innenpool bündeln**: nur Erstellung + Kauf im Innenpool, kein Wechsel nach außen;
* **Erstellen und direkt in den Außenpool**: nach dem Auffüllen des Innenpools folgt der Erstkauf auf PancakeSwap; mindestens 3 Wallets (1 Erstellung, 1 Innenpool, 1 Außenpool).

<figure><img src="../.gitbook/assets/en-bz-flap-page-top.png" alt=""><figcaption><p>Flap-Innenpool: zuerst Netzwerk prüfen, dann Startart wählen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-launch-mode.png" alt=""><figcaption><p>Startart: nur Innenpool bündeln / erstellen und direkt in den Außenpool</p></figcaption></figure>

### 2. Wallets vorbereiten

Klicke unter „Batch-Wallets“ auf „Wallet erzeugen“ oder „Wallet importieren“:

* **Wallet erzeugen**: Anzahl eingeben und „Erzeugen“ klicken; die Wallets werden verschlüsselt im lokalen Browser gespeichert. Exportiere die privaten Schlüssel sofort als Backup.
* **Wallet importieren**: jeden Schlüssel in eine eigene Zeile einfügen.

Wallet 1 erstellt und zahlt alle Servicegebühren; jedes Wallet behält etwa 0,001 BNB Gas. Weiter geht es mit „Weiter“.

<figure><img src="../.gitbook/assets/en-bz-flap-wallets-step.png" alt=""><figcaption><p>01 Wallets vorbereiten: erzeugen oder importieren, das erste erstellt und zahlt</p></figcaption></figure>

### 3. Token-Daten eintragen

Trage unter „Token-Informationen“ ein:

* **Logo / Media-URL**: Bild hochladen oder Link einfügen, JPG / PNG / GIF / SVG u. a., idealerweise unter 1 MB.
* **Token-Name / Token-Kürzel / Beschreibung**.
* **Pool-Währung**: standardmäßig BNB (native Währung); alternativ gängige Währungen oder Aktien-Token aus der Liste oder direkt eine Contract-Adresse.
* **Website / X / Telegram**: optional.

Danach wird „Weiter“ klickbar; fehlt ein Bild oder der Name, nennt der Assistent oben direkt, was fehlt.

<figure><img src="../.gitbook/assets/en-bz-flap-token-details.png" alt=""><figcaption><p>02 Token ausfüllen: Logo, Name, Kürzel, Beschreibung, Pool-Währung und Social-Links</p></figcaption></figure>

### 4. Steuer einstellen (optional)

Ohne Handelssteuer kannst du diesen Schritt überspringen. Brauchst du einen Token mit Steuer, aktiviere „Steuer aktivieren“ und trage ein:

* **Kaufsteuer / Verkaufssteuer**: 1 %–10 %;
* **Schutzfrist gegen „Farmen, Abziehen, Verkaufen“**: 0–365 Tage, 0 bedeutet aus;
* **Steuerverteilung**: Wallet-Anteil, Burn, Dividende, Liquidität – **die Summe muss genau 100 % ergeben**;
* **Empfänger-Wallet**: Pflicht, sobald der Wallet-Anteil nicht 0 ist;
* **Mindestbestand für Dividendenberechtigung**: Standard 10000 Stück;
* **Dividenden-Währung**: Spenden-Währung, dieser Token oder ein eigener Token.

Die Seite zeigt laufend „Summe aktuell x %“; weiter geht es nur bei 100 %.

<figure><img src="../.gitbook/assets/en-bz-flap-tax-allocation.png" alt=""><figcaption><p>Die vier Steueranteile müssen zusammen 100 % ergeben</p></figcaption></figure>

### 5. Vault aktivieren (optional)

Wenn du die Steuer nach Vault-Regeln konfigurieren willst, aktiviere unter „Mehr Einstellungen anzeigen“ den Punkt „Vault aktivieren“. Ein Vault setzt aktive Steuer und eine BNB-Pool-Währung voraus.

Reihenfolge: Vault-Factory wählen (oder Adresse einfügen) → „Vault-Parameter lesen“ → Felder nach Vault-Vorgabe füllen → weiter. Ohne Vault lässt du den Haken weg.

<figure><img src="../.gitbook/assets/en-bz-flap-vault.png" alt=""><figcaption><p>Der Vault ist optional und setzt aktive Steuer plus BNB-Pool-Währung voraus</p></figcaption></figure>

### 6. Käufe einstellen

Unter „Käufe einstellen“ teilt die Seite die Wallets in eine Innenpool- und eine Außenpool-Gruppe (bei „nur Innenpool bündeln“ gibt es nur die Innenpool-Gruppe):

* jedes beteiligte Wallet braucht einen **Kaufbetrag größer 0**;
* bei gleichen Beträgen helfen „Einheitlicher Kaufbetrag“ + „Auf alle anwenden“;
* für den vollen Betrag gibt es „Alle auf Max nach Guthaben“;
* Standard-Token haben ein **Bestandslimit pro Wallet (ca. 2 % des Angebots)**; willst du den Innenpool in einem Zug füllen, zeigt die Seite, wie viele Wallets noch fehlen, und kann sie automatisch erzeugen;
* Token mit Steuer haben kein Limit pro Wallet, die letzte Transaktion füllt den Innenpool.

Wallet 1 erstellt und zahlt alle Servicegebühren und kann gleichzeitig mitkaufen; die übrigen werden der Reihe nach auf Innen- und Außenpool verteilt.

<figure><img src="../.gitbook/assets/en-bz-flap-buy-settings.png" alt=""><figcaption><p>03 Käufe einstellen: Kaufbeträge Zeile für Zeile, die Seite summiert die Gebühren</p></figcaption></figure>

### 7. Prüfen und erstellen

Unter „Prüfen und erstellen“ klickst du zuerst auf **Konfiguration prüfen**:

* die Prüfung erzeugt die Vanity-Adresse für diese Erstellung (Steuer-Suffix 7777, Standard-Suffix 8888, das Tool gräbt sie automatisch);
* sie simuliert jede Transaktion des Pakets, **sendet aber nichts und kostet nichts**;
* erst danach wird „Erstellen bestätigen“ klickbar.

Nach **Erstellen bestätigen** signiert die Seite lokal und sendet: Plattform-Servicegebühr, Token-Erstellung und Käufe der Wallets gehen als Bundle raus. Bei Erfolg zeigt die Seite „x Transaktionen gesendet“ und die Contract-Adresse des Tokens.

<figure><img src="../.gitbook/assets/en-bz-flap-review-create.png" alt=""><figcaption><p>04 Prüfen und erstellen: erst Konfiguration prüfen, dann Erstellung bestätigen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-check-passed.png" alt=""><figcaption><p>Prüfung bestanden: nichts gesendet, nichts berechnet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-created.png" alt=""><figcaption><p>Erstellt: Token-Adresse und abgeschlossene Schritte</p></figcaption></figure>

## Ergebnis und Hinweise

* „Nur Innenpool bündeln“ macht nur Erstellung + Innenpool-Kauf; „Erstellen und direkt in den Außenpool“ hängt den Erstkauf auf PancakeSwap an und braucht mindestens 3 Wallets.
* Standard-Token haben etwa 2 % Bestandslimit pro Wallet – um den Innenpool zu füllen, brauchst du mehrere Wallets; Token mit Steuer haben dieses Limit nicht.
* Das Vanity-Suffix erzeugt das Tool automatisch: 7777 bei Steuer, 8888 bei Standard; „Konfiguration prüfen“ rechnet nur und simuliert, ohne zu senden oder zu berechnen.
* Servicegebühr ≤10 Wallets 0,03 BNB/Adresse, >10 Wallets 0,005 BNB/Adresse, von Wallet 1 bezahlt; Gas und Kaufbeträge der Wallets kommen separat.
* Der Schlüssel signiert nur lokal; frische Wallets nutzen und nach der Erstellung austauschen.

## FAQ

### F: Welche Startart nehme ich?

**A:** Nur Erstellung und Erstkauf im Innenpool → „Nur Innenpool bündeln“. Soll direkt nach dem Auffüllen ein Erstkauf auf PancakeSwap folgen → „Erstellen und direkt in den Außenpool“ mit mindestens 3 Wallets.

### F: Warum meldet der Standard-Token, dass Wallets fehlen?

**A:** Ein Wallet kann rund 2 % des Angebots halten. Um den Innenpool in einem Zug zu füllen, brauchst du genug Wallets; die Seite nennt die fehlende Anzahl und kann sie automatisch erzeugen. Token mit Steuer haben dieses Limit nicht.

### F: Was kostet die Funktion?

**A:** Gestaffelt: bis 10 Adressen **0,03 BNB/Adresse**, ab der elften alle zu **0,005 BNB/Adresse**, zentral von Wallet 1 bezahlt. Erstellungsgebühr, Kaufbeträge und Gas der Wallets kommen separat dazu.

### F: Kostet „Konfiguration prüfen“ etwas?

**A:** Nein. Die Prüfung berechnet nur die Vanity-Adresse und simuliert das Paket; gesendet und berechnet wird erst mit „Erstellen bestätigen“.

### F: Was ist eine Vanity-Adresse?

**A:** Flap verlangt ein festes Suffix in der Token-Adresse: 7777 bei Token mit Steuer, 8888 bei Standard-Token. Das Tool gräbt beim Prüfen automatisch den passenden Salt – du musst nichts tun.

### F: Muss ich den Vault aktivieren?

**A:** Nein. Der Vault ist eine erweiterte Option, um die Steuer nach den Regeln der gewählten Vault-Factory zu konfigurieren; er setzt aktive Steuer und eine BNB-Pool-Währung voraus. Für normale Ausgaben lässt du den Haken weg.

### F: Ist der private Schlüssel sicher?

**A:** Er signiert nur lokal im Browser und wird nicht an einen Server geschickt. Nutze eigene, frische Wallets und tausche sie nach der Erstellung aus.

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
