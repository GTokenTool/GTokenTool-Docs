---
description: Liest owner() on-chain, überträgt das Contract-Eigentum auf eine neue Adresse oder gibt es endgültig auf.
---

# Ownership: Contract-Eigentum übertragen/aufgeben

Das Ownership-Tool liest zuerst `owner()` und zeigt dir den aktuellen Eigentümer – dann entscheidest du, an wen übertragen wird oder ob du endgültig aufgibst. Nach dem Aufgeben wirken Einstellungen wie Gebühren ändern, Nachprägen oder Blacklists für niemanden mehr, auch für dich nicht. Beide Schreibaktionen werden vor der Signatur einmal simuliert.

## Vorbereitung

1. Ownership-Tool öffnen: [https://www.gtokentool.com/tool/ownership?chainId=56](https://www.gtokentool.com/tool/ownership?chainId=56), oben in der Leiste das Netzwerk des Tokens wählen.
2. Die **Wallet des Contract-Eigentümers** bereithalten: Übertragen und Aufgeben kann nur der aktuelle Eigentümer, mit einer anderen Wallet lässt die Seite dich nicht durch.
3. Vor dem Übertragen die neue Eigentümeradresse festlegen (eine Wallet, die du langfristig verwalten kannst); vor dem Aufgeben prüfen, dass Marketing-Wallet und Dividenden normal ankommen.

## Schritte

### 1. Token-Adresse eintragen, aktuellen Eigentümer lesen

In der Karte „Token-Vertrag“ die Token-Adresse eintragen und `Eigentümer lesen` klicken. Unter dem Feld erscheinen Name, Symbol und Dezimalstellen aus dem Vertrag – so siehst du sofort, ob die Adresse stimmt; darunter steht `Aktueller Eigentümer: 0x…`. Hat der Vertrag keine Methode `owner()`, meldet die Seite einen Lesefehler.

<figure><img src="../../.gitbook/assets/en-tool-own-read.png" alt=""><figcaption><p>owner() lesen: darunter Token-Infos und aktueller Eigentümer</p></figcaption></figure>

Ist die verbundene Wallet nicht der Eigentümer, steht unter der Karte „Die aktuelle Wallet 0x… ist nicht Eigentümer dieses Vertrags (0x…), bitte mit der Eigentümer-Wallet verbinden“ – beide Aktionsbuttons bleiben grau.

### 2. Eigentum übertragen

In der Karte „Eigentum übertragen“ die neue Eigentümeradresse eintragen, `Eigentum übertragen` klicken und in der Wallet bestätigen. Der Status läuft von der Simulation über „wartet auf Signatur“ bis bestätigt. Im Beispiel-Screenshot ist nicht der Eigentümer verbunden, deshalb ist der Button grau; mit der Eigentümer-Wallet wird er klickbar.

<figure><img src="../../.gitbook/assets/en-tool-own-transfer.png" alt=""><figcaption><p>Neue Eigentümeradresse eintragen und die Übertragung absenden</p></figcaption></figure>

### 3. Eigentum aufgeben

Die Karte „Eigentum aufgeben“ erklärt zuerst die Folgen: Vorher prüfen, dass Marketing-Wallet und Dividenden angekommen sind; Gebühren werden erst ab der „eingestellten Schwelle“ automatisch getauscht, und bei wenig Volumen, dünner Liquidität oder zu viel Verbrennung wird diese Schwelle womöglich lange nicht erreicht – nach dem Aufgeben lässt sie sich nicht mehr senken. Häkchen bei `Mir ist klar, dass das Aufgeben endgültig ist und sich nicht rückgängig machen lässt` setzen, dann den roten Button `Eigentum aufgeben` klicken (ebenfalls nur mit der Eigentümer-Wallet möglich).

<figure><img src="../../.gitbook/assets/en-tool-own-renounce.png" alt=""><figcaption><p>Erst nach dem Häkchen lässt sich das Aufgeben absenden</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach erfolgreicher Übertragung ist die neue Adresse Eigentümer; nach dem Aufgeben ist es die Nulladresse, und `Eigentümer lesen` zeigt dann „(Eigentum aufgegeben)“.
* Aufgeben ist endgültig: Ohne Eigentümer wirken Verwaltungsmethoden wie Gebühren ändern, Nachprägen, Limits oder Blacklist für niemanden mehr.
* Nur der Eigentümer kann diese beiden Transaktionen absenden; andere Wallets sehen den Hinweis und graue Buttons – das ist Schutz der Seite, kein Fehler.
* Beide Aktionen kosten nur On-Chain-Gas, die Seite verlangt keine zusätzliche Servicegebühr.
* Vor dem Schreiben simuliert die Seite einmal; scheitert die Simulation, zahlst du kein Gas umsonst.

## FAQ

### F: Kann ich das Aufgeben rückgängig machen?

**A:** Nein. Ohne Eigentümer kann niemand mehr die Verwaltungsmethoden aufrufen – Käufer sehen darin oft ein Sicherheitssignal.

### F: Es heißt „nicht Eigentümer dieses Vertrags“ – was nun?

**A:** Die verbundene Wallet ist nicht owner. Mit der Wallet verbinden, die den Vertrag deployt oder übernommen hat, den Eigentümer neu lesen und dann handeln.

### F: Warum schlägt das Lesen des Eigentümers fehl?

**A:** Vielleicht gibt es keine Methode `owner()`, oder es gilt ein anderes Rechte-Modell (Multisig, AccessControl, Proxy-Admin). Solche Verträge lassen sich mit diesem Tool nicht übertragen oder aufgeben.

### F: Erst übertragen oder erst aufgeben?

**A:** Wenn noch jemand verwalten soll, erst übertragen; wenn niemand mehr etwas ändern können soll, direkt aufgeben. Übertragen und später aufgeben geht, umgekehrt nicht.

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
