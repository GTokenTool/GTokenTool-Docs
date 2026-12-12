---
description: "Aide pour ajouter et retirer de la liquidité sur les interfaces officielles Raydium standard / CPMM, avec la correspondance dans CreatePool de GTokenTool."
---

# Raydium V3 : ajouter / retirer de la liquidité

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/liquidityManagement/CreatePool)** <!-- tool-cta -->

Dans la documentation communautaire, « Raydium V3 » désigne souvent le parcours **des pools standard sans OpenBook à créer soi-même et à frais réduits (CPMM, etc.)**. Les libellés de boutons exacts dépendent de l’interface actuelle de Raydium ; sur GTokenTool, cela correspond aux options **CPMM** (et CLMM, etc.) de CreatePool.

## Tutoriel vidéo

{% embed url="https://youtu.be/AEkgk44asBI" %}

## Prérequis

1. Un portefeuille Solana ; le token doit respecter les exigences Raydium sur les autorités de gel / de mint (il faut souvent renoncer au gel).
2. Prévoyez les frais de création de pool (de l’ordre de **0.2 SOL** pour le CPMM officiel) et les frais de réseau ; GTokenTool facture en plus **0.08 SOL par pool**.
3. À savoir : certains outils tiers de sniper ou de dashboard ne prennent pas complètement en charge CPMM/CLMM.

## Étapes

### Recommandé : GTokenTool

1. Ouvrez [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Choisissez **CPMM** (produit constant standard) ou **CLMM**.
3. Renseignez la paire, les quantités et le prix → signez. Voir [Tutoriel Raydium CPMM](../liquidity-management/raydium-cpmm-create-liquidity.md) et [Tutoriel CLMM](../liquidity-management/raydium-clmm-create-liquidity.md).

### Ajout de liquidité sur l’interface officielle (complément)

1. Ouvrez [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) (ou l’entrée Liquidité de la navigation du site officiel) et connectez le portefeuille. Les paramètres en haut à droite permettent de changer de langue :

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. Choisissez créer → AMM standard / CPMM (pour la liquidité concentrée, choisissez CLMM, plus complexe à manipuler).

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Renseignez la quantité de tokens, la quantité de quote, l’heure de lancement et le prix initial → initialisez et confirmez dans le portefeuille.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

Pour l’heure de lancement, Raydium affiche généralement la correspondance entre UTC et le fuseau local :

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. Conservez les informations du pool affichées dans le message de succès.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### Retrait de liquidité

* Interface officielle : retrouvez le pool standard dans Portfolio / mes positions et retirez selon la proportion souhaitée.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* Ou utilisez [Retirer la liquidité](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) de GTokenTool.

Si une heure de lancement future est définie, la position peut rester invisible avant cette heure.

## Questions fréquentes

### Q: Quels avantages le V3/CPMM présente-t-il face à l’ancien V2 ?

**A:** Il n’est en général pas nécessaire de créer un Market ID à la main, la création de pool coûte moins cher et Token-2022 est plus facilement pris en charge. En contrepartie, certains outils anciens peuvent ne pas être adaptés.

### Q: Je n’ai pas renoncé à l’autorité de gel ?

**A:** Rendez-vous dans [Gestion des tokens](https://sol.gtokentool.com/zh-CN/Token/management) pour renoncer au gel, puis réessayez ; si l’échec persiste, videz le cache ou changez de réseau et recommencez.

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
