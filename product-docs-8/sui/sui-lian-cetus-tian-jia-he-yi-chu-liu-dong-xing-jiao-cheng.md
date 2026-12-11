---
description: "Cetus sur Sui : ajouter ou retirer de la liquidité dans un pool existant."
---

# Guide : ajouter et retirer de la liquidité sur Cetus (Sui)

Ce guide montre comment ajouter ou retirer de la liquidité dans un pool existant sur Cetus. Avant de commencer, vérifiez que le portefeuille est connecté au bon réseau et que son solde couvre le gas.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) et sauvegardez-le : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Passez le portefeuille sur le mainnet et prévoyez assez de SUI pour payer le gas.
3. Préparez les tokens à déposer en liquidité, ou disposez déjà d’une position dans le pool.

## Étapes

### 1. Consultez le pool

Ouvrez [https://app.cetus.zone/pools](https://app.cetus.zone/pools) :

{% embed url="https://app.cetus.zone/pools" %}

Saisissez l’adresse du token concerné et cliquez sur « Tous les pools » :

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Le pool créé s’affiche ; cliquez sur la ligne pour ouvrir la page de détail du pool :

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (468).png" alt=""><figcaption></figcaption></figure>

### 2. Ajoutez de la liquidité

Le slippage par défaut suffit généralement. Choisissez le montant de liquidité à ajouter, cliquez sur l’ajout de liquidité, puis confirmez la transaction dans la fenêtre du portefeuille : l’ajout est terminé.

<figure><img src="../.gitbook/assets/en-sui3-cetus-add-amounts.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (470).png" alt=""><figcaption></figcaption></figure>

### 3. Retirez de la liquidité

Le slippage par défaut suffit généralement ; vous pouvez retirer une quantité précise (le nombre de tokens à récupérer) ou un pourcentage.

Une fois la sélection faite, cliquez sur le bouton en bas de la page et confirmez la transaction dans le portefeuille : le retrait est terminé.

<figure><img src="../.gitbook/assets/image (471).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (472).png" alt=""><figcaption></figcaption></figure>

## Résultat et points importants

* Après confirmation dans le portefeuille, l’ajout ou le retrait est immédiatement enregistré on-chain ; la page du pool sur Cetus affiche l’évolution de la position.
* Vérifiez que le réseau du portefeuille correspond à celui du pool et que le solde couvre le gas.
* Ce parcours se déroule sur la plateforme tierce Cetus : le slippage, les niveaux de frais et les règles suivent les indications affichées par Cetus.
* Avant de retirer de la liquidité, vérifiez la quantité ou le pourcentage : une transaction confirmée on-chain ne peut pas être annulée.

## Questions fréquentes

### Q : Que faire si l’ajout de liquidité échoue ?

**R :** Les causes courantes sont un solde insuffisant, un réseau différent ou un slippage trop bas. Complétez le solde, changez de réseau ou augmentez un peu le slippage, puis réessayez.

### Q : Peut-on retirer seulement une partie de la liquidité ?

**R :** Oui. Le retrait peut se faire sur une quantité précise ou en pourcentage.

### Q : Pourquoi la quantité de tokens reçue diffère-t-elle de l’estimation ?

**R :** Le prix du pool et le slippage influencent le résultat : le montant réellement reçu est celui de la transaction on-chain.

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
