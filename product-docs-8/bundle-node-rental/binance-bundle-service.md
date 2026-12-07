---
description: Appelez l’endpoint bundle Binance de GTokenTool avec txs et maxBlockNumber.
icon: book
---

# Guide d’intégration du service Bundle Binance

GTokenTool propose un service de bundle proche de Jito sur Solana. Ajoutez un tip, envoyez plusieurs transactions dans le même bundle et réduisez le risque de sandwich bots. Chaque hash coûte 0.001 BNB.

## Avant de commencer

1. Wallet capable de signer des raw transactions sur BNB Chain.
2. Assez de BNB pour le tip (0.001 BNB par transaction du bundle) plus le gas.
3. Adresse de frais : `0x3Dc20503e9E423201685AeE8687c94b6C4f8D846`.

## Paramètres

Endpoint : https://bundle.gtokentool.com/sendBundleWithoutKey

| Paramètre      | Requis | Type      | Notes                                                        |
| -------------- | ------ | --------- | ------------------------------------------------------------ |
| txs            | Oui    | \[]string | Raw tx signées ; la première paie les frais (0.001 BNB / tx) |
| maxBlockNumber | Oui    | uint64    | Au plus 100 blocs devant                                     |

## Étapes

1. Signez d’abord le tip.
2. Ajoutez les autres raw transactions (max 50).
3. Définissez maxBlockNumber.
4. Envoyez un POST.

Page d’intégration API : pas de captures d’écran produit.

## Rejoindre GTokenTool

* **Communauté Telegram**: [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)**: [Suivre les actus](https://x.com/gtokentool)
* **Documentation**: [Lire sur GitBook](https://docs.gtokentool.com/fr)
* **Open source**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo**: [Chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et les trader comporte un risque important. **Investissez avec prudence.**
