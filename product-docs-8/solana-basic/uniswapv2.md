---
description: "Créer ou ajouter de la liquidité sur Uniswap V2 : définir les quantités des deux côtés, approuver puis confirmer."
---

# Uniswap V2 : ajouter / retirer de la liquidité

Uniswap V2 repose sur un modèle de teneur de marché automatisé (AMM) : vous déposez deux tokens dans un pool selon un certain ratio, recevez des tokens LP et percevez une part des frais de trading. Les tokens dotés de mécanismes comme les dividendes ou la taxe de transfert vont généralement dans un pool V2.

## Prérequis

1. Un portefeuille EVM ([tutoriel d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), configuré sur Ethereum.
2. De l’ETH dans le portefeuille pour payer le gas, ainsi que les deux tokens à déposer dans le pool.
3. L’adresse du contrat du token et le token de base (ETH, USDT ou un autre token standard).
4. Les quantités des deux côtés et le prix initial que vous visez.

## Étapes

### 1. Ouvrir la page d’ajout de liquidité Uniswap et connecter le portefeuille

Ouvrez : [https://app.uniswap.org/pool](https://app.uniswap.org/pool)

Cliquez sur « Pools », puis connectez le portefeuille.

<figure><img src="../.gitbook/assets/en-solb-uniswap-pools-page.png" alt=""><figcaption><p>Ouvrir la page des pools</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-uniswap-choose-wallet.png" alt=""><figcaption><p>Connecter le portefeuille</p></figcaption></figure>

### 2. Choisir un pool V2

<figure><img src="../.gitbook/assets/en-solb-uniswap-select-v2.png" alt=""><figcaption><p>Choisir V2</p></figcaption></figure>

### 3. Créer un pool ou ajouter de la liquidité V2

Une fois la page V2 ouverte, vous voyez les liquidités déjà ajoutées ; s’il n’y en a aucune, le message « Aucune liquidité trouvée » s’affiche.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-add.png" alt=""><figcaption><p>Créer une paire ou ajouter de la liquidité V2</p></figcaption></figure>

* **Créer une paire** : crée une nouvelle paire, à choisir pour un premier ajout de liquidité.
* **Importer un pool** : importe un pool existant.
* **Ajouter de la liquidité V2** : augmente la liquidité d’un pool déjà existant.

### 4. Choisir les tokens et définir le ratio de prix

Recherchez le token par son adresse de contrat et associez-le à l’ETH (ou à un autre token de base).

<figure><img src="../.gitbook/assets/en-solb-uniswap-token-address.png" alt=""><figcaption><p>Choisir un token par son adresse de contrat</p></figcaption></figure>

Saisissez les quantités des deux côtés. Leur ratio détermine le prix initial.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-amounts.png" alt=""><figcaption><p>Saisir les quantités des deux côtés</p></figcaption></figure>

### 5. Approuver et confirmer

Cliquez sur « Approuver » et validez l’approbation dans le portefeuille, puis cliquez sur « Fournir » et validez l’ajout de liquidité dans le portefeuille. Une fois les deux étapes terminées, les tokens LP arrivent dans votre portefeuille.

## Résultat et points importants

* Une fois le pool créé, vous recevez des tokens LP qui vous font percevoir, au prorata de votre part, les frais de la paire.
* Le premier ajout de liquidité pour un token donné nécessite une approbation ; les ajouts suivants avec le même token n’en demandent généralement pas.
* Le retrait vous rend les deux tokens selon le ratio du moment : les quantités peuvent différer de celles déposées, avec un risque de perte impermanente.
* Si le pool n’existe pas, le premier dépôt crée la paire ; vérifiez le ratio et le prix initial avant de valider.
* Chaque étape coûte du gas : contrôlez le montant et l’adresse du contrat dans le portefeuille avant d’envoyer.

## Questions fréquentes

### Q : Qu’est-ce qu’un pool de liquidité ?

**R :** Deux tokens verrouillés dans un smart contract, que les traders utilisent pour acheter et vendre ; les fournisseurs de liquidité perçoivent des frais au prorata de leur part.

### Q : Quelle différence entre Uniswap V2 et V3 ?

**R :** Le V2 couvre toute la plage de prix et accepte tous les tokens standards ; le V3 utilise la liquidité concentrée et ne convient qu’aux tokens standards. Un token avec des mécanismes doit passer par le V2.

### Q : Comment mes actifs évoluent-ils après l’ajout de liquidité ?

**R :** Les deux tokens entrent dans le pool et vous recevez des tokens LP. Leur valeur suit les prix ; au retrait, vous récupérez les deux actifs selon le ratio du moment, avec un risque de perte impermanente.

### Q : Comment la liquidité d’un pool est-elle calculée ?

**R :** Le V2 applique `x × y = k`. Le produit des réserves des deux côtés reste constant : chaque échange modifie le ratio et le prix.

### Q : Peut-on sortir à tout moment après avoir ajouté de la liquidité ?

**R :** Oui. Le retrait n’entraîne aucun frais de plateforme, seulement du gas ; vous récupérez les deux tokens selon le ratio du moment.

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
