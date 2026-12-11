---
description: "Ajouter ou retirer de la liquidité sur SushiSwap : choisir la paire, les frais, approuver puis retirer le pool."
---

# SushiSwap : ajouter / retirer de la liquidité

SushiSwap est un échange décentralisé fondé sur un modèle de teneur de marché automatisé (AMM) : l’ajout et le retrait de liquidité se font depuis la même entrée « Pools ». Ce tutoriel suit le parcours complet d’une position de type V2.

## Prérequis

1. Un portefeuille EVM ([tutoriel d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)).
2. Le token natif dans le portefeuille pour payer le gas, ainsi que les deux tokens à déposer dans le pool.
3. Le réseau et la paire vérifiés. SushiSwap est déployé sur plusieurs chaînes : avec le mauvais réseau, le pool est introuvable.
4. L’adresse du contrat du token et le token de base, pour éviter un faux token portant le même nom.

## Étapes

### 1. Ouvrir les pools et connecter le portefeuille

Rendez-vous sur [https://www.sushi.com/pools](https://www.sushi.com/pools), cliquez sur `Create Position` et connectez le portefeuille.

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>Ouvrir les pools SushiSwap</p></figcaption></figure>

### 2. Choisir le réseau et la paire

Vérifiez que le réseau affiché en haut à droite est le bon, puis sélectionnez les deux tokens pour lesquels vous ajoutez de la liquidité.

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>Choisir le réseau et la paire</p></figcaption></figure>

### 3. Choisir les frais et la plage de prix

Sélectionnez le palier de frais adapté au type d’actif et définissez la plage de prix.

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>Choisir les frais et la plage</p></figcaption></figure>

### 4. Saisir la quantité de liquidité et approuver

Renseignez les quantités des deux côtés et suivez les instructions de la page pour effectuer l’approbation.

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>Saisir les quantités et approuver</p></figcaption></figure>

### 5. Prévisualiser et confirmer

Cliquez sur `Preview` pour consulter le détail.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>Aperçu</p></figcaption></figure>

Après vérification, cliquez sur `Add Liquidity` et confirmez la transaction dans le portefeuille. Une fois terminé, les tokens LP arrivent dans votre portefeuille.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>Ajouter de la liquidité</p></figcaption></figure>

### 6. Retirer de la liquidité

Cliquez sur `Pools` → `My Positions`, retrouvez la position et ouvrez-la.

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>Mes positions</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>Détail de la position</p></figcaption></figure>

Cliquez sur `Decrease Liquidity`.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>Réduire la liquidité</p></figcaption></figure>

Saisissez la quantité à retirer, cliquez sur `Remove` et confirmez dans le portefeuille.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>Confirmer le retrait</p></figcaption></figure>

## Résultat et points importants

* Une fois le pool créé, vous recevez des tokens LP qui vous font percevoir, au prorata de votre part, les frais de la paire.
* Vous ne pouvez retirer que votre propre part : la liquidité des autres participants reste intacte.
* Le premier ajout ou retrait demande généralement une approbation ; les fois suivantes, elle n’est en principe plus nécessaire.
* Les tokens avec taxe de transfert, dividendes ou callback s’ajoutent en V2 : n’optez pas pour une position à plage V3.
* Chaque étape coûte du gas : vérifiez le réseau et l’adresse du contrat avant de valider.

## Questions fréquentes

### Q : Quelles chaînes SushiSwap prend-il en charge ?

**R :** SushiSwap est déployé sur plusieurs chaînes EVM. Avant d’ajouter de la liquidité, assurez-vous que le réseau affiché en haut à droite correspond à la chaîne du token.

### Q : Les quantités récupérées au retrait sont-elles identiques à celles déposées ?

**R :** Non. Vous récupérez les deux tokens selon le ratio du moment ; les quantités varient avec le prix et les frais accumulés, avec un risque de perte impermanente.

### Q : Peut-on retirer à tout moment après avoir ajouté de la liquidité ?

**R :** Oui : le retrait n’entraîne aucun frais de plateforme, seulement du gas.

### Q : Pourquoi ma position n’apparaît-elle pas ?

**R :** Vérifiez d’abord l’adresse du portefeuille, le réseau et la page des pools ; avec un mauvais réseau ou un autre portefeuille, la position reste invisible.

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
