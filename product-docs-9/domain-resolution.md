---
description: Kaufen Sie eine Domain bei GoDaddy und zeigen Sie mit CNAME auf GTokenTool.
icon: globe
---

# Domain-Auflösungs-Tutorial

## Domain bei GoDaddy kaufen

### 1. GoDaddy öffnen und Konto erstellen

[Zu GoDaddy](https://www.godaddy.com/de)

![GoDaddy-Startseite auf Deutsch mit Domain-Suche](.gitbook/assets/domain-godaddy-home-de.png)

GoDaddy-Startseite（Deutschland - Deutsch）. Navigation: Domains, Websites, E-Mail, Hosting. Suchfeld und Domain-Suche-Schaltfläche. Oben rechts: Anmelden.

### 2. Fußzeile prüfen（Sprache und Rechtslinks）

Die aktuelle öffentliche Fußzeile zeigt Sprach-/Währungsauswahl und Rechtslinks. **Zahlungsart-Logos sind auf der öffentlichen Fußzeile（und im Warenkorb ohne Konto）nicht sichtbar.** Suchen Sie nicht nach Zahlungssymbolen, die nicht mehr da sind.

![GoDaddy-Fußzeile（Deutsch）](.gitbook/assets/domain-godaddy-footer-de.png)

Fußzeile（Deutsch）: Deutschland - Deutsch, USD $, Rechtliches und Datenschutz. Keine Zahlungsart-Logos.

### 3. Gewünschte Domain suchen

Geben Sie den Namen in die Suche ein. Das Beispiel unten ist nur ein Dummy-Name für das Tutorial.

![GoDaddy-Domain-Suchergebnisse（Deutsch）](.gitbook/assets/domain-godaddy-search-de.png)

Domainnamensuche（Deutsch）. Registerkarten Ergebnisse / Verlauf / Favoriten / Premium-Domains. Warenkorb-Schaltfläche. Preise auf dem Bildschirm folgen den aktuellen GoDaddy-Angeboten.

### 4. Warenkorb öffnen

Nach der Domainwahl den Warenkorb öffnen. Der öffentliche Warenkorb ist ohne Anmeldung sichtbar. **Vor der Zahlung stoppen.**

![GoDaddy-Warenkorb（englische UI）](.gitbook/assets/domain-godaddy-cart-en.png)

Der öffentliche Warenkorb-Screenshot ist auf Englisch（Your Cart, Ready for Checkout）. Zahlungsformular/Kartenfelder wurden nicht geöffnet. Auch im Warenkorb keine Zahlungsart-Logos.

### 5. Zahlung bei GoDaddy abschließen

Wenn Sie bereit sind, Checkout bei GoDaddy fortsetzen und dort bezahlen. Dieses Tutorial beschreibt keine Karteneingabe und keinen abgeschlossenen Kauf.

## Domain auf GTokenTool zeigen

### 1. Meine Produkte und DNS erfordern Anmeldung

Das Öffnen von [Meine Produkte](https://account.godaddy.com/products?go_redirect=disabled) ohne Konto führt zur Anmeldeseite. **Meine Produkte, DNS-Editor, CNAME hinzufügen und Speichern können ohne GoDaddy-Konto nicht gezeigt werden.** Wir erfinden diese UIs nicht.

![GoDaddy-Anmeldewand（Meine Produkte）](.gitbook/assets/domain-godaddy-login-wall.png)

Sign In to Your Account - GoDaddy（Englisch）. Bestätigt nur die Anmeldewand — DNS-UI wurde nicht geöffnet.

Nach Anmeldung mit Ihrem Konto: **My Products** → Domain wählen → **DNS** → **Add New Record**.

### 2. CNAME hinzufügen（nach Anmeldung）

Auf der DNS-Seite（Anmeldung erforderlich）:

* **Type:** CNAME
* **Name:** `ido`
* **Value:** `dns.gtokentool.com`
* Datensatz speichern.

### 3. GTokenTool-Konsole — Domain-Einstellungen

In der GTokenTool-Konsole Domain-Einstellungen öffnen, `ido.ihre-domain` eingeben und bestätigen. **Dieser Konsolenschritt braucht ebenfalls Sitzung/Wallet auf der Produktseite**, daher kein öffentlicher Screenshot.

### 4. Auflösung fertig

Eine neu gekaufte Domain kann etwa eine Stunde brauchen（oft \~10 Minuten）. Danach `ido.ihre-domain` für die IDO-Site öffnen. Wenn es nach einer Stunde noch scheitert, Support kontaktieren.

### Mit GTokenTool verbinden

* **💬 Telegram-Community**: [Offizielle Gruppe beitreten](https://t.me/gtokentool)
* **🐦 X (Twitter)**: [Updates folgen](https://x.com/gtokentool)
* **📚 Dokumentation**: [Docs lesen](https://docs.gtokentool.com/de)
* **💻 Open Source**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Video-Tutorials**: [YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Risikohinweis
>
> GTokenTool kann diesen Hinweis jederzeit nach eigenem Ermessen und aus beliebigem Grund ohne Vorankündigung ändern, anpassen oder zurückziehen.
>
> Die obigen Informationen dienen nur zur Orientierung. GTokenTool empfiehlt oder garantiert keine virtuellen Vermögenswerte, Produkte oder Aktionen auf dieser Plattform. Preise virtueller Vermögenswerte sind stark volatil; der Handel birgt erhebliche Risiken. **Investieren Sie vorsichtig.**
