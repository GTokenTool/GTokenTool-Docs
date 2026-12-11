---
description: "Ajouter de la liquidité sur Uniswap V3 d’Arbitrum : régler les frais, la plage de prix et confirmer la position."
---

# Arbitrum : ajouter de la liquidité

Arbitrum est un Layer 2 d’Ethereum, avec un gas moins cher que le mainnet. Uniswap est déployé en V3 sur Arbitrum ; ce tutoriel crée une position de liquidité concentrée avec Uniswap V3.

## Prérequis

1. Un portefeuille EVM ([tutoriel d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), configuré sur Arbitrum One.
2. De l’ETH dans le portefeuille pour payer le gas sur Arbitrum, ainsi que les deux tokens à déposer dans le pool.
3. La paire, le palier de frais et la plage de prix choisis.
4. Les tokens avec mécanismes (dividendes, taxe de transfert, etc.) ne doivent pas aller dans un pool Uniswap V3 : utilisez SushiSwap V2 à la place.

## Étapes

### 1. Connecter le portefeuille et ouvrir les pools V3

Ouvrez la [page d’échange Uniswap](https://app.uniswap.org/swap?chain=arbitrum), basculez le réseau du portefeuille sur Arbitrum, connectez le portefeuille, puis ouvrez la page des pools V3.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-swap-page.png" alt=""><figcaption><p>Se connecter au réseau Arbitrum</p></figcaption></figure>

### 2. Créer une position

Cliquez sur « New Position » et sélectionnez les deux tokens pour lesquels vous fournissez de la liquidité.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-create-pair.png" alt=""><figcaption><p>Créer une position</p></figcaption></figure>

### 3. Renseigner la plage de prix

Définissez Min Price et Max Price. Plus la plage est étroite, plus le capital est efficace, mais plus le prix en sort facilement.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-price-range.png" alt=""><figcaption><p>Définir la plage de prix</p></figcaption></figure>

### 4. Choisir le palier de frais

0,05 % convient aux paires de stablecoins, 0,3 % aux actifs classiques et 1 % aux actifs de niche.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-fee-tier.png" alt=""><figcaption><p>Choisir les frais</p></figcaption></figure>

### 5. Saisir les quantités des deux côtés

Renseignez les quantités des deux tokens comme indiqué à l’écran, puis vérifiez le ratio et l’estimation de la position.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-deposit-amounts.png" alt=""><figcaption><p>Saisir les quantités</p></figcaption></figure>

### 6. Approuver et envoyer

Le premier usage d’un token nécessite une approbation ; confirmez ensuite l’ajout dans le portefeuille. En cas de succès, le NFT de position apparaît sur la page des pools.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-review-deposit.png" alt=""><figcaption><p>Confirmer l’ajout</p></figcaption></figure>

Le retrait de liquidité se fait dans la gestion des positions, sur la même page des pools.

## Résultat et points importants

* Sur Arbitrum, Uniswap n’existe qu’en V3, sans V2 ; si vous avez besoin du mécanisme V2, utilisez SushiSwap V2.
* Une position V3 est un NFT : lorsque le prix sort de la plage, elle cesse de générer des frais et peut ne conserver qu’un seul des deux actifs.
* Les tokens avec dividendes, taxe de transfert ou autre mécanisme ne doivent pas aller en V3 : ils risquent de ne pas fonctionner.
* L’ajout, l’approbation et le retrait coûtent tous du gas sur Arbitrum : vérifiez le réseau et l’adresse du contrat avant de valider.

## Questions fréquentes

### Q : Pourquoi Uniswap V2 n’est-il pas disponible sur Arbitrum ?

**R :** Uniswap n’a déployé que la V3 sur Arbitrum. Si vous avez besoin du mode d’ajout de liquidité V2, utilisez un DEX qui le prend en charge, comme SushiSwap V2.

### Q : Comment définir la plage de prix ?

**R :** Selon votre anticipation de prix. Plus la plage est étroite, plus le capital est efficace, mais la position cesse de générer des frais dès que le prix en sort ; plus elle est large, moins vous avez à intervenir, mais l’efficacité du capital baisse.

### Q : Le NFT subsiste-t-il après le retrait du pool ?

**R :** Le NFT de position V3 peut subsister, mais il s’affiche comme inactif et ne génère plus de frais.

### Q : Peut-on ajouter un token avec dividendes ?

**R :** Ce n’est pas recommandé. Uniswap V3 ne convient qu’aux tokens standards ; un token avec mécanismes doit utiliser un pool V2.

## Se connecter à GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Le prix des actifs virtuels est très volatil ; négocier des actifs virtuels comporte un risque important. **Investissez avec prudence.**
