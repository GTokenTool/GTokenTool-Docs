---
description: >-
  Intégrez l’API Bundle Binance/BSC de GTokenTool—similaire à Jito sur Solana,
  anti-MEV via tip, 0.001 BNB par hash.
icon: book
---

# Guide d’intégration du service Bundle Binance

GTokenTool propose un service similaire à Jito sur Solana. Il suffit d’ajouter un tip pour regrouper les transactions et aider à se protéger des bots sandwich. Chaque hash ne coûte que 0.001 BNB. Voici le tutoriel d’utilisation.

## Paramètres de la requête

Nous avons simplifié le payload. Envoyer une transaction bundle ne nécessite que deux paramètres—simple et rapide.

`txs` peut contenir jusqu’à 50 métadonnées de transaction.

`maxBlockNumber` peut être défini au maximum 100 blocs après le bloc actuel, et ne doit pas être inférieur au bloc actuel.

URL de la requête : https://bundle.gtokentool.com/sendBundleWithoutKey

| Paramètre      | Obligatoire | Format    | Exemple                   | Remarques                                                                                                                                                                                    |
| -------------- | ----------- | --------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| txs            | Oui         | string\[] | \["SIGNED\_RAW\_TX\_HEX"] | Métadonnées des raw tx signées Note : la première raw tx doit transférer vers notre adresse. Prix : 0.001 BNB par transaction. Adresse de frais : 0x3Dc20503e9E423201685AeE8687c94b6C4f8D846 |
| maxBlockNumber | Oui         | uint64    | 39177941                  | Numéro de bloc maximal jusqu’auquel ce bundle reste valide                                                                                                                                   |

### Exemple de requête <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
{
  "txs": ["SIGNED_RAW_TX_HEX"],
  "maxBlockNumber": 39177941
}
```

Envoyez ce JSON à l’endpoint ci-dessus avec `Content-Type: application/json`.

### Exemple de réponse <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**Succès**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**Erreur**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low"}}
```

1.FAQ : message `nonce too low`

Cause : lorsqu’une même adresse utilise plusieurs services de binding ensemble (par ex. approve + achat), chaque transaction doit avoir un nonce différent.

### 🤝 Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **🐦 Twitter (X)** : [Suivez nos actualités](https://x.com/gtokentool)
* **📚 Documentation officielle** : [Voir la doc GitBook](https://docs.gtokentool.com/fr)
* **💻 Open source** : [Dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Tutoriels vidéo** : [S’abonner sur YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Le prix des actifs virtuels est très volatil et leur trading comporte un risque élevé. **Investissez avec prudence.**
