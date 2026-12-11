---
description: "Ajouter ou retirer une position dans la liquidité concentrée d’Uniswap V3 : régler les frais et la plage de prix."
---

# Uniswap V3 : ajouter / retirer de la liquidité

Uniswap V3 utilise la « liquidité concentrée » : vous pouvez fournir de la liquidité uniquement dans une plage de prix donnée. Le capital est plus efficace qu’en V2, mais si le prix sort de la plage, votre position cesse de générer des frais. Les tokens dotés de mécanismes comme les dividendes ou la taxe de transfert ne peuvent aller qu’en V2, jamais en V3.

## Prérequis

1. Un portefeuille EVM ([tutoriel d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), configuré sur le réseau concerné.
2. Le token natif dans le portefeuille pour payer le gas, ainsi que les deux tokens à déposer dans le pool.
3. La paire, le palier de frais et la plage de prix choisis.
4. Les tokens avec mécanismes (dividendes, taxe de transfert, etc.) ne doivent pas aller dans un pool V3.

## Étapes

### 1. Ouvrir les pools et créer une position

Cliquez sur « Pools » → « + New Position », puis choisissez deux tokens.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-position.png" alt=""><figcaption><p>Créer une position V3</p></figcaption></figure>

### 2. Choisir le palier de frais

0,05 % convient aux paires de stablecoins, 0,3 % aux actifs classiques et 1 % aux actifs de niche. Plus les frais sont élevés, plus chaque échange rapporte, mais les volumes ont tendance à diminuer.

### 3. Définir la plage de prix

Min Price est le prix plancher, Max Price le prix plafond et Current Price le prix de marché actuel. Plus la plage est étroite, plus le capital est efficace, mais plus le prix en sort facilement et la position cesse de générer des frais.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-price-range.png" alt=""><figcaption><p>Définir la plage de prix</p></figcaption></figure>

### 4. Saisir les quantités et approuver

Le premier apport de liquidité pour un token donné nécessite une approbation. Avec l’USDT par exemple, cliquez sur « Approve USDT », puis, une fois l’approbation confirmée, sur « Add ».

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-deposit-amounts.png" alt=""><figcaption><p>Approuver et saisir les quantités</p></figcaption></figure>

### 5. Confirmer l’ajout

Cliquez de nouveau sur « Add » pour confirmer et attendez la confirmation on-chain. En cas de succès, la position apparaît sur la page des pools.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-review.png" alt=""><figcaption><p>Confirmer l’ajout de liquidité</p></figcaption></figure>

### 6. Consulter le reçu de position

Cliquez sur « In range » pour voir le NFT qui représente la position. Il affiche la paire, les frais, l’ID et la plage de prix.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-position-nft.png" alt=""><figcaption><p>NFT de position V3</p></figcaption></figure>

### 7. Retirer de la liquidité

Sur la page des pools, cliquez sur « Remove Liquidity » et saisissez la quantité à retirer ; pour tout retirer, cliquez sur `Max`, puis sur « Remove ».

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-modal.png" alt=""><figcaption><p>Retirer de la liquidité</p></figcaption></figure>

Confirmez une nouvelle fois et attendez la confirmation on-chain. Après le retrait, le NFT de position subsiste, mais il s’affiche comme Inactive (inactif) sur Uniswap.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-review.png" alt=""><figcaption><p>Confirmer le retrait</p></figcaption></figure>

## Résultat et points importants

* Une position V3 est un NFT qui représente votre liquidité sur une plage de prix donnée ; après un retrait, le NFT peut subsister, mais son statut devient inactif.
* Le V3 ne prend pas en charge les contrats complexes de dividendes LP ou de dividendes aux détenteurs : il n’accepte que les tokens standards. Un token avec des mécanismes doit passer par le V2.
* Lorsque le prix sort de la plage, la position cesse de générer des frais et peut ne conserver qu’un seul des deux actifs : il faut alors ajuster la plage vous-même.
* Les pools V3 se verrouillent difficilement sur les plateformes de lock tierces, contrairement au V2 : vérifiez ce point avant de vous engager sur de la liquidité de long terme.
* Sur Arbitrum, Uniswap n’existe qu’en V3 ; si vous avez besoin du mécanisme V2, utilisez SushiSwap V2.

## Questions fréquentes

### Q : Comment choisir entre V3 et V2 ?

**R :** Pour un token standard, avec l’objectif d’une meilleure efficacité du capital, choisissez le V3 ; pour un token avec dividendes, taxe de transfert ou autre mécanisme, choisissez le V2.

### Q : Une plage de prix étroite est-elle toujours préférable ?

**R :** Plus la plage est étroite, plus le capital est efficace, mais plus le prix en sort vite et la position cesse de générer des frais. Réglez-la selon votre anticipation de prix, pas uniquement en visant le rendement maximal.

### Q : Pourquoi le NFT de position est-il toujours visible après un retrait ?

**R :** La position V3 est un NFT. Après le retrait de la liquidité, le NFT peut subsister, mais Uniswap le marque comme inactif : il ne génère plus de frais.

### Q : Peut-on verrouiller un pool V3 ?

**R :** Les plateformes de lock tierces ne prennent que partiellement en charge le V3. Pour un engagement de verrouillage long terme, créez d’abord le pool en V2, puis utilisez un outil de verrouillage.

### Q : Pourquoi un token avec dividendes ne peut-il pas aller en V3 ?

**R :** Le V3 n’accepte que l’ERC-20 standard ; les mécanismes de dividendes ou de taxe de transfert peuvent ne pas fonctionner dans un pool V3, voire faire échouer la transaction.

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
