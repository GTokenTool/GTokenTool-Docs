---
description: "Aide pour créer et retirer de la liquidité sur Orca, via l’interface officielle ou GTokenTool."
---

# Orca : ajouter / retirer de la liquidité

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/liquidityManagement/CreatePool)** <!-- tool-cta -->

Orca est l’un des principaux DEX de Solana. Vous pouvez ajouter de la liquidité sur l’interface officielle d’Orca, ou choisir **Orca** dans [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) de GTokenTool.

## Prérequis

1. Un portefeuille Solana ; prévoyez les frais de plateforme (GTokenTool : **0.08 SOL par pool**) et les frais de compte et de réseau côté Orca.
2. Des soldes du token cible et du token de cotation ; comprenez le sens des paramètres de pool stable / liquidité concentrée.

## Étapes

### Recommandé : GTokenTool

1. Ouvrez [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Choisissez **Orca**.
3. Renseignez le prix initial et les quantités à déposer selon la page → signez. Voir [Créer un pool Orca](../liquidity-management/orca-create-stable-liquidity.md).

### Interface officielle (complément)

1. Ouvrez l’entrée Liquidité / Pools de [https://www.orca.so](https://www.orca.so) (les anciens documents mentionnent souvent `orca.so/create-pool`) et connectez le portefeuille. Renseignez les informations du token :

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption></figcaption></figure>

2. Choisissez la paire et le type de pool, puis saisissez les quantités ou la fourchette de prix.

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption></figcaption></figure>

3. Confirmez la transaction et conservez les informations de position. Vous les retrouverez dans Liquidité / Portfolio :

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption></figcaption></figure>

4. Pour retirer, réduisez la liquidité ou fermez la position depuis la page de la position, en vous fiant à la confirmation du portefeuille.

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## Questions fréquentes

### Q: Peut-on utiliser un pool Raydium à la place ?

**A:** Non. Les positions de DEX différents ne sont pas interchangeables : pour retirer, il faut choisir la bonne plateforme.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
