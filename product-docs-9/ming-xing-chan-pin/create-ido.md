---
description: "Eine IDO-Runde anlegen: Zeitraum, Limits, Kurs und bis zu 8 Empfehlungsebenen festlegen und eine Website-Vorlage wählen."
---

# IDO erstellen

Eine IDO ist die öffentliche Token-Zeichnung eines Projekts on-chain: Nutzer tauschen eine festgelegte Währung zu einem festen Kurs in Projekt-Token. Das eingesammelte Geld landet in Echtzeit auf deiner Empfangsadresse, und die Nutzer holen ihre Token nach erfolgreicher Zeichnung auf der IDO-Seite ab.

Beim Anlegen setzt du Zeitraum, Limits, Kurs und Empfehlungsprämien; Projektname, Logo, Banner, Social-Links und Projekt-Token ergänzt du danach im Dashboard. Die Plattform nimmt 2 % des eingesammelten Betrags.



## Vorbereitung

1. Eine EVM-Wallet ([MetaMask installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) mit nativer Währung für Deployment-Gebühr und Gas.
2. Entscheiden, womit Nutzer teilnehmen (BNB oder ein ERC-20).
3. Wenn du Empfehlungsprämien in Projekt-Token auszahlst: Projekt-Token bereitlegen und im Dashboard einzahlen.
4. Projektmaterial: Name, Logo, Banner, Website- und Social-Links – lässt sich auch nach dem Erstellen ergänzen.
5. Optional: eine eigene Domain. Nur nötig, wenn du es als Projekt-Website zeigen willst; für die IDO selbst nicht erforderlich.

## Schritte

### 1. Wallet verbinden und Netzwerk wählen

Öffne [https://www.gtokentool.com/idov2?chainId=56](https://www.gtokentool.com/idov2?chainId=56), verbinde die Wallet und wähle das Netzwerk. Deployment-Gebühr und Plattformgebühr richten sich nach dem aktuellen Netzwerk.

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>IDO-Parameter eintragen</p></figcaption></figure>

### 2. Zeitraum setzen

<figure><img src="../.gitbook/assets/en-mx2-ido-1.png" alt=""><figcaption><p>Start und Ende der Zeichnung setzen</p></figcaption></figure>

* **Startzeit**: ab dann können Nutzer zeichnen.
* **Endzeit**: muss nach der Startzeit liegen.

Beide Zeiten lassen sich nach dem Anlegen im Dashboard noch ändern.

### 3. Zahlungswährung und Kurs

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Zahlungswährung und Kurs wählen</p></figcaption></figure>

* **Zahlungswährung (Zeichnungswährung)**: womit Nutzer kaufen – BNB oder eine beliebige ERC-20-Adresse. Das ist nicht der Projekt-Token, den sie am Ende erhalten.
* **Mindest- / Höchstkauf**: kleinster und größter Betrag pro Adresse. Leer heißt unbegrenzt.
* **Kurs**: „wie viele Projekt-Token ein Einzahlungstoken ergibt“, zum Beispiel `10000` für 1 BNB = 10.000 Projekt-Token. Der Kurs lässt sich nach dem Erstellen nicht ändern.
* **Empfangsadresse**: die Einzahlungen landen in Echtzeit hier.

### 4. Empfehlungsprämien (optional)

Mit „Empfehlungsprämie“ lassen sich bis zu **8 Ebenen** einrichten; jede Ebene zahlt den Einladern dieser Stufe einen Prozentsatz des Zeichnungsbetrags, maximal 100 % pro Ebene.

Auszahlung in einer von zwei Varianten:

* **Sofort in der Zahlungswährung**: Die Prämie geht beim Zeichnen direkt in der Zeichnungswährung an den Einlader.
* **In Projekt-Token**: Die Prämie wird in Projekt-Token umgerechnet und zusammen mit dem eigenen Anteil abgeholt. Dafür musst du im Dashboard zuerst den Projekt-Token verknüpfen und Token einzahlen.

<figure><img src="../.gitbook/assets/en-mx-ido-referral.png" alt=""><figcaption><p>Empfehlungsstufen einrichten</p></figcaption></figure>

### 5. Vanity-Adresse (optional)

Unter „Vanity-Adresse“ eine Hex-Endung eintragen und `Suche starten` klicken; die Seite sucht im Hintergrund eine Vertragsadresse mit dieser Endung. Ohne Suche geht das Erstellen auch – dann wird eine aus dem Zeitstempel abgeleitete Adresse verwendet.

### 6. Website-Vorlage wählen

<figure><img src="../.gitbook/assets/en-mx2-ido-2.png" alt=""><figcaption><p>Website-Vorlage wählen</p></figcaption></figure>

Beim Anlegen wählst du eine Website-Vorlage für diese IDO-Runde; das Dashboard übernimmt sie anschließend als Standard:

* **#1 Klassisch, einspaltig**: schlicht in reinem Schwarz.
* **#2 Deep-Space-Konsole**: Schwarz-Gold, Poster links, Kauf-Panel rechts.
* **#3 Aurora**: Deep-Space-Verläufe und Glassmorphism.
* **#4 Stille Ordnung**: Reispapier-Zen, ganzflächiges Poster mit Zeichnungskarte rechts.
* **#5 Sichtfeld**: cremige Papiertönung, beim Scrollen aufklappende Motive mit Zeichnungspanel rechts.

<figure><img src="../.gitbook/assets/en-mx-ido-templates.png" alt=""><figcaption><p>Website-Vorlage wählen</p></figcaption></figure>

### 7. Gebühren prüfen und erstellen

Unten auf der Seite stehen die Deployment-Servicegebühr und „2 % Plattformgebühr auf den eingesammelten Betrag“. Parameter prüfen, dann `IDO erstellen bestätigen` und in der Wallet Deployment-Gebühr plus Gas zahlen.

Nach dem Erstellen bekommt die Runde eine temporäre Domain; darüber kannst du die Projekt-Website direkt öffnen.

<figure><img src="../.gitbook/assets/en-mx2-ido-submit.png" alt=""><figcaption><p>Gebühren prüfen und die IDO erstellen</p></figcaption></figure>

## Ergebnis und Hinweise

Unter [Meine IDOs](https://www.gtokentool.com/idov2/list?chainId=56) die Runde auswählen und das Dashboard öffnen – dort geht es weiter:

* **Projektinfos ergänzen**: Name, Kurzbeschreibung, Logo, Banner, Website, Telegram, Twitter und mehr – erscheinen auf der Projekt-Website.
* **Zeiten und Limits ändern**: Start und Ende, Mindest-/Höchstkauf pro Adresse, Empfangsadresse.
* **Projekt-Token verknüpfen und einzahlen**: Adresse des Tokens festlegen, den Nutzer am Ende erhalten, und Token in den Pool einzahlen; auch einstellbar, ob sofort abgeholt werden kann.
* **Schalter setzen**: Mehrfachkäufe erlauben, Free-Mint-Modus (Prämie auch ohne Teilnahme), Gesamtbetrag anzeigen, virtuelle Privatplatzierung und mehr.
* **Empfehlungsprämien ändern**: Die Stufen bleiben anpassbar.
* **Eigene Domain verbinden**: Domain beim Anbieter kaufen und laut Dashboard-Anleitung auflösen; danach läuft die Projekt-Website über deine Domain. Bei Problemen hilft der Support.

## FAQ

### F: Geht das Geld der Nutzer erst an die Plattform?

**A:** Nein. Es landet bei der Zahlung sofort auf deiner Empfangsadresse; die Plattform nimmt 2 % des eingesammelten Betrags.

### F: Lässt sich der Kurs später ändern?

**A:** Nein. Der Kurs steht beim Anlegen fest; für einen anderen Kurs brauchst du eine neue IDO-Runde. Zeiten, Limits und Empfangsadresse lassen sich im Dashboard anpassen.

### F: Wann bekommen Nutzer ihre Projekt-Token?

**A:** Zuerst im Dashboard den Projekt-Token verknüpfen und in den Pool einzahlen; ausgezahlt wird nach der Einstellung „sofort abholbar“. Ohne Verknüpfung oder bei zu wenig Pool-Guthaben können Nutzer nicht abholen.

### F: Wie viele Empfehlungsebenen gibt es und womit wird ausgezahlt?

**A:** Bis zu 8 Ebenen. Auszahlung entweder sofort in der Zahlungswährung oder umgerechnet in Projekt-Token beim Abholen.

### F: Kann ich die IDO-Domain wechseln?

**A:** Ja. Zuerst gibt es eine temporäre Domain; nach dem Verbinden deiner eigenen Domain läuft die Website darüber. Die Domain kaufst und löst du selbst beim Anbieter auf.

### F: Warum scheitert das Anlegen?

**A:** Meist liegt die Endzeit vor der Startzeit, die Zahlungswährung ist nicht lesbar, Kurs- oder Limitformat stimmen nicht, die Empfangsadresse ist falsch, oder in der Wallet fehlt native Währung für die Gebühren. Die Seite nennt die Gründe vor dem Absenden.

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
