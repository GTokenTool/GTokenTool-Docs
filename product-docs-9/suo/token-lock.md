---
description: ERC-20-Token bis zu einem festen Zeitpunkt sperren, danach entsperren und zurückholen; Verlängern und Nachlegen inklusive.
---

# Token-Sperre erstellen

Bei einer Token-Sperre landet eine feste Menge deiner Token in einem Sperrvertrag. Bis zum Freigabezeitpunkt kommt niemand vorzeitig daran – typisch für Team-Anteile, Community-Treasury oder Investoren-Allokationen, wo du dich öffentlich festlegen willst.

Die Sperre steht on-chain, deine Community kann sie im Block-Explorer nachprüfen. Nach Ablauf entsperrst du in [Meine Sperren](https://www.gtokentool.com/lockrecords?chainId=56) und holst die Token zurück.



## Vorbereitung

1. Eine EVM-Wallet ([MetaMask installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) mit etwas nativer Währung für das Gas.
2. Die zu sperrenden ERC-20-Token und genug Guthaben für die Sperrmenge.
3. Ein Freigabezeitpunkt in der Zukunft.

{% hint style="warning" %}
Hat dein Token eine Transfersteuer, Dividenden (auch LP-Dividenden) oder ein Halte-Limit pro Adresse, setz die Sperrvertragsadresse des aktuellen Netzwerks vorher auf die Whitelist bzw. Ausnahmeliste. Sonst wird die Sperr-Überweisung besteuert, die Dividenden laufen schief, oder die Sperre scheitert am Adresslimit.
{% endhint %}

Die Seite zeigt die Sperrvertragsadresse des aktuellen Netzwerks – je Chain eine andere.

## Schritte

### 1. Wallet verbinden und Netzwerk wählen

Öffne [https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56), verbinde deine Wallet und wähle das Netzwerk.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Beim Verbinden Injected wählen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-tokenlock-form.png" alt=""><figcaption><p>Parameter der Token-Sperre eintragen</p></figcaption></figure>

### 2. Sperrdaten eintragen

* **Token-Adresse**: Vertragsadresse des ERC-20-Tokens. Nach dem Einfügen liest die Seite Name, Symbol, Dezimalstellen und Wallet-Guthaben.
* **Sperrmenge**: Anzahl der Token, höchstens das Wallet-Guthaben. Das `Max` daneben füllt alles auf einmal ein.
* **Freigabezeitpunkt**: muss in der Zukunft liegen, vorher lässt sich nichts entsperren.
* **Name der Sperre**: wird in den Vertrag geschrieben, darf leer bleiben, z. B. „Team-Sperre“, maximal 200 Zeichen.

<figure><img src="../.gitbook/assets/en-lock2-token-form-2026-12.png" alt=""><figcaption><p>Token-Adresse, Sperrmenge, Freigabezeitpunkt und Name eintragen</p></figcaption></figure>

### 3. Absenden

Beim ersten Sperren gibst du dem Sperrvertrag zuerst eine Freigabe (Approve) für die Token. Reicht das bestehende Limit, wird der Schritt übersprungen und direkt gesperrt.

<figure><img src="../.gitbook/assets/en-lock2-token-submit-2026-12.png" alt=""><figcaption><p>„Sperre bestätigen“ klicken und in der Wallet Freigabe und Sperre signieren</p></figcaption></figure>

Klick auf `Sperre bestätigen` und bestätige Freigabe und Sperrtransaktion in deiner Wallet. Danach findest du die Sperre in [Meine Sperren](https://www.gtokentool.com/lockrecords?chainId=56).

## Ergebnis und Hinweise

* In [Meine Sperren](https://www.gtokentool.com/lockrecords?chainId=56) siehst du, wie viel gerade gesperrt ist, wie viel freigebbar und wie viel freigegeben ist – inklusive Freigabezeitpunkt.
* Nach Ablauf holst du die Token mit `Entsperren` zurück.
* Vor Ablauf geht außerdem noch:
  * `Sperrdauer verlängern`: den Freigabezeitpunkt nach hinten schieben;
  * `Sperrmenge erhöhen`: Token nachlegen. Der Vertrag kennt nur Erhöhen, kein Verringern.

Die ausführliche Bedienung steht in [Meine Sperren: Entsperren, verlängern, erhöhen](lock-records.md).

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Nach dem Anlegen in „Meine Sperren“ sichtbar</p></figcaption></figure>

## FAQ

### F: Kann ich eine Sperre vorzeitig auflösen?

**A:** Nein. Der Freigabezeitpunkt steht im Sperrvertrag, vorher kommt niemand daran – genau das macht die Sperre für deine Community glaubwürdig.

### F: Lässt sich die Sperrdauer ändern?

**A:** Verlängern ja, verkürzen nein. In „Meine Sperren“ auf „Sperrdauer verlängern“ klicken und einen späteren Zeitpunkt wählen.

### F: Kann ich in mehreren Schritten sperren?

**A:** Ja. Jede Sperre ist ein eigener Eintrag; alternativ erhöhst du bei einem bestehenden Eintrag die `Sperrmenge`.

### F: Sind die Sperrdaten öffentlich?

**A:** Ja. Sperrvertragsadresse, Freigabezeitpunkt und Menge stehen on-chain und lassen sich im Block-Explorer nachprüfen.

### F: Warum soll ich Token mit Steuer oder Dividenden erst auf die Whitelist setzen?

**A:** Der Sperrvertrag empfängt Token wie eine ganz normale Adresse. Bei Transfersteuer, Dividenden oder einem Halte-Limit pro Adresse wird die Sperre besteuert, die Dividenden laufen falsch oder die Sperre scheitert komplett. Deshalb Sperrvertrag vorher auf Whitelist bzw. Ausnahmeliste setzen und dann sperren.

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
