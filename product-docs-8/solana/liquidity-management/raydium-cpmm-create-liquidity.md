---
description: "Choisir Raydium CPMM sur la page unifiée de création de liquidité, sans OpenBook et avec prise en charge de Token-2022 ; frais de service de 0.08 SOL par pool."
---

# Raydium CPMM : créer de la liquidité (ajouter un pool)

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/liquidityManagement/CreatePool)** <!-- tool-cta -->

L’outil de **création de pool de liquidité** de GTokenTool réunit la création de pools sur plusieurs plateformes dans une seule page : connectez le portefeuille, choisissez le type de pool « **CPMM** », renseignez la paire et les quantités (ou le prix), puis signez pour envoyer la transaction on-chain. L’entrée en production est unifiée sur [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) ; cette page ne détaille que le parcours **CPMM**. Les frais de service de la plateforme sont de **0.08 SOL / pool** (facturés une fois à la création). S’y ajoutent on-chain les frais de création de pool et le rent de compte de la plateforme de trading : comptez un ordre de grandeur d’environ **0.26–0.28 SOL** de coût de création on-chain (hors frais de réseau) ; la page fait foi. Raydium **CPMM** (produit constant, nouveau pool standard). La page précise que Raydium facture environ **0.2 SOL** pour la création d’un nouveau CPMM (comptes on-chain et gas inclus, selon la page).

## Tutoriel vidéo

{% embed url="https://youtu.be/LuwCsEjAEJg" %}

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), connecté à **Solana Mainnet**.
2. Prévoir dans le portefeuille les frais de service de **0.08 SOL / pool** et les frais de création on-chain décrits ci-dessous ; gardez aussi un peu de SOL pour les frais de réseau.
3. Le **token cible** à mettre en pool (SPL fongible ou Token-2022 ; les NFT ne peuvent pas créer de pool) et un solde du token de cotation.
4. En plus des 0.08 SOL de frais de plateforme, les frais de création on-chain CPMM sont d’environ **0.26–0.28 SOL** (la page mentionne aussi l’ordre de 0.2 SOL côté officiel) : prévoyez selon le montant affiché avant soumission.
5. Une connexion stable (utilisez un VPN / accélérateur si nécessaire).

## Étapes

### 1. Ouvrir la page de création de liquidité et connecter le portefeuille

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

En haut à droite, vérifiez que la langue est le chinois et le réseau **Solana Mainnet**, puis cliquez sur « Connect » pour connecter le portefeuille qui détient les tokens.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-cpmm.png" alt="CreatePool CPMM à l'état vide"><figcaption><p>Créer un pool de liquidité · Raydium CPMM (frais : 0.08 SOL par création de pool)</p></figcaption></figure>

### 2. Choisir le type de pool « CPMM »

Dans les types de pool en haut de page, sélectionnez **CPMM**. Chaque option correspond à un DEX / contrat de pool différent, et les positions ne sont pas interchangeables.

CPMM **ne nécessite pas** d’ID de marché OpenBook, coûte généralement moins cher que l’ancien parcours avec création manuelle du marché et convient mieux à Token-2022.

### 3. Choisir la paire et renseigner les paramètres

* **Quantité du token de base** : la quantité du token cible
* **Quantité du token de cotation** : la quantité côté valorisation (SOL, etc.)
* **Prix initial** : estimé automatiquement à partir du ratio des quantités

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

