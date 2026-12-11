---
description: LP-Token einer DEX-Liquidität sperren, Liquidität öffentlich zusagen und nach Ablauf entsperren.
---

# Liquidität sperren (LP Lock)

Beim Liquiditätssperren wird das LP-Token einer DEX gesperrt – also der Anteilsschein an deinem Pool. Ist das LP-Token gesperrt, kann niemand vor der Freigabe den Pool abziehen, und du kannst deiner Community eine öffentliche Liquiditätszusage geben.

Gesperrt wird das LP-Token selbst, nicht die beiden Assets im Pool. Während der Sperre können Nutzer normal kaufen und verkaufen – nur die Liquidität lässt sich nicht herausziehen.



## Vorbereitung

1. Eine EVM-Wallet ([MetaMask installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) mit etwas nativer Währung für das Gas.
2. Ein bereits erstellter Liquiditätspool und das zugehörige LP-Token.
3. Ein Freigabezeitpunkt in der Zukunft.

{% hint style="warning" %}
Hat dein Token eine Transfersteuer, Dividenden (auch LP-Dividenden) oder ein Halte-Limit pro Adresse, setz die Sperrvertragsadresse des aktuellen Netzwerks vorher auf die Whitelist bzw. Ausnahmeliste. Sonst wird die Sperr-Überweisung besteuert, die Dividenden laufen schief, oder die Sperre scheitert am Adresslimit.
{% endhint %}

## Schritte

### 1. Wallet verbinden und Netzwerk wählen

Öffne [https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56), verbinde deine Wallet und wähle das Netzwerk.

Kommst du über den Liquiditäts-Einstieg im Token-Dashboard, ist die LP-Token-Adresse des aktuellen Pools schon vorbelegt – dann kannst du direkt zu Schritt 3 springen.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Beim Verbinden Injected wählen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-lplock-form.png" alt=""><figcaption><p>Paar wählen und LP-Token-Adresse auflösen</p></figcaption></figure>

### 2. LP-Token-Adresse auflösen

* **DEX-Router**: die DEX, mit der du die Liquidität erstellt hast, z. B. PancakeSwap V2.
* **Token-Adressen des Paars**: die beiden Token des Paars. Du kannst gängige Basis-Token auswählen oder beliebige Token-Adressen einfügen.
* Klick auf `LP-Adresse auflösen`: Die Seite leitet die LP-Token-Adresse aus der Factory der gewählten DEX ab und zeigt Name und Dezimalstellen.

Alternativ in den manuellen Modus wechseln und die Vertragsadresse des LP-Tokens direkt eintragen.

### 3. Sperrparameter eintragen

* **Sperrmenge (LP-Token)**: Anzahl der LP-Token, höchstens das Wallet-Guthaben.
* **Freigabezeitpunkt**: muss in der Zukunft liegen.
* **Name der Sperre**: wird in den Vertrag geschrieben, darf leer bleiben, z. B. „Liquidität 2 Jahre gesperrt“.

<figure><img src="../.gitbook/assets/en-lock2-lp-form-2026-12.png" alt=""><figcaption><p>Paar wählen, LP-Adresse auflösen und Sperrparameter eintragen</p></figcaption></figure>

### 4. Absenden

Beim ersten Sperren gibst du dem Sperrvertrag zuerst eine Freigabe (Approve) für das LP-Token. Reicht das bestehende Limit, wird der Schritt übersprungen.

Klick auf `Liquidität sperren bestätigen` und bestätige Freigabe und Sperrtransaktion in deiner Wallet. Danach findest du die LP-Sperre in [Meine Sperren](https://www.gtokentool.com/lockrecords?chainId=56).

<figure><img src="../.gitbook/assets/en-lock2-lp-submit-2026-12.png" alt=""><figcaption><p>Nach der Prüfung „Senden“ klicken und in der Wallet freigeben und sperren</p></figcaption></figure>

## Ergebnis und Hinweise

* In [Meine Sperren](https://www.gtokentool.com/lockrecords?chainId=56) stehen Token- und LP-Sperren gemeinsam: Sperrmenge, bereits freigegebene Menge, Freigabezeitpunkt und Status.
* Nach Ablauf holst du die LP-Token mit `Entsperren` zurück.
* Vor Ablauf kannst du `Sperrdauer verlängern` oder `Sperrmenge erhöhen`; weniger sperren geht nicht.
* Die Sperre bremst den Handel nicht: Nutzer kaufen und verkaufen weiter, nur die Liquidität ist bis zur Freigabe blockiert.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Nach dem Anlegen in „Meine Sperren“ sichtbar</p></figcaption></figure>

## FAQ

### F: Wird Token oder BNB gesperrt?

**A:** Gesperrt wird das LP-Token. Es steht für deinen Anteil am Pool – ist es gesperrt, ist der entsprechende Teil der Liquidität gesperrt.

### F: Beeinträchtigt die Sperre den Handel?

**A:** Nein. Nutzer kaufen und verkaufen weiter wie gewohnt; nur der gesperrte Teil der Liquidität lässt sich vor der Freigabe nicht abziehen.

### F: Geht Entsperren auch vorzeitig?

**A:** Nein. Der Freigabezeitpunkt steht im Vertrag, vorher kommt niemand daran.

### F: Lässt sich die Sperrdauer ändern?

**A:** Verlängern ja, verkürzen nein. In „Meine Sperren“ auf „Sperrdauer verlängern“ klicken.

### F: Warum findet die Seite die LP-Adresse nicht?

**A:** Prüfe erst, ob die DEX stimmt, beide Token-Adressen korrekt sind und für dieses Paar wirklich Liquidität auf der DEX liegt. Wenn die Auflösung scheitert, kannst du die LP-Token-Adresse auch manuell eintragen.

### F: Ich habe den Freigabezeitpunkt vergessen – was jetzt?

**A:** Mit der Wallet verbinden, die damals gesperrt hat, und [Meine Sperren](https://www.gtokentool.com/lockrecords?chainId=56) öffnen. Jeder Eintrag zeigt Freigabezeitpunkt und aktuellen Status.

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
