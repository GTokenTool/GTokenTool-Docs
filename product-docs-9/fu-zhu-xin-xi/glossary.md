---
---

# Glossar

{% hint style="success" %}
**Hinweis:** Die Beispiele in dieser Doku beziehen sich auf die BNB Chain, gelten aber genauso für alle EVM-kompatiblen Chains – Base, Ethereum Mainnet, X Layer, Polygon und andere L2.

Die Technik dahinter und die Bedienung sind weitgehend gleich: Ersetze einfach Netzwerk-Konfiguration und native Währung durch die Chain, die du nutzt, dann passen diese Begriffe weiterhin.
{% endhint %}

### Grundbegriffe

| Begriff | Beschreibung |
| --------------------------- | ----------------------------------- |
| Transaktion (Tx) | Zustandsänderung on-chain (überweisen oder einen Vertrag aufrufen). |
| **Transaktions-Hash (Tx Hash)** | **Eindeutige Nummer der Transaktion, mit der du den Status abfragst.** |
| Nonce | Zähler der gesendeten Transaktionen eines Kontos; mit gleicher Nonce und höherem Gas ersetzt du eine unbestätigte Transaktion. |
| Gas / Gas Price / Gas Limit | Ausführungskosten / Preisobergrenze; gängige Einheit Gwei. |
| BNB-Einheiten | 1 BNB = 10^9 Gwei = 10^18 Wei. |
| RPC-Node | Zugangspunkt zur Chain (HTTP/WS). |
| Bestätigungen | Zahl der nachfolgenden Blöcke – je mehr, desto sicherer. |
| EOA / Vertragskonto | Externe Konten steuert der private Schlüssel, Vertragskonten der Code. |

### Token und Standards

| Begriff | Beschreibung |
| ------------------ | ------------------------------------------------- |
| **BEP-20** | **Fungibler Token-Standard der BSC (vergleichbar mit ERC-20).** |
| **BEP-721 / 1155** | **NFT- und Mischstandard (vergleichbar mit ERC-721/1155).** |
| BEP-2 (Beacon Chain) | Token-Standard der BNB Beacon Chain (kein EVM), nicht kompatibel zu BEP-20 – Umwandlung per Bridge nötig. |
| WBNB (Wrapped BNB) | Nativer BNB als BEP-20-Token verpackt, damit Verträge damit arbeiten können. |
| Decimals (Dezimalstellen) | Genauigkeit des Tokens, üblich sind 18. |
| Mint / Burn | Token nachprägen bzw. vernichten. |
| BEP-95 (Gebührenverbrennung) | Das Netzwerk verbrennt einen Teil der Gas-Gebühren live – der Deflationsmechanismus von BNB (unabhängig vom Token-Vertrag). |
| Tokenomics | Token-Ökonomie: Steuersätze, Verteilung, Unlock-Pläne und mehr. |

### Handeln und Freigaben

| Begriff | Beschreibung |
| -------------------------- | --------------------------- |
| Approve / Allowance (Freigabe/Limit) | Erlaubt einem Vertrag, deine Token auszugeben; jederzeit per Revoke widerrufbar. |
| Permit (EIP-2612) | Freigabe per Signatur – spart ein On-Chain-Approve. |
| Slippage | Tolerierter Preisbereich. |
| Ersatztransaktion (Speed Up/Cancel) | Überschreibt eine unbestätigte Transaktion mit höherem Gas und gleicher Nonce. |
| Revert | Ausführung fehlgeschlagen, Gas wird trotzdem verbraucht. |
| Batch/Multicall | Mehrere Schritte in einem Aufruf. |

### DEX und Liquidität (AMM)

| Begriff | Beschreibung |
| --------------------- | ------------------------------ |
| AMM | Automatisches Market-Making (etwa Constant Product), ohne Orderbuch. |
| Liquiditätspool (LP Pool) | Zwei Assets im festen Verhältnis, aus denen gehandelt wird. |
| LP-Token | Steht für deinen Pool-Anteil und den Anspruch auf Gebühreneinnahmen. |
| Router/Factory | Einstieg für Swaps und der Vertrag, der Paare anlegt. |
| Multi-Hop | Über mehrere Pools tauschen, um einen besseren Preis zu bekommen. |
| Price Impact | Wie stark deine Order den Poolpreis sofort verschiebt; je größer, desto weiter weg vom erwarteten Kurs. |
| Impermanent Loss (IL) | Möglicher Verlust gegenüber reinem Halten. |

### Sicherheit: Pflichtlektüre

| Begriff | Beschreibung |
| ---------------------------- | --------------------------------------------- |
| **Seed-Phrase / privater Schlüssel** | **Die Wurzel deiner Assets – niemals screenshotten, einfügen oder hochladen.** |
| **Risiko unbegrenzter Freigaben** | **Ein Maximal-Limit kann abgezogen werden; lieber exakt freigeben und regelmäßig widerrufen.** |
| Max. Transaktion / max. Bestand (MaxTx / MaxWallet) | Manche Token begrenzen Einzeltransaktion und Bestand pro Adresse; über dem Limit scheitert die Order oder der Verkauf. Vor dem Kauf Ist-Wert und Limit prüfen. |
| Rug Pull | LP abziehen oder nachprägen und abverkaufen, bis der Kurs einbricht. |
| Blacklist / Steuersatz / Handelsschalter | Der Admin kann das ändern – prüfe die Rechte im Vertrag. |
| Upgradebarer Proxy | Die Logik lässt sich austauschen – nur mit Multisig plus Timelock sinnvoll. |
| Gefälschte Vertragsadressen | Nur offizielle Quellen und Ankündigungen zählen. |
| MEV / Sandwich | Bei zu großer Slippage wird deine Order von vorn und hinten eingeklemmt. |
| Airdrop / Dusting-Angriff | Fremde Token landen in kleinen Beträgen, um dich zu Interaktion oder Freigabe zu locken. Nicht mit unbekannten Token interagieren oder freigeben. |

{% hint style="info" %}
**Minimal-Checkliste:**

* Ist der Vertrag verifiziert?
* Kann eine Rolle Steuern, Blacklist, Pause oder Nachprägen ändern?
* Ist die LP gesperrt?
* Gibt es Multisig plus Timelock?
{% endhint %}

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
