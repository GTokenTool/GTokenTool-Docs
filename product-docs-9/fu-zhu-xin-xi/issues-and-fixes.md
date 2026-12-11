---
---

# Häufige Fehler beheben

Hier sind die typischen Probleme nach Situation sortiert, jeweils mit schnellen Prüfschritten und praktikablen Lösungen. Bei akuten Fällen erst diese Seite durchgehen; wenn es dann noch hängt, in der [offiziellen Telegram-Gruppe](https://t.me/gtokentool) fragen.

{% hint style="warning" %}
Bevor du irgendwo „Reset“ oder „Remove“ anfasst: Stelle sicher, dass du ein korrektes Backup von Seed-Phrase bzw. privatem Schlüssel hast. Ein Fehlgriff kann Assets unwiederbringlich machen.
{% endhint %}

### 1. Wallet-Verbindung

**Symptom:** Die DApp verbindet die Wallet nicht / es kommt kein Freigabe-Popup.

**Prüfschritte:**

1. Prüfen, ob die Wallet entsperrt ist und im richtigen Browser (bzw. der richtigen App) läuft.
2. Prüfen, ob das richtige Netzwerk aktiv ist (Netzwerkauswahl oben in MetaMask).
3. Browser-Erweiterung oder App schließen und neu öffnen; hilft das nicht, den RPC wechseln (alternativer öffentlicher Node).
4. Bei Browser-Plugins: Seiten-Cache leeren und im Inkognito-Modus oder in einem anderen Browser versuchen.
5. Prüfen, ob Werbe- oder Datenschutz-Blocker Popups unterdrücken (deaktivieren und erneut versuchen).

### 2. Transaktion fehlgeschlagen / revert

**Symptom:** Die Transaktion wird aufgenommen, endet aber als fehlgeschlagen (reverted), mit Revert-Hinweis oder Fehlertext.

**Prüfschritte:**

1. Im Block-Explorer den genauen Fehlergrund der tx ansehen – oft enthält sie eine Revert-Meldung.
2. Eingaben prüfen: Zieladresse, Menge, Methodenname des Vertrags.
3. Bei ERC20-Überweisungen: prüfen, ob der Sender dem Vertrag genug Allowance (Approve) erteilt hat.
4. Bei Vertragsaufrufen die Vertragslogik prüfen (Whitelist, Mindestbestand, Pause-Schalter usw.). Den Entwickler fragen oder die öffentliche Doku des Vertrags lesen.
5. Bei fehlgeschlagenem Token-Deploy: Initialisierungsparameter und Constructor prüfen.

**Lösungsvorschläge:**

* Erst im Testnet reproduzieren (sehr empfohlen).
* Bei einem Allowance-Problem zuerst `approve` aufrufen, dann überweisen oder tauschen.
* Liegt es an der Vertragslogik, muss der Entwickler nachbessern – oder du handelst nach den Vorgaben des Vertrags.

### 3. Zu wenig Gas / Gas-Schätzung schlägt fehl

**Symptom:** Die Transaktion wird abgelehnt (insufficient funds), die Gas-Schätzung scheitert, oder sie bleibt pending.

**Prüfschritte:**

1. Prüfen, ob genug native Token im Konto liegen (Gas-Token der Chain, etwa ETH/BNB/OKB/XPL) – Token-Guthaben zählt nicht.
2. Bei Chains mit Gas-Vorstreckung oder Stablecoin-Zahlung prüfen, ob zusätzlich native Token als Mindestgebühr nötig sind.
3. Hängt die Transaktion zu lange, in der Wallet „Speed up“ (mit höherer Gebühr ersetzen) oder „Cancel“ nutzen (leere tx mit gleicher Nonce und höherem Gas).
4. Kann die Wallet das Gas nicht schätzen, den RPC wechseln (kurz auf Infura/Alchemy oder einen öffentlichen Node) und erneut senden.
5. Scheitert die Schätzung häufig, liegt es oft am RPC-Node oder an zu viel Rechenaufwand im Vertrag; dann einen bezahlten Node nutzen oder den Aufruf in kleineren Schritten machen.

### 4. Transaktion hängt im pending

**Symptom:** Die Transaktion bleibt dauerhaft pending – weder Fehler noch Bestätigung.

**Prüfschritte:**

1. Im Explorer das Gas Price der tx mit dem aktuellen Durchschnitt der Chain vergleichen.
2. Ist es zu niedrig, per Speed Up mit höherem Gas Price ersetzen; in fortgeschrittenen Wallets „Transaktion ersetzen“ (gleiche Nonce, höhere Gebühr).
3. Zum Abbrechen eine „Cancel“-Transaktion mit gleicher Nonce und höherer Gebühr ohne echte Aktion senden (Risiko beachten und vorher die Seed-Phrase sichern).
4. Bei Node-Problemen (nicht synchron) den Node wechseln und neu abfragen.

### 5. Token überwiesen, aber kein Guthaben sichtbar / Vertrag nicht verifiziert

**Symptom:** Die tx ist erfolgreich, aber die Wallet zeigt kein Token-Guthaben, oder der Vertrag ist im Explorer nicht verifiziert.

**Prüfschritte:**

1. Prüfen, ob du im richtigen Netzwerk nachsiehst – manchmal landet der Token auf einer anderen Chain.
2. Bei neuen Token in der Wallet manuell „Token hinzufügen“ (Vertragsadresse plus Token-Standard der Chain).
3. Nicht verifizierter Vertrag: Vertragsadresse im Explorer (Etherscan / BaseScan / BscScan / PlasmaScan) suchen; ist er nicht verifiziert, den Herausgeber fragen oder den Quellcode nach Explorer-Anleitung einreichen.
4. Steht die Vertragsadresse auf 0x…, die tx ist erfolgreich und das Log enthält ein Transfer, ist on-chain bereits übertragen – nur die Wallet zeigt die Metadaten des Tokens nicht.

**Lösungsvorschläge:**

* Token-Vertrag und Dezimalstellen (decimals) manuell hinzufügen.
* Dem Team ist zu empfehlen, den Quellcode zu veröffentlichen und zu verifizieren – das schafft Vertrauen.

### 6. Freigaben (approve) und Diebstahlrisiko

**Symptom:** Nach der Freigabe an einen Vertrag lässt sie sich nicht zurücknehmen, oder du sorgst dich um Diebstahl.

**Prüfschritte und Tipps:**

1. Mit Revoke.cash / Etherscan Token Approvals große oder ungenutzte Freigaben ansehen und widerrufen.
2. Unbekannten Verträgen keine unlimited-Freigabe geben; lieber den Minimalbetrag oder eine Einmal-Freigabe setzen.
3. Die Freigabeliste regelmäßig prüfen und riskante Freigaben widerrufen.

### 7. Wallet meldet „falsches Netzwerk“ oder falsche Chain-Parameter

**Symptom:** MetaMask meldet „mit dem falschen Netzwerk verbunden“, oder die Transaktion scheitert an einer falschen Chain ID.

**Prüfschritte:**

1. In den Netzwerkeinstellungen prüfen, ob RPC-URL und Chain ID zur Ziel-Chain passen.
2. Bei eigenem RPC prüfen, ob RPC, Chain ID und Symbol zusammenpassen.
3. Bei neuen Chains (etwa Plasma, X Layer) unbedingt prüfen, ob ein zusätzliches Gas-Token nötig ist (OKB, XPL usw.).

### 8. Hardware-Wallets (Ledger/Trezor)

**Symptom:** Die Signatur wartet endlos / das Gerät erkennt die Signaturanfrage nicht.

**Prüfschritte:**

1. Firmware und Verwaltungs-App (Ledger Live) auf dem neuesten Stand halten.
2. Beim Verbinden die offizielle Brücke nutzen (Ledger Live oder die passende Browser-Erweiterung).
3. Wird die Signatur abgelehnt, prüfen, ob das Gerät die Transaktionsdetails korrekt zeigt (Betrag, Empfänger, Chain).
4. Manche komplexen Vertragsaufrufe verlangen zusätzliche Daten am Gerät – genau lesen und bestätigen.

### 9. Schnelle Selbsthilfe (für Fortgeschrittene)

* RPC wechseln: In den Netzwerkeinstellungen einen stabilen Node (Infura/Alchemy/QuickNode) hinzufügen oder auswählen.
* MetaMask-Konto zurücksetzen (löscht nur die lokale Transaktionshistorie, keine Assets): „Settings → Advanced → Reset Account“. Vorher unbedingt die Seed-Phrase sichern.
* Nonce und Ersatztransaktion: aktuellen Nonce im Explorer nachsehen und eine neue Transaktion mit gleicher Nonce senden, die die alte überschreibt.

**Hinweis:** Bei GTokenTool stammen 90 % der Probleme aus der **Wallet-Konfiguration** oder dem **Netzwerk**.

{% hint style="success" %}
1. Seite neu laden und Netzwerk wechseln.
2. Wallet-Cache leeren (MetaMask: Settings > Advanced > Reset).
3. Den Status des Tx-Hash im Explorer prüfen.
{% endhint %}

### Fehlerübersicht und Lösungen auf einen Blick

|              Fehlermeldung              |          Ursache          |                      Lösung                      |
| :-------------------------------------: | :-----------------------: | :----------------------------------------------: |
|             **Out of Gas**              |     Gas Limit zu niedrig  | Gas Limit manuell auf 500k+ anheben. Bei GTokenTool sind die Standardwerte sicher. |
|        **Nonce Too Low/High**           |      Nonce-Konflikt       | Die Wallet wartet auf die vorige Bestätigung, oder du setzt die nächste Nonce manuell (im Explorer nachsehen). |
|          **Insufficient Funds**         |    Guthaben zu niedrig    | Gas-Token prüfen (BNB/ETH/OKB) und 0,1 Einheiten Reserve lassen. |
|       **Replacement Transaction**       |    doppelte Signatur      | Vorige Transaktion abbrechen oder beschleunigen (Priority Fee erhöhen). |
|   **RPC Error / Network Not Found**     |    RPC nicht erreichbar   | Auf einen anderen RPC aus der Liste wechseln.    |
|            **User Rejected**            |    Signatur abgelehnt     | Popup prüfen und die Wallet neu verbinden.       |
|      **Contract Deployment Failed**     | Problem im Vertragscode   | Parameter prüfen (Gesamtangebot > 0, keine Sonderzeichen). Im Testnet verifizieren. |
|            **Low Gas Price**            |        Tip zu niedrig     | Priority Fee auf 1 Gwei+ anheben.               |
|          **Execution Reverted**         | Fehler in der Vertragslogik | Details der tx ansehen; häufig fehlt der LP-Pool. |
|           **MetaMask Stuck**            |   Bug in der Gas-Schätzung | „Advanced Gas“ aktivieren und manuell setzen.   |

**Noch nicht gelöst?** Mit Screenshot in die [offizielle Telegram-Gruppe](https://t.me/gtokentool) kommen.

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
