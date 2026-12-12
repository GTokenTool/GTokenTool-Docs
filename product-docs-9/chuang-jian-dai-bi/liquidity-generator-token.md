---
description: "Marketing- und Liquiditätstoken: Die Handelssteuer fließt automatisch in die Marketing-Wallet und zurück in die Liquidität; Deployment auf BSC 0,05 BNB."
---

# Marketing- und Liquiditätstoken

Der Marketing- und Liquiditätstoken zieht bei Kauf und Verkauf eine Gebühr ein, die automatisch in die Marketing-Wallet fließt, in den Liquiditätspool zurückläuft oder – wenn du es so einstellst – verbrannt wird. Das Marketingbudget wächst mit dem echten Handel, ohne dass du jedes Mal manuell kassieren musst; ideal für Projekte mit langfristigem Werbebudget.

## Video-Tutorial

{% embed url="https://youtu.be/St1s7sSG4ug" %}

Kauf- und Verkaufssteuer sind getrennt einstellbar; der zurückfließende Anteil füllt den Pool weiter auf, sodass die Liquidität mit dem Volumen wächst.

## Vorbereitung

1. Eine EVM-Wallet: MetaMask oder eine andere Browser-Wallet, die dein Zielnetzwerk unterstützt. Installation: [MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md).
2. Gebühren: Auf BSC kostet das Deployment des Marketing- und Liquiditätstokens **0,05 BNB**; für andere Netzwerke gilt die Erstellungsseite. Gas kommt extra.
3. Token-Daten: Name, Symbol, Dezimalstellen (Standard 18) und Gesamtangebot. Dezimalstellen und Angebot sind nach dem Deployment unveränderlich.
4. Marketing-Wallet: Adresse für die Marketing-Gebühr; „Aktuelle Wallet verwenden“ füllt sie schnell aus.
5. Handelspaar: DEX/Route und Pool-Währung; ideal ist ein Standard-ERC-20 ohne Steuer.

## Schritte

### 1. Netzwerk wählen und Wallet verbinden

Öffne die Ausgabeseite [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), wähle das Netzwerk im Menü oben und klicke oben rechts auf „Wallet verbinden“; wähle **Injected** (Browser-Wallet wie MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Netzwerk im Menü oben wählen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Beim Verbinden Injected wählen</p></figcaption></figure>

### 2. Marketing- und Liquiditätstoken wählen und Basisdaten eintragen

Klicke bei „Token-Typ wählen“ auf **Marketing- und Liquiditätstoken** und trage Token-Name, Symbol, Dezimalstellen, Gesamtangebot und die Marketing-Wallet ein.

<figure><img src="../.gitbook/assets/en-marketing-form1-2026-12.png" alt=""><figcaption><p>Marketing- und Liquiditätstoken wählen und Basisdaten eintragen</p></figcaption></figure>

### 3. Handelspaar und Funktionsoptionen einstellen

Wähle unter „Handelspaar und Dividende“ DEX/Route und Pool-Währung, zum Beispiel PancakeSwap V2 + BNB. Die zurückfließende Gebühr landet automatisch wieder in genau diesem Pool.

„Funktionsoptionen“ öffnest du nach Bedarf: Launch-Einstellungen, Kauf-/Verkaufsgebühr (Anteile für Marketing/Rückfluss/Burn), Bot-Killer, Holder-Adressen erhöhen, Kauflimit aktivieren, Transfergebühr, Empfehlungsbonus. Ohne aktivierte „Kauf-/Verkaufsgebühr“ wird keine Handelssteuer erhoben – dann greifen auch Kauflimit und die übrigen Optionen nicht.

<figure><img src="../.gitbook/assets/en-marketing-form2-2026-12.png" alt=""><figcaption><p>Handelspaar wählen, Gebühren und Funktionen nach Bedarf konfigurieren</p></figcaption></figure>

### 4. Gebühren prüfen und deployen

Prüfe, dass die „Servicegebühr für dieses Deployment“ **0,05 BNB** beträgt; die Netzwerkgebühr der Wallet kommt dazu. Klicke „Token erstellen“, prüfe Netzwerk, Plattformgebühr und Gas in der Wallet und warte nach dem Bestätigen auf die Chain.

<figure><img src="../.gitbook/assets/en-marketing-fee-2026-12.png" alt=""><figcaption><p>Plattformgebühr prüfen und „Token erstellen“ klicken</p></figcaption></figure>

### 5. Nach dem Deployment

Die Seite zeigt die Contract-Adresse und den Einstieg „Token-Verwaltung“. Damit der Token handelbar wird, musst du im Pool-Tool noch Liquidität hinzufügen.

## Ergebnis und Hinweise

* Die Verkaufsgebühr geht in die Marketing-Wallet, der Rückfluss-Anteil füllt die Liquidität automatisch auf, den Burn-Anteil bestimmst du in den Gebühreneinstellungen.
* Kauf- und Verkaufssteuer dürfen unterschiedlich hoch sein; die Anteile trägst du in den Kauf-/Verkaufsgebühren getrennt ein.
* Standardmäßig wird nur bei DEX-Käufen und -Verkäufen Steuer fällig; mit aktivierter Transfergebühr auch bei Übertragungen zwischen Wallets.
* Welche Parameter nach dem Deployment änderbar bleiben, zeigt das Token-Dashboard.

## FAQ

### F: Wie wird die Marketing-Gebühr aufgeteilt?

**A:** In den „Kauf-/Verkaufsgebühren“ stellst du die Anteile für Marketing, Rückfluss und Burn getrennt ein: Marketing geht in die Marketing-Wallet, der Rückfluss zurück in den Pool, der Burn-Anteil in die Blackhole-Adresse.

### F: Was passiert, wenn ich die Kauf-/Verkaufsgebühr nicht aktiviere?

**A:** Dann gibt es keine Kauf- oder Verkaufssteuer und keinen Marketing-Rückfluss; auch Einstellungen wie das Kauflimit greifen nicht.

### F: Wird bei Übertragungen Steuer fällig?

**A:** Standardmäßig nur bei DEX-Käufen und -Verkäufen; aktivierst du die „Transfergebühr“, wird auch zwischen Wallets abgezogen.

### F: Kann ich nach der Ausgabe sofort handeln?

**A:** Nein. Erst Liquidität im Pool-Tool hinzufügen, dann lässt sich der Token kaufen und verkaufen.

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

