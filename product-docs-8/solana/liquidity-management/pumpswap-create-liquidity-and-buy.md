---
description: "Choisir PumpSwap sur la page unifiée de création de liquidité pour créer un pool ; frais de service de 0.08 SOL par pool, environ 0.01 SOL on-chain."
---

# PumpSwap : créer la liquidité et acheter

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/liquidityManagement/CreatePool)** <!-- tool-cta -->

L’outil de **création de pool de liquidité** de GTokenTool réunit la création de pools sur plusieurs plateformes dans une seule page : connectez le portefeuille, choisissez l’onglet de plateforme « **PumpSwap** », renseignez la paire et les quantités (ou le prix), puis signez pour envoyer la transaction on-chain. L’entrée en production est unifiée sur [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) ; cette page ne détaille que le parcours **PumpSwap**. Les frais de service de la plateforme sont de **0.08 SOL / pool** (facturés une fois à la création). S’y ajoutent on-chain les frais de création de pool et le rent de compte de la plateforme de trading : un ordre de grandeur d’environ **0.01 SOL** de frais on-chain + les frais de réseau. Pool **PumpSwap**. Après la création, gérez les LP PumpSwap avec les outils de retrait, de destruction ou de retrait par lots.

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), connecté à **Solana Mainnet**.
2. Prévoir dans le portefeuille les frais de service de **0.08 SOL / pool** et les frais de création on-chain décrits ci-dessous ; gardez aussi un peu de SOL pour les frais de réseau.
3. Le **token cible** à mettre en pool (SPL fongible ou Token-2022 ; les NFT ne peuvent pas créer de pool) et un solde du token de cotation.
4. Les frais de création on-chain PumpSwap sont de l’ordre de **0.01 SOL**, auxquels s’ajoutent les **0.08 SOL** de la plateforme et les frais de réseau.
5. Une connexion stable (utilisez un VPN / accélérateur si nécessaire).

## Étapes

### 1. Ouvrir la page de création de liquidité et connecter le portefeuille

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

En haut à droite, vérifiez que la langue est le chinois et le réseau **Solana Mainnet**, puis cliquez sur « Connect » pour connecter le portefeuille qui détient les tokens.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-pumpswap.png" alt="CreatePool PumpSwap à l'état vide"><figcaption><p>Créer un pool de liquidité · PumpSwap (frais : 0.08 SOL par création de pool)</p></figcaption></figure>

### 2. Choisir l’onglet de plateforme « PumpSwap »

Dans les types de pool en haut de page, sélectionnez la plateforme **PumpSwap** (en production, il s’agit d’un onglet de plateforme distinct, sans libellé « AMM PumpSwap »). Chaque plateforme correspond à un DEX / contrat de pool différent, et les positions ne sont pas interchangeables.

Renseignez les quantités de token de base et de token de cotation selon la page, puis conservez les informations du pool et des LP après la création. Si l’ancienne documentation mentionnait une capacité groupée « créer et acheter », fiez-vous aux boutons et options réellement proposés par CreatePool en production (ne saisissez pas de clé privée lorsque le portefeuille n’est pas connecté).

### 3. Choisir la paire et renseigner les paramètres

* **Quantité du token de base** : la quantité du token cible
* **Quantité du token de cotation** : la quantité côté valorisation
* **Prix initial** : déterminé par le ratio des quantités, à vérifier avant de signer

### 4. Vérifier les frais, créer et signer

La ligne de frais affiche les frais de service de la plateforme (**0.08 SOL / pool**). Après avoir vérifié le prix initial et les quantités, cliquez sur le bouton de création / confirmation et signez dans le portefeuille.

{% hint style="warning" %}
La création forme immédiatement un pool échangeable. Pour un premier essai, n’engagez que des fonds dont vous pouvez assumer la perte ; si un Token-2022 comporte une extension non prise en charge, la page bloque avant la signature.
{% endhint %}

\### 5. Enregistrer les informations du pool

Une fois le pool créé, conservez l’**adresse du pool** et la signature de la transaction, vérifiez que le portefeuille a bien reçu les LP ou le NFT de position, puis envisagez d’ajouter de la liquidité ou de verrouiller / brûler.

## Résultats et points importants

* Frais de service de la plateforme : **0.08 SOL** par pool, plus les frais de création on-chain et les frais de réseau.
* Créer un pool ne verrouille pas définitivement : vous pouvez ensuite retirer avec [Retirer de la liquidité](remove-liquidity.md) ; pour prouver que la liquidité « ne peut pas être retirée », utilisez [Brûler la liquidité](burn-liquidity.md) ou [Créer un verrou](../lock/create-lock.md).
* Une position créée sur la plateforme A n’apparaît pas dans l’entrée de la plateforme B.

## Questions fréquentes

### Q : Combien coûte la création d’un pool de liquidité ?

**R :** La plateforme facture une fois **0.08 SOL / pool** de frais de service. S’y ajoutent les frais de création / rent on-chain du DEX choisi et les frais de réseau ; voir la section « Prérequis » de cette page et les indications en production.

### Q : Token-2022 est-il pris en charge ?

**R :** Les SPL fongibles et Token-2022 sont pris en charge, mais chaque plateforme de trading n’accepte que les extensions en liste blanche ; une extension non prise en charge est refusée avant la création. Les NFT (0 décimale, offre totale de 1) ne peuvent pas créer de pool.

### Q : Faut-il d’abord créer un ID de marché OpenBook ?

**R :** Avec **AMM V4**, il est créé automatiquement par le processus de création : inutile de renseigner un Market ID au préalable. CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca n’utilisent pas de marché OpenBook.

### Q : La création verrouille-t-elle définitivement les tokens ?

**R :** Non. Vous recevez des LP ou un NFT de position et pouvez retirer la liquidité ensuite. Seule la destruction des LP ou l’usage d’un outil de verrouillage limite la récupération.

### Q : Comment retirer plusieurs pools PumpSwap en une fois ?

**R :** Utilisez le [retrait de liquidité par lots](batch-remove-liquidity.md), à 0.001 SOL par position.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion présent sur cette plateforme. Les prix des actifs virtuels sont très volatils et le trading d’actifs virtuels comporte un risque élevé. **Investissez avec prudence.**
