---
description: "Ce qu’un débutant doit comprendre avant d’émettre un token ou de créer un pool sur Solana : types de pools, autorités, différence entre marché interne et création en un clic."
---

# Les essentiels Solana pour débuter

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/liquidityManagement/CreatePool)** <!-- tool-cta -->

Avant de créer un token et de la liquidité sur Solana, distinguez les types de pools, le rôle des autorités, et la différence entre « marché interne » et « création de token en un clic » : vous éviterez beaucoup d’erreurs.

## Prérequis

1. Un portefeuille installé (voir [installer Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Un peu de SOL dans le portefeuille pour les frais de réseau et les frais de service des outils.
3. Savoir ce que vous voulez faire : émission standard avec création de pool, ou jeu sur marché interne de type Pump.

## Points clés

### Types de pools courants (dans l’univers Raydium)

* **AMM / AMM V4 (souvent appelé pool standard V2)** : lié à un marché OpenBook ; CreatePool de GTokenTool crée le marché automatiquement quand vous choisissez AMM V4. Le parcours traditionnel prend mal en charge Token-2022.
* **CPMM** : pool à produit constant plus récent, qui **ne nécessite généralement pas** de créer un OpenBook et convient mieux à Token-2022.
* **CLMM** : liquidité concentrée (dans l’esprit d’Uniswap V3), avec fourchette de prix paramétrable ; les paramètres sont plus complexes, mais la plage de market making peut être plus « stable ».

Sur GTokenTool, toutes ces entrées se trouvent dans [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).

### À quoi servent les autorités

* **Renoncer à l’autorité de mise à jour** : impossible de modifier ensuite le nom, le logo ou d’autres métadonnées.
* **Renoncer à l’autorité de gel** : impossible de geler les comptes de tokens des détenteurs ; beaucoup de DEX exigent que le gel ait été abandonné pour créer un pool.
* **Renoncer à l’autorité de mint** : impossible d’émettre de nouveaux tokens, l’offre totale est figée.

Après renonciation, le retour en arrière est en général **impossible** : planifiez avant d’émettre.

### Marché interne vs création en un clic

| Type             | Pool de liquidité                                                                               | Détention des tokens            | Contrôle      |
| -------------- | --------------------------------------------------------------------------------- | --------------- | -------- |
| Émission sur marché interne (type Pump) | souvent géré par une courbe de protocole ou un mécanisme interne                                                                     | le projet ne détient pas forcément toute l’offre circulante dès le départ | davantage contraint par le mécanisme    |
| Création en un clic (SPL)      | il faut créer soi-même le pool via [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) | les tokens arrivent généralement d’abord dans votre portefeuille      | autorités et ajout de liquidité plus libres |

### Faut-il injecter la totalité de l’offre dans le pool ?

Non. La première injection peut ne représenter qu’une partie de l’offre totale ; vous décidez de la réserve (sans dépasser le solde du portefeuille ni les contraintes de l’offre totale).

### Le pool peut-il être vidé jusqu’à 0 ?

Avec un produit constant, la quantité de tokens dans le pool diminue à mesure des achats et le prix augmente : théoriquement, elle tend vers 0 sans jamais être « épuisée ». **N’envoyez pas** de tokens directement à l’adresse du pool pour l’approvisionner : un virement erroné peut entraîner des pertes.

### Dans quel portefeuille arrivent les achats des autres ?

Les fonds des achats entrent dans les **réserves du pool**, pas automatiquement sur l’adresse du projet. Pour monétiser via la liquidité, le projet doit [retirer la liquidité](../liquidity-management/remove-liquidity.md) selon les règles (à condition de détenir des LP non brûlés et non verrouillés).

## Questions fréquentes

### Q: Comment empêcher le retrait du pool ?

**A:** Vous pouvez [brûler la liquidité](../liquidity-management/burn-liquidity.md) ou [verrouiller les LP](../lock/create-lock.md) ; les deux sont différents : brûler renonce définitivement aux droits, verrouiller empêche d’y toucher avant l’échéance.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
