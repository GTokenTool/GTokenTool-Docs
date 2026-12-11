---
description: "Cetus sur Sui : créer un pool CLMM et injecter la liquidité initiale."
---

# Guide : créer un pool de liquidité sur Cetus et y ajouter de la liquidité (Sui)

Cetus est l’un des principaux échanges décentralisés (DEX) de l’écosystème Sui : il reprend le mécanisme d’Uniswap V3 et repose sur le protocole CLMM (market maker à liquidité concentrée). Ce guide détaille le parcours complet de création d’un pool et d’injection de la liquidité initiale sur Cetus.

À noter : Cetus ne permet pas de créer de pool AMM, uniquement des pools CLMM.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) et sauvegardez-le : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Prévoyez assez de SUI dans le portefeuille pour payer le gas.
3. Préparez les deux tokens de la paire et vérifiez que le solde suffit à injecter la liquidité initiale.

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## Étapes

### 1. Connectez le wallet

Ouvrez le site officiel de Cetus : [https://app.cetus.zone/](https://app.cetus.zone/) et cliquez sur « Connecter le wallet » en haut à droite.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

Sélectionnez l’application de portefeuille que vous utilisez :

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

Une fois connecté, votre adresse s’affiche en haut à droite. Cliquez sur **Earn** → **Pools** en haut à gauche, ou ouvrez directement [https://app.cetus.zone/pools](https://app.cetus.zone/pools) :

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. Accédez à la page de création de pool

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. Choisissez la paire

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

Pour modifier la paire : cliquez sur le token à changer pour en choisir un autre, ou saisissez l’adresse du token pour le rechercher. L’exemple utilise SUI et GToken (un token créé par l’utilisateur).

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

Une fois la sélection terminée, cliquez sur continue pour passer à l’étape suivante :

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. Choisissez le montant du dépôt et versez les tokens dans le pool

Indiquez le montant du dépôt : ces tokens seront versés au pool au moment de la création.

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

Cliquez sur créer :

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

Vérifiez les informations du pool que vous venez de définir, puis cliquez sur le bouton une fois le contrôle terminé :

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

La fenêtre de confirmation de transaction du portefeuille s’ouvre alors :

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

Après confirmation de la transaction, le pool est créé et la liquidité ajoutée :

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. Retrouvez le pool nouvellement créé

Revenez à la page de la première étape, saisissez l’adresse du token et cliquez sur « Tous les pools ». L’interface de Cetus met généralement environ 3 minutes à afficher un nouveau pool :

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Vous pouvez consulter les informations du pool que vous venez de créer :

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## Résultat et points importants

* Une fois la transaction confirmée, le pool est créé et la liquidité est injectée au moment de la confirmation.
* Cetus ne crée que des pools CLMM ; pour un pool AMM, utilisez une autre plateforme.
* Un nouveau pool peut mettre environ 3 minutes à apparaître dans l’interface : c’est normal.
* Ce parcours se déroule sur la plateforme tierce Cetus : le gas et les règles de création suivent les indications affichées par Cetus.

## Questions fréquentes

### Q : Pourquoi est-il impossible de créer un pool AMM ?

**R :** Cetus ne prend en charge que les pools CLMM à liquidité concentrée, pas les pools AMM classiques. Pour un pool AMM, utilisez une plateforme qui le permet.

### Q : Le pool n’apparaît pas dans l’interface après la création ?

**R :** L’interface de Cetus a environ 3 minutes de latence : patientez un peu, puis relancez la recherche sur l’adresse du token.

### Q : Le montant du dépôt entre-t-il immédiatement dans le pool ?

**R :** Oui. À la confirmation de la transaction de création, les tokens du montant indiqué sont versés au pool.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les dernières annonces](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre purement indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou opération promotionnelle présenté sur sa plateforme. Le prix des actifs virtuels est extrêmement volatil ; investir et négocier des actifs virtuels comporte des risques majeurs. **Investissez avec prudence.**
