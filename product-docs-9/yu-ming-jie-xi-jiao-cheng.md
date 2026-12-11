---
description: "Domain bei GoDaddy kaufen und auf die IDO-Website auflösen."
---

# Domain verbinden

Dieser Beitrag hat zwei Teile: erst eine Domain bei GoDaddy kaufen, dann die Domain auf die IDO-Website von GTokenTool auflösen und zuletzt im IDO-Dashboard verbinden.

## Vorbereitung

1. Ein GoDaddy-Konto und eine funktionierende Zahlungsmethode.
2. Ein bereits erstelltes IDO-Projekt (im Dashboard ist „Domain-Einstellungen“ erreichbar).
3. Die gewünschte Domain, zum Beispiel `deine-marke.com`.

## 1. Domain bei GoDaddy kaufen

### 1. GoDaddy öffnen und Konto anlegen

[Zur GoDaddy-Website](https://www.godaddy.com/)

### 2. Ganz nach unten scrollen und die Zahlungsart wählen

<figure><img src=".gitbook/assets/image (384).png" alt=""><figcaption><p>Zahlungsart wählen</p></figcaption></figure>

### 3. Wunschdomain wählen und in den Warenkorb legen

<figure><img src=".gitbook/assets/image (383).png" alt=""><figcaption><p>Domain wählen</p></figcaption></figure>

### 4. Auf Weiter klicken und in den Warenkorb gehen

<figure><img src=".gitbook/assets/image (385).png" alt=""><figcaption><p>In den Warenkorb</p></figcaption></figure>

### 5. Auf „Ich bin bereit zu bezahlen“ klicken

<figure><img src=".gitbook/assets/image (388).png" alt=""><figcaption><p>Bereit zur Zahlung</p></figcaption></figure>

### 6. Zahlung abschließen

Zahlung wie angezeigt abschließen; danach erscheint die Domain unter „Meine Produkte“.

## 2. Domain auf die IDO-Website auflösen

### 1. Seite „Meine Produkte“ öffnen

[Meine Produkte öffnen](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src=".gitbook/assets/image (389).png" alt=""><figcaption><p>Meine Produkte</p></figcaption></figure>

### 2. Die neue Domain wählen und auf DNS klicken

<figure><img src=".gitbook/assets/image (390).png" alt=""><figcaption><p>In die DNS-Einstellungen</p></figcaption></figure>

### 3. Auf „Neuen Eintrag hinzufügen“ klicken

<figure><img src=".gitbook/assets/image (391).png" alt=""><figcaption><p>Neuen Eintrag hinzufügen</p></figcaption></figure>

### 4. Den Eintrag wie im Bild ausfüllen und speichern

* Typ: `CNAME`
* Name: `ido`
* Wert: `dns.gtokentool.com`

<figure><img src=".gitbook/assets/image (393).png" alt=""><figcaption><p>CNAME-Eintrag ausfüllen</p></figcaption></figure>

### 5. Domain im IDO-Dashboard verbinden

Im IDO-Dashboard „Domain-Einstellungen“ öffnen, `ido.deine-domain` eintragen (zum Beispiel `ido.example.com`) und bestätigen.

<figure><img src=".gitbook/assets/image (394).png" alt=""><figcaption><p>Domain im Dashboard verbinden</p></figcaption></figure>

### 6. Warten, bis die Auflösung greift

Bei einer frisch gekauften Domain kann es bis etwa 1 Stunde dauern, meist sind es rund 10 Minuten. Danach erreichst du die IDO-Website unter `ido.deine-domain`.

## Ergebnis und Hinweise

* Der Eintrag ist ein `CNAME`, kein A-Record; der Wert ist immer `dns.gtokentool.com`.
* Als Name nur `ido` eintragen, ohne Domain-Endung; im Dashboard wird die vollständige Adresse `ido.deine-domain` verbunden.
* Neue Domains brauchen Zeit, 10 Minuten bis 1 Stunde sind normal; in der Zeit nicht dauernd an den Einträgen drehen.
* Klappt es nach über einer Stunde nicht: erst prüfen, ob der CNAME gespeichert wurde, dann in der offiziellen Telegram-Gruppe melden.

## FAQ

### F: Wie lange dauert die DNS-Auflösung?

**A:** Meist rund 10 Minuten, bei neuen Domains bis zu 1 Stunde.

### F: Was gehört in den CNAME-Wert?

**A:** Immer `dns.gtokentool.com`; als Name `ido`.

### F: Warum öffnet sich nach dem Verbinden nichts?

**A:** Erst die DNS-Auflösung abwarten, dann prüfen, ob im Dashboard `ido.deine-domain` verbunden ist und ob der CNAME nicht von anderen Einträgen überschrieben wird.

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
