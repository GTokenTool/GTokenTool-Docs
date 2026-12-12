---
description: "Choisir Raydium CLMM (liquidité concentrée) sur la page unifiée de création de liquidité ; frais de service de 0.08 SOL par pool."
---

# Solana : ajouter de la liquidité stablecoin (CLMM)

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/liquidityManagement/CreatePool)** <!-- tool-cta -->

L’outil de **création de pool de liquidité** de GTokenTool réunit la création de pools sur plusieurs plateformes dans une seule page : connectez le portefeuille, choisissez le type de pool « **Pool stable CLMM** », renseignez la paire et les quantités (ou le prix), puis signez pour envoyer la transaction on-chain. L’entrée en production est unifiée sur [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) ; cette page ne détaille que le parcours **Pool stable CLMM**. Les frais de service de la plateforme sont de **0.08 SOL / pool** (facturés une fois à la création). S’y ajoutent on-chain les frais de création de pool et le rent de compte de la plateforme de trading : environ **0.15 SOL** côté officiel, avec une réserve conseillée d’environ **0.25 SOL**. Raydium **CLMM** (liquidité concentrée). Adapté à la fourniture de liquidité autour d’une plage de prix définie ; les pools mono-token sont pris en charge (vous ne déposez que le token cible).

## Tutoriel vidéo

{% embed url="https://youtu.be/cGobK9dgxZ4" %}

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), connecté à **Solana Mainnet**.
2. Prévoir dans le portefeuille les frais de service de **0.08 SOL / pool** et les frais de création on-chain décrits ci-dessous ; gardez aussi un peu de SOL pour les frais de réseau.
3. Le **token cible** à mettre en pool (SPL fongible ou Token-2022 ; les NFT ne peuvent pas créer de pool) et un solde du token de cotation.
4. Les frais de création officiels CLMM sont d’environ **0.15 SOL** ; prévoyez au total un ordre de **0.25 SOL** + 0.08 de frais de plateforme, selon la page.
5. Une connexion stable (utilisez un VPN / accélérateur si nécessaire).

## Étapes

### 1. Ouvrir la page de création de liquidité et connecter le portefeuille

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

En haut à droite, vérifiez que la langue est le chinois et le réseau **Solana Mainnet**, puis cliquez sur « Connect » pour connecter le portefeuille qui détient les tokens.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-clmm-stable.png" alt="CreatePool CLMM à l'état vide"><figcaption><p>Créer un pool de liquidité · Raydium CLMM pool stable (frais : 0.08 SOL par création de pool)</p></figcaption></figure>

### 2. Choisir le type de pool « Pool stable CLMM »

Dans les types de pool en haut de page, sélectionnez **Pool stable CLMM**. Chaque option correspond à un DEX / contrat de pool différent, et les positions ne sont pas interchangeables.

CLMM demande de renseigner le **prix initial** et la quantité à déposer, et de bien comprendre la plage de prix : vous ne percevez des frais que tant que le prix reste dans votre plage.

### 3. Choisir la paire et renseigner les paramètres

* **Prix initial** : la valeur d’un token cible en token de cotation
* **Quantité déposée** : à déposer selon les indications de la page ; le pool mono-token permet de ne déposer que le token cible
* **Niveau de frais** : choisissez parmi les niveaux proposés sur la page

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

### Q : Qu’est-ce qu’un pool mono-token ?

**R :** Il permet de ne déposer d’abord que le token cible en délimitant une plage de prix ; l’autre côté se constitue au fil des échanges. Cela mobilise moins de capital, mais dépend du maintien du prix dans la plage.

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

