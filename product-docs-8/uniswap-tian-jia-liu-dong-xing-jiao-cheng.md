---
description: "Ajouter de la liquidité sur Uniswap V2 : former une paire entre votre token et de l’ETH ou un autre token."
---

# Uniswap : ajouter de la liquidité

Uniswap est l’échange décentralisé le plus utilisé sur Ethereum. Ce tutoriel suit le parcours standard d’Uniswap V2 : former une paire entre votre token et de l’ETH (ou un autre token), puis y ajouter de la liquidité.

## Prérequis

1. Un portefeuille EVM (comme MetaMask), avec les deux actifs à déposer.
2. Assez d’ETH dans le portefeuille pour payer le gas.
3. L’adresse du contrat du token, vérifiée pour éviter un faux token portant le même nom.
4. La page de liquidité d’Uniswap V2.

## Étapes

### 1. Ouvrir la page de création de liquidité Uniswap et connecter le portefeuille

[Accéder à la page d’ajout de liquidité Uniswap](https://app.uniswap.org/positions/create/v2)

Une fois la page ouverte, cliquez sur « Connecter le portefeuille » en haut à droite.

<figure><img src=".gitbook/assets/en-misc-uniswap-connect-modal.png" alt=""><figcaption><p>Ouvrir Uniswap</p></figcaption></figure>

<figure><img src=".gitbook/assets/en-misc-uniswap-wallet-list.png" alt=""><figcaption><p>Connecter le portefeuille</p></figcaption></figure>

### 2. Choisir V2

V2 est l’ancienne version d’Uniswap : l’interface et les opérations y sont plus simples, ce qui en fait le bon choix pour un premier ajout de liquidité.

### 3. Saisir les adresses de la paire

Sélectionnez ou collez l’adresse de contrat de chacun des deux tokens pour former la paire sur laquelle vous fournissez de la liquidité.

### 4. Saisir les quantités à déposer

Renseignez les quantités des deux tokens comme indiqué sur la page : le système calcule automatiquement le montant nécessaire de l’autre côté selon le ratio actuel du pool.

### 5. Vérifier et créer

Cliquez sur « Vérifier », contrôlez les informations, cliquez sur « Créer », puis confirmez la transaction dans le portefeuille.

<figure><img src=".gitbook/assets/en-misc-uniswap-amounts.png" alt="" width="375"><figcaption><p>Saisir les quantités</p></figcaption></figure>

<figure><img src=".gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>Confirmation dans le portefeuille</p></figcaption></figure>

## Résultat et points importants

* Une fois l’ajout réussi, vous recevez des tokens LP et percevez, au prorata, les frais de la paire.
* Pour un premier ajout de liquidité sur un token, il faut généralement approuver (Approve) le contrat avant de confirmer le dépôt.
* Au retrait, vous récupérez les deux tokens selon le ratio du moment : les quantités peuvent différer de celles déposées, c’est la perte impermanente.
* Chaque étape coûte du gas : vérifiez le montant et l’adresse du contrat dans le portefeuille avant d’envoyer.

## Questions fréquentes

### Q : Comment mes actifs évoluent-ils après l’ajout de liquidité ?

**R :** Vous recevez des tokens LP et percevez, au prorata, les frais de trading de la paire (généralement 0,3 %). Les gains s’accumulent automatiquement dans le pool et sont retirés en même temps que votre liquidité.

### Q : Pourquoi le bouton d’ajout de liquidité est-il grisé ?

**R :** Causes possibles :

* Le portefeuille n’est pas connecté (MetaMask, par exemple).
* Le solde du token est insuffisant.
* Le contrat n’a pas l’approbation pour utiliser le token.
* La quantité saisie est nulle ou invalide.

### Q : Pourquoi récupère-t-on moins de tokens qu’on en a déposés ?

**R :** Cela peut venir de la perte impermanente ou de la variation du prix du token. Si l’un des deux tokens a fortement monté, vous récupérerez davantage du token qui a baissé et moins de celui qui a progressé.

### Q : Peut-on sortir à tout moment après avoir ajouté de la liquidité ?

**R :** Oui, mais il faut payer le gas. Vous récupérez les deux tokens au ratio du moment (frais accumulés compris, le cas échéant).

### Q : Pourquoi un token de la paire affiche-t-il « - » ?

**R :** Il s’agit peut-être d’un nouveau token ou d’un pool peu liquide. Soyez prudent : ce type de pool peut être extrêmement risqué.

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
