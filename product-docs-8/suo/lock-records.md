---
description: "Consulter les verrous de tokens et les verrous LP créés par un portefeuille : déverrouiller, prolonger la durée, ajouter une quantité."
---

# Mes verrouillages : déverrouillage, prolongation et ajout

**[Ouvrir l'outil](https://www.gtokentool.com/fr/lockrecords?chainId=56)** <!-- tool-cta -->

Les verrous de tokens et les verrous LP apparaissent tous dans « Mes verrouillages ». Cette page regroupe, portefeuille par portefeuille, toutes les entrées que vous avez créées : quantité verrouillée, quantité déverrouillée, date de déverrouillage et statut sont lus directement dans le contrat on-chain.

## Prérequis

1. Un portefeuille EVM ([tutoriel d’installation de MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
2. Le portefeuille utilisé pour créer le verrou, connecté et basculé sur le bon réseau.
3. Les verrouillages sont comptés par portefeuille et par chaîne : avec un autre portefeuille ou un autre réseau, rien ne s’affiche.

## Étapes

### 1. Ouvrir la page et connecter le portefeuille

Ouvrez [https://www.gtokentool.com/lockrecords?chainId=56](https://www.gtokentool.com/lockrecords?chainId=56), connectez le portefeuille utilisé pour créer le verrou et choisissez le réseau correspondant.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Mes verrouillages : verrous de tokens et verrous LP listés ensemble</p></figcaption></figure>

La liste affiche à la fois les verrous de tokens et les verrous LP, avec le numéro d’entrée, le type, l’adresse du token ou du LP, le nom du verrou, la quantité verrouillée, la quantité déverrouillée, la date de déverrouillage et le statut.

Si la liste est vide, vérifiez que vous avez connecté le portefeuille qui a créé le verrou et que le réseau en haut à droite est le bon.

### 2. Rechercher une entrée

Saisissez l’adresse complète du token ou du LP dans le champ de recherche et cliquez sur `Rechercher` pour n’afficher que les verrouillages d’un token ou d’un LP. Cliquez sur `Retour à la liste complète` pour tout réafficher.

### 3. Déverrouiller

Une fois la date de déverrouillage atteinte, le statut passe à déverrouillable. Cliquez sur `Déverrouiller` sur la ligne concernée et confirmez la transaction dans le portefeuille : les tokens ou les LP verrouillés reviennent dans le portefeuille connecté.

Avant l’échéance, aucune option de déverrouillage n’apparaît, et le contrat ne permet pas de déverrouiller plus tôt.

### 4. Prolonger la durée du verrou

<figure><img src="../.gitbook/assets/en-lock-records-extend.png" alt=""><figcaption><p>Après avoir cliqué sur « Prolonger le verrou », saisir une date de déverrouillage plus lointaine</p></figcaption></figure>


À droite de l’entrée, cliquez sur `Prolonger le verrou` et choisissez une date postérieure à la date de déverrouillage actuelle. Après confirmation, la quantité verrouillée reste inchangée : seule la date est repoussée.

### 5. Ajouter une quantité verrouillée

À droite de l’entrée, cliquez sur `Ajouter des tokens` et indiquez le nouveau total verrouillé. La différence doit d’abord être approuvée, puis le verrouillage est exécuté. Après confirmation, la date de déverrouillage reste inchangée : seule la quantité augmente.

Le contrat ne permet que d’augmenter la quantité verrouillée, jamais de la réduire ; une valeur inférieure à la quantité actuelle est refusée.

## Résultat et points importants

* Après le déverrouillage d’un verrou de tokens, les tokens reviennent dans le portefeuille et peuvent être transférés ou échangés normalement.
* Après le déverrouillage d’un verrou LP, vous récupérez des jetons LP : le retrait du pool se fait ensuite sur le DEX concerné.
* La prolongation et l’ajout ne vont que dans un sens : pas de déverrouillage anticipé ni de réduction de la quantité.
* Chaque étape coûte du gas ; le statut et les quantités proviennent de la lecture du contrat on-chain.

## Questions fréquentes

### Q : Pourquoi mes tokens verrouillés n’apparaissent-ils pas dans la liste ?

**R :** Vérifiez que le portefeuille connecté est celui qui a créé le verrou et que le réseau est correct. Les verrouillages sont comptés par portefeuille et par chaîne : avec un autre portefeuille ou un autre réseau, rien ne s’affiche.

### Q : Peut-on déverrouiller avant l’échéance ?

**R :** Non. La date de déverrouillage est inscrite dans le contrat de verrouillage : aucun retrait anticipé n’est possible.

### Q : Peut-on vendre immédiatement après le déverrouillage ?

**R :** Après le déverrouillage d’un verrou de tokens, les tokens reviennent dans le portefeuille et peuvent être transférés ou échangés normalement ; après le déverrouillage d’un verrou LP, vous récupérez des jetons LP et le retrait du pool se fait sur le DEX concerné.

### Q : Peut-on réduire la quantité verrouillée ?

**R :** Non. Le contrat de verrouillage ne permet que d’ajouter, jamais de réduire ; la prolongation ne peut elle aussi viser qu’une date plus lointaine.

### Q : Comment prouver à la communauté que la liquidité est verrouillée ?

**R :** Transmettez à la communauté l’adresse du contrat de verrouillage ou le hash de la transaction : la date de déverrouillage et la quantité verrouillée sont vérifiables publiquement dans un explorateur de blocs.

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
