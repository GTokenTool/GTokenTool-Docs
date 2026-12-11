---
description: SPL-Token auf Solana per Klick erstellen – ohne Code, auf Wunsch mit Vanity-Adresse.
---

# Token auf Solana in einem Klick erstellen (mit Vanity-Adresse)

GTokenTool macht aus dem Anlegen eines SPL-Tokens ein Formular: Name, Symbol, Dezimalstellen und Angebot eintragen, Logo hochladen, bestätigen – der Token ist auf Solana live, ganz ohne Code. Das Tool generiert auf Wunsch außerdem eine Vanity-Adresse für den Token, und du entscheidest beim Erstellen, ob du Update-, Freeze- und Mint-Rechte aufgibst.

Diese Anleitung beschreibt den Standard-SPL-Token. Token mit Transfergebühr findest du unter [Token-2022 mit Transfergebühr erstellen](token-2022-creation.md).

## Videotutorial

{% embed url="https://youtu.be/mn9crkzC3vs?si=t8B6hd5b8YZ32Qix" %}

## Vorbereitung

1. Ein Solana-Wallet ([Phantom-Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Die Servicegebühr der Plattform beträgt 0,05 SOL. Mit Kontenmiete, Netzwerkgebühr und Kleinigkeiten obendrauf brauchst du im Wallet mehr als 0,05 SOL, meist rund 0,07 SOL oder mehr. Maßgeblich ist, was die Seite vor dem Absenden anzeigt.
3. VPN oder Beschleuniger bereithalten, damit die Verbindung stabil bleibt.
4. Logo und Token-Daten (Name, Symbol, Angebot, Beschreibung, Social Links).
5. Auf dem Handy mit Phantom oder OKX Web3 Wallet arbeiten, nicht mit TP Wallet: Damit lässt sich kein Logo hochladen.

## Schritte

### 1. Phantom-Wallet verbinden

Öffne die Token-Erstellungsseite: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Klicke auf „Wallet verbinden“, bestätige die Verbindung im Wallet und wähle als Netzwerk **Main** (Mainnet). Nach dem Verbinden steht deine Wallet-Adresse oben rechts. Der Screenshot zeigt das Testnet – für echte Token bitte **Main** wählen.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Wallet verbinden</p></figcaption></figure>

### 2. Modus wählen, Token-Daten eintragen, Logo hochladen

Wähle unter „Token-Modus“ zuerst den Modus (hier „Standard-Token“, weil ein Standard-SPL-Token entsteht) und fülle dann die Token-Daten aus:

<figure><img src="../../.gitbook/assets/en-soltokb-spl-details.png" alt=""><figcaption><p>Token-Daten eintragen</p></figcaption></figure>

**Token-Name**: der vollständige Name (z. B. GTokenTool); Englisch, Chinesisch oder gemischt, maximal 32 Zeichen.

**Symbol**: das Kürzel des Tokens (z. B. GTT); Englisch, Chinesisch oder gemischt, maximal 10 Zeichen.

**Dezimalstellen**: legen fest, bis zu welcher kleinsten Einheit sich der Token teilen lässt. Bei SPL sind maximal 9 möglich; üblich sind 6 (Utility-Token) und 9 (hochpräzise Anwendungen), 0 wird meist für NFTs genommen. Orientierung bietet die Tabelle:

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>Referenzwerte für die Dezimalstellen</p></figcaption></figure>

**Gesamtangebot**: die gesamte Ausgabemenge. Die Obergrenze hängt an den Dezimalstellen: bei 9 höchstens 10 Milliarden, bei 8 höchstens 100 Milliarden, und so weiter.

**Beschreibung (optional)**: eine kurze Vorstellung des Tokens.

**Logo**: das Token-Bild, das im Wallet und anderswo erscheint; die Datei darf höchstens 2 MB groß sein.

### 3. Kontaktdaten hinzufügen (optional)

Wenn du Social Links des Projekts zeigen willst, schalte „`Kontaktdaten hinzufügen`“ ein und fülle nur die Felder aus, die du brauchst – der Rest kann leer bleiben.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Kontaktdaten hinzufügen</p></figcaption></figure>

**Website**: Link zur Projektseite.

**Telegram**: Telegram-Link.

**Twitter**: Twitter-(X-)Link.

**Discord**: Discord-Link.

### 4. Erweiterte Optionen (optional)

**Vanity-Contract**: Wenn dir das Aussehen der Contract-Adresse wichtig ist, generiere zuerst mit der Vanity-Funktion eine Adresse und erstelle den Token damit.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Vanity-Contract generieren</p></figcaption></figure>

**Berechtigungen**: Hier legst du fest, ob du beim Erstellen auf Update-, Freeze- und Mint-Recht verzichtest und ob der Token an eine andere Adresse geprägt wird.

* **Update-Recht aufgeben**: Danach lassen sich die Metadaten (Name, Symbol, Logo) nicht mehr ändern.
* **Freeze-Recht aufgeben**: Danach kannst du Token in Holder-Wallets nicht mehr einfrieren.
* **Mint-Recht aufgeben**: Danach können keine neuen Token mehr geprägt werden, das Gesamtangebot ist fix. Der Verzicht auf das Mint-Recht wirkt auf Investoren meist beruhigend.
* **An eine feste Adresse prägen**: Der Token geht an die von dir eingetragene Adresse statt an das Wallet, mit dem du erstellst.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Erweiterte Einstellungen</p></figcaption></figure>

{% hint style="warning" %}
Ein aufgegebenes Recht lässt sich nicht zurückholen. Wenn du später Liquidität auf Raydium hinzufügen willst, musst du Freeze- und Mint-Recht aufgeben; beim Update-Recht entscheidest du selbst – nach dem Verzicht sind die Metadaten aber endgültig fix.
{% endhint %}

### 5. Auf „Confirm“ klicken und den Token erstellen

Prüfe alle Angaben und klicke auf `Confirm`. Das Wallet fragt die Transaktion ab; bestätige dort mit `Confirm` und bezahle die Gebühr – damit ist der Token angelegt.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-deploy.png" alt=""><figcaption><p>Bestätigung im Wallet</p></figcaption></figure>

### 6. Token-Daten prüfen

Nach dem Erstellen erscheint ein Fenster mit der Token-Adresse – kopiere sie und bewahre sie auf. Du kannst die Adresse auch im Solana-Explorer [https://solscan.io](https://solscan.io) suchen und dort die Token-Daten ansehen.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>Token-Daten im Block-Explorer</p></figcaption></figure>

## Ergebnis und Hinweise

* Erscheint die Token-Adresse im Fenster und findest du den Token auf Solscan, ist er angelegt. Danach kannst du bei Bedarf einen Liquiditätspool anlegen, damit der Token handelbar wird.
* Dass das Wallet vorübergehend „unbekannter Token“ oder kein Logo zeigt, ist normal – meist hinkt die Wallet-Aktualisierung hinterher. Details dazu in den FAQ unten.
* Aufgegebene Update-, Freeze- und Mint-Rechte lassen sich nicht wiederherstellen. Wenn du später noch prägen willst, behalte das Mint-Recht beim Erstellen.

## FAQ

### F: Muss der Contract für einen Solana-Token Open Source sein?

**A:** Nein. Ein Token auf Solana ist ein Konto, das von dem offiziellen, bereits veröffentlichten Programm angelegt wird – alle SPL-Token nutzen dasselbe Programm.

### F: Warum zeigt das Wallet nach dem Erstellen einen unbekannten Token oder kein Logo?

**A:** Phantom aktualisiert Token-Infos mit Verzögerung; Logo und Name erscheinen erst nach einer Weile. Suche die Token-Adresse solange im Solana-Explorer.

### F: Wann sollte ich Rechte aufgeben?

**A:** Token, die Liquidität auf Raydium bekommen sollen, brauchen den Verzicht auf Freeze- und Mint-Recht. Beim Update-Recht entscheidest du selbst – nach dem Verzicht sind die Metadaten fix.

### F: Kostet der Logo-Upload etwas?

**A:** Nein. Die Plattform speichert auf IPFS, der Upload ist kostenlos.

### F: Das Logo meines Tokens wird nicht angezeigt – was nun?

**A:** Vermutlich erfüllt der Token die Anzeigekriterien des Wallets nicht. Damit Nutzer das Logo sehen, muss der Token auf CoinGecko oder Birdeye.so gelistet sein. Phantom zeigt aus Effizienz- und Ressourcengründen nicht bei jedem Token ein Logo – besonders bei neuen Token sowie bei Token mit niedrigem TVL oder kleiner Marktkapitalisierung.

### F: Was ist das Token-Symbol?

**A:** Das Kürzel des Tokens, meist wenige Großbuchstaben wie SOL oder USDC. Im Formular entspricht es dem Feld „Symbol“.

### F: Was sind die Dezimalstellen und was trage ich ein?

**A:** Sie legen fest, bis zu welcher kleinsten Einheit sich der Token teilen lässt. Bei SPL sind maximal 9 möglich; üblich sind 6 (Utility-Token) und 9 (hochpräzise Anwendungen), 0 wird meist für NFTs genommen.

### F: Warum das Recht auf Änderung der Metadaten aufgeben?

**A:** Danach lassen sich die Grundeigenschaften des Tokens (Name, Symbol, Bild) nicht mehr ändern. Das schafft Transparenz und zeigt, dass das Team die Token-Infos nicht mehr anfasst.

### F: Was bedeutet es, das Freeze-Recht aufzugeben?

**A:** Danach kann der Ersteller keine Token von Holdern mehr einfrieren oder auftauen, was das Vertrauen der Nutzer erhöht.

### F: Was bedeutet es, das Mint-Recht aufzugeben?

**A:** Danach kann nach abgeschlossener Ausgabe nicht mehr nachgeprägt werden; das Angebot ist fix, was Inflation ausschließt.

### F: Wie sicher ist der Token, den ich erstelle?

**A:** Das Token-Tool von GTokenTool folgt den üblichen Sicherheitspraktiken des Solana-Netzwerks. Entscheidend für die Sicherheit ist, dass du deinen privaten Schlüssel schützt und ihn keinem unseriösen Dritten gibst.

### F: Wie lange dauert das Erstellen?

**A:** Meist nur wenige Minuten. Nach dem Absenden aller Angaben und der Zahlung ist der Token auf Solana fast sofort aktiv.

### F: Kann ich später weitere SPL-Token prägen?

**A:** Ja, solange du das Mint-Recht beim Erstellen behalten hast. Hast du darauf verzichtet, ist kein Nachprägen mehr möglich.

### F: Was tun, wenn das Gas nicht reicht?

**A:** Die Servicegebühr der Plattform beträgt 0,05 SOL. Für Token und zugehörige Konten kommen Kontenmiete und Netzwerkgebühr hinzu, zusammen etwa 0,13 SOL. Achte auf ein ausreichendes Guthaben. Das ist kein fixer Gesamtpreis; maßgeblich ist die Anzeige vor dem Absenden.

### F: Der Token lässt sich nicht überweisen – woran liegt das?

**A:** Der Empfänger braucht zuerst ein zugehöriges Token-Konto (lässt sich mit `spl-token create-account` anlegen).

### F: Ich habe versehentlich ein Recht aufgegeben – was jetzt?

**A:** Ein aufgegebenes Recht lässt sich nicht zurückholen. Wenn du etwa das Mint-Recht (mint authority) versehentlich verbrennst, kannst du nie wieder nachprägen. Plane die Schritte deshalb vorher.

### F: Wie bekomme ich Icon und Infos auf Plattformen wie CoinMarketCap?

**A:** Dafür musst du die Token-Metadaten über Metaplex hochladen.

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
