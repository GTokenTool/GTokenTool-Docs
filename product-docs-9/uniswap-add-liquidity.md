---
description: Liquidität in einem Uniswap-V2-Pool hinzufügen.
icon: droplet
---

# Liquidität auf Uniswap hinzufügen

Uniswap ist die am häufigsten genutzte dezentrale Börse auf Ethereum. Die folgenden Schritte beschreiben das übliche Hinzufügen von Liquidität in einem V2-Pool. Uniswap bietet keine Benutzeroberfläche auf Deutsch an; die Screenshots zeigen daher die englische Oberfläche. Die Beschriftungen entsprechen der englischen UI. Die Aufnahmen entstanden ohne verbundene Wallet und ohne signierte oder gesendete Transaktion.

## Liquidität auf Uniswap hinzufügen

### **1. Öffnen Sie die Uniswap-Seite zum Erstellen einer Position und klicken Sie oben rechts auf Get started**

Öffnen Sie die Seite zum Hinzufügen von Liquidität: [Uniswap](https://app.uniswap.org/positions/create/v2)

![Uniswap-Seite für eine neue Position mit Get started oben rechts](.gitbook/assets/uniswap-connect-en.png)

Die Schaltfläche oben rechts lautet **Get started**. Uniswap hat keine deutsche Oberfläche; die Screenshots zeigen die englische UI.

![Uniswap-Panel zur Wallet-Verbindung](.gitbook/assets/uniswap-wallet-picker-en.png)

Der Titel des Panels lautet **Connect a wallet**.

### **2. Wählen Sie v2 position (die frühere Uniswap-Version und die einfachere Option)**

![Create Pool und v2 position](.gitbook/assets/uniswap-v2-create-en.png)

Die Ansicht zeigt **Create Pool** und **v2 position**.

### **3. Geben Sie die Token-Paar-Adressen ein**

![Select pair: ETH ist gewählt, der zweite Token zeigt noch Choose token](.gitbook/assets/uniswap-pair-en.png)

**Select pair** (ETH ist ausgewählt; der zweite Token zeigt noch **Choose token**).

### **4. Geben Sie die einzuzahlenden Beträge ein**

![Einzahlungsbeträge eingeben (100 USDC / 0.058885660213750224 ETH)](.gitbook/assets/uniswap-amounts-en.png)

Beispielbeträge (100 USDC / 0.058885660213750224 ETH).

### **5. Nach der Eingabe der Beträge lautet die primäre Schaltfläche Connect wallet**

Ohne verbundene Wallet werden Review und Create nicht angezeigt. Nach dem Verbinden der Wallet können Sie die Position prüfen und in der Wallet bestätigen.

![Schritt „Enter deposit amounts“ mit Connect wallet als primärer Schaltfläche](.gitbook/assets/uniswap-review-en.png)

Nach der Eingabe der Beträge ist die primäre Schaltfläche **Connect wallet** (ohne Wallet werden Review und Create nicht angezeigt).

## FAQ

### **Q: Was passiert mit meinen Vermögenswerten, nachdem ich Liquidität hinzugefügt habe?**

**A:** Sie erhalten LP-Token und verdienen einen Anteil an den Handelsgebühren dieses Paars (in der Regel 0,3 %). Die Gebühren laufen im Pool auf und werden beim Abheben mit ausgezahlt.

### **Q: Warum ist die Schaltfläche zum Hinzufügen von Liquidität ausgegraut?**

**A:** Häufige Ursachen:

* Die Wallet ist nicht verbunden (zum Beispiel MetaMask).
* Der Token-Bestand ist zu niedrig.
* Der Vertrag ist nicht berechtigt, die Token auszugeben.
* Der Betrag ist 0 oder ungültig.

### **Q: Warum habe ich beim Abheben weniger Token erhalten, als ich eingezahlt habe?**

**A:** Impermanent Loss oder Kursbewegungen können das Verhältnis ändern. Steigt ein Token stark, ziehen Sie in der Regel mehr von dem Token ab, der zurückgeblieben ist, und weniger von dem, der stärker gestiegen ist.

### **Q: Kann ich nach dem Hinzufügen der Liquidität jederzeit aussteigen?**

**A:** Ja, Sie zahlen jedoch Gas. Sie ziehen beide Token im aktuellen Pool-Verhältnis ab (einschließlich aufgelaufener Gebühren).

### **Q: Warum zeigt ein Token im Paar „-“ an?**

**A:** Es kann sich um einen neuen Token oder einen Pool mit geringer Liquidität handeln. Seien Sie vorsichtig — solche Pools können sehr riskant sein.

## Mit GTokenTool verbinden

* **Telegram-Community**: [Offizieller Gruppe beitreten](https://t.me/gtokentool)
* **Twitter (X)**: [Updates folgen](https://x.com/gtokentool)
* **Dokumentation**: [Auf GitBook lesen](https://docs.gtokentool.com/de)
* **Open Source**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video-Tutorials**: [YouTube-Kanal](https://www.youtube.com/@GTokenTool)

> **Risikohinweis und Haftungsausschluss**
>
> GTokenTool kann diesen Hinweis jederzeit und ohne Vorankündigung nach eigenem Ermessen aus jedem Grund ändern, anpassen oder zurückziehen.
>
> Die oben genannten Informationen dienen nur zur Orientierung. GTokenTool empfiehlt oder garantiert keine virtuellen Assets, Produkte oder Aktionen auf dieser Plattform. Kurse virtueller Assets schwanken stark; der Handel birgt erhebliche Risiken. **Investieren Sie vorsichtig.**
