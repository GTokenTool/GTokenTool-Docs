---
description: >-
  Integrieren Sie die Binance/BSC-Bundle-API von GTokenTool—ähnlich wie Jito auf
  Solana, Anti-MEV per Tip, 0.001 BNB pro Hash.
icon: book
---

# Integrationsleitfaden für den Binance-Bundle-Dienst

GTokenTool bietet einen Dienst ähnlich wie Jito auf Solana. Mit einem Tip können Sie Transaktionen bündeln und Sandwich-Bots erschweren. Pro Hash fallen nur 0.001 BNB an. Nachfolgend die konkrete Nutzung.

## Anfrageparameter

Wir haben den Request-Body vereinfacht. Für Bundle-Transaktionen reichen zwei Parameter—einfach und schnell.

`txs` kann bis zu 50 Transaktions-Metadaten enthalten.

`maxBlockNumber` darf höchstens 100 Blöcke nach dem aktuellen Block liegen und nicht kleiner als der aktuelle Block sein.

Anfrage-URL: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parameter      | Erforderlich | Format    | Beispiel                  | Hinweis                                                                                                                                                                            |
| -------------- | ------------ | --------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| txs            | Ja           | string\[] | \["SIGNED\_RAW\_TX\_HEX"] | Metadaten signierter Raw-Tx Hinweis: Die erste Raw-Tx muss an unsere Adresse senden. Preis: 0.001 BNB pro Transaktion. Gebührenadresse: 0x3Dc20503e9E423201685AeE8687c94b6C4f8D846 |
| maxBlockNumber | Ja           | uint64    | 39177941                  | Maximale Blocknummer, bis zu der dieses Bundle gültig bleibt                                                                                                                       |

### Anfragebeispiel <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
{
  "txs": ["SIGNED_RAW_TX_HEX"],
  "maxBlockNumber": 39177941
}
```

Senden Sie dieses JSON an den Endpoint oben mit `Content-Type: application/json`.

### Antwortbeispiel <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**Erfolg**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**Fehler**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low"}}
```

1.Häufige Frage: Meldung `nonce too low`

Ursache: Wenn eine Adresse mehrere Binding-Dienste gleichzeitig nutzt (z. B. Approve + Kauf), braucht jede Transaktion einen anderen Nonce.

### 🤝 Mit GTokenTool verbinden <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram-Community**: [Offizieller Gruppe beitreten](https://t.me/gtokentool)
* **🐦 Twitter (X)**: [Updates folgen](https://x.com/gtokentool)
* **📚 Offizielle Docs**: [GitBook-Dokumentation](https://docs.gtokentool.com/de)
* **💻 Open Source**: [GitHub-Repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Video-Tutorials**: [YouTube abonnieren](https://www.youtube.com/@GTokenTool)

> ⚠️ Risikohinweis und Haftungsausschluss
>
> GTokenTool behält sich das Recht vor, diesen Hinweis jederzeit nach eigenem Ermessen aus beliebigem Grund ohne vorherige Ankündigung zu ändern, anzupassen oder zurückzuziehen.
>
> Die obigen Informationen dienen nur zur Orientierung. GTokenTool empfiehlt oder garantiert keine virtuellen Vermögenswerte, Produkte oder Aktionen auf dieser Plattform. Preise virtueller Assets schwanken stark; Handel und Investment bergen erhebliche Risiken. **Investieren Sie vorsichtig.**
