---
description: "Ajouter ou retirer de la liquidité V2 sur PancakeSwap : connecter le portefeuille, choisir la paire, approuver et retirer le pool."
---

# PancakeSwap : ajouter / retirer de la liquidité

PancakeSwap est le DEX le plus utilisé sur BSC. Ce tutoriel suit le parcours V2 standard : former une paire entre votre token et un token de base comme BNB ou USDT, puis y ajouter de la liquidité. Le retrait du pool se fait sur la même page de liquidité.

## Prérequis

1. Un portefeuille EVM ([tutoriel d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), configuré sur BSC.
2. Un peu de BNB dans le portefeuille pour payer le gas, ainsi que les deux tokens à déposer dans le pool.
3. L’adresse du contrat du token. Vérifiez-la pour éviter un faux token portant le même nom.
4. Une idée du prix initial : sur un pool V2, le prix découle du ratio des quantités déposées de part et d’autre.
5. Les tokens avec taxe de transfert, dividendes ou limitation par adresse ne peuvent aller que dans un pool V2, jamais en V3.

## Étapes

### 1. Connecter le portefeuille

Rendez-vous sur PancakeSwap : [https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc), puis cliquez sur « Connecter le portefeuille » en haut à droite.

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>Ouvrir PancakeSwap</p></figcaption></figure>

Choisissez MetaMask et confirmez dans le portefeuille.

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>Choisir le portefeuille</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>Connexion réussie</p></figcaption></figure>

### 2. Ouvrir la page de liquidité et choisir V2

Dans le menu, ouvrez « Gagner » → « Fermes / Liquidité », ou accédez directement à la [page des positions de liquidité](https://pancakeswap.finance/liquidity/positions).

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>Accéder à la liquidité</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>Page des positions de liquidité</p></figcaption></figure>

Cliquez sur « Ajouter de la liquidité ».

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>Ajouter de la liquidité</p></figcaption></figure>

### 3. Choisir la paire

Sélectionnez deux tokens : en général BNB ou USDT à gauche, et votre propre token à droite.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>Choisir la paire</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>Rechercher votre token</p></figcaption></figure>

Une fois la paire choisie, sélectionnez bien « Ajouter de la liquidité V2 ». Le V3 ne convient qu’aux tokens standards ; un token avec des mécanismes doit passer par le V2.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>Choisir V2</p></figcaption></figure>

### 4. Saisir les quantités, approuver et ajouter

Indiquez les quantités des deux tokens selon votre plan. Leur ratio fixe le prix initial : par exemple, 1000 USDT + 1000 tokens donnent un prix de lancement de 1 U.

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>Saisir les quantités des deux côtés</p></figcaption></figure>

Approuvez successivement l’USDT puis votre token.

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>Approuver le token</p></figcaption></figure>

Une fois l’approbation confirmée, cliquez sur « Ajouter » et validez dans le portefeuille. De retour sur la page de liquidité, les informations du pool s’affichent.

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>Ajout terminé</p></figcaption></figure>

### 5. Retirer de la liquidité (fermer le pool)

Sur la page de liquidité, retrouvez votre position et cliquez sur « Gérer cette paire ».

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>Gérer la position</p></figcaption></figure>

Cliquez sur « Retirer ».

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>Retirer de la liquidité</p></figcaption></figure>

Choisissez la part à retirer : 50 % pour la moitié, `Max` pour la totalité.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>Choisir la part à retirer</p></figcaption></figure>

Cliquez sur « Approuver » et validez dans le portefeuille.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>Approbation</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>Confirmation dans le portefeuille</p></figcaption></figure>

Cliquez de nouveau sur « Retirer » et validez la transaction étape par étape pour récupérer votre liquidité. De retour sur la page de liquidité, la position aura disparu.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>Confirmer le retrait</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>En attente de confirmation on-chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>Terminé</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>Confirmation dans le portefeuille</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>Position retirée</p></figcaption></figure>

## Résultat et points importants

* Une fois le pool créé, vous recevez des tokens LP qui vous font percevoir, au prorata de votre part, les frais de la paire.
* Vous ne pouvez retirer que votre propre part : la liquidité apportée par les autres reste intacte.
* N’envoyez jamais de tokens directement à l’adresse du pool ; pour ajouter de la liquidité, passez par « Ajouter de la liquidité ».
* Plus le pool est profond, plus les échanges sont fluides. Sur PancakeSwap, une transaction ne peut généralement pas dépasser 25 % des réserves du pool ; avec un pool trop petit, le message « liquidité insuffisante » apparaît vite.
* Les tokens avec taxe de transfert, dividendes ou callback ne peuvent aller qu’en V2 ; en V3, ils risquent de ne pas fonctionner.

## Questions fréquentes

### Q : Combien faut-il déposer pour un premier pool ?

**R :** Aucun minimum imposé : tout dépend de votre tokenomics et de votre plan de prix. En pratique, prévoyez au moins 300 U ou 1 BNB de liquidité pour que les échanges restent fluides.

### Q : Que signifie le message « liquidité insuffisante » ?

**R :** Le pool est trop petit et le montant de la transaction dépasse la part qu’il peut absorber. Réduisez le montant ou ajoutez de la liquidité pour agrandir le pool.

### Q : Peut-on retirer la liquidité des autres en fermant le pool ?

**R :** Non. Vous ne retirez que les tokens LP que vous détenez ; la part des autres participants n’est pas affectée.

### Q : Peut-on envoyer des tokens directement à l’adresse du pool ?

**R :** Non. Un transfert direct sera exploité par les bots d’arbitrage. La bonne méthode est de passer par « Ajouter de la liquidité » sur PancakeSwap.

### Q : Comment choisir entre V2 et V3 ?

**R :** Les tokens avec taxe de transfert, dividendes ou autre mécanisme ne peuvent aller qu’en V2 ; le V3 ne convient pour l’instant qu’aux tokens standards.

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
