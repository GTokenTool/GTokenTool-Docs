---
description: "Comprendre les types d’adresses on-chain Solana et vérifier mint, ATA, pool et signature de transaction dans un explorateur ou un outil."
hidden: true
---

# Mapper une adresse on-chain Solana

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/walletManagement/walletAssistant)** <!-- tool-cta -->

Sur Solana, que vous émettiez un token, ajoutiez de la liquidité ou verrouilliez des actifs, vous croisez plusieurs types d’« adresses » : adresse de portefeuille, mint du token, compte de token associé (ATA), pool de liquidité, Market ID, signature de transaction, etc. Bien comprendre ces correspondances évite de créditer le mauvais compte ou de chercher le mauvais pool.

## Tutoriel vidéo

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## Prérequis

1. Ouvrir [Solscan](https://solscan.io) ou [Solana Explorer](https://explorer.solana.com) dans le navigateur.
2. Avoir sous la main la chaîne à vérifier (copiée depuis la fenêtre de succès de GTokenTool ou depuis l’activité du portefeuille).
3. Sélectionner le réseau **Mainnet**.

## Étapes

### 1. Distinguer les types d’adresses courants

| Type                 | Définition              | Usage typique                                 |
| ------------------ | ---------------- | ------------------------------------ |
| Adresse de portefeuille               | Compte utilisateur             | Réception, connexion aux DApp                           |
| Mint               | Identifiant « contrat » du token         | Résultat d’émission, choix du token lors de la création de pool                            |
| ATA                | Compte de token d’un mint donné pour un portefeuille | Détention, récupération du rent                              |
| Pool / AMM ID        | Compte du pool de liquidité           | Trading, retrait du pool, burn                             |
| OpenBook Market ID | Marché à carnet d’ordres (s’il apparaît encore)      | AMM officiel legacy ; généralement créé automatiquement lors d’un pool AMM V4 sur GTokenTool |
| Signature de transaction (signature)   | Identifiant d’une transaction         | Consulter le détail dans l’explorateur                              |

### 2. Coller l’élément à rechercher dans un explorateur de blocs

Collez l’adresse ou la signature dans la barre de recherche de Solscan :

* La page Mint affiche l’offre totale, les autorités et les détenteurs.
* La page de transaction affiche la liste des instructions et les comptes internes (on y retrouve souvent le marché ou le pool fraîchement créé).
* La page de compte affiche le solde de tokens et le propriétaire (owner).

### 3. Recouper avec les pages GTokenTool

* Émission réussie → conservez le **mint**.
* CreatePool réussi → conservez **l’adresse du pool / le LP** (si un compte Market apparaît dans le détail de la transaction, conservez-le aussi).
* Verrouillage → vérifiez le compte de verrou dans la gestion des verrous et dans le détail de la transaction.
* Les outils de récupération du rent, de migration, etc. agissent sur les **ATA / comptes de tokens**, pas sur le mint lui-même.

### 4. Assistant de portefeuille local (facultatif)

Si vous utilisez [l’assistant de portefeuille local](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant), ne stockez des clés privées chiffrées que sur un appareil de confiance, pour faciliter l’usage de plusieurs outils ; une sauvegarde personnelle reste indispensable.

## Résultat et points importants

* Les adresses Solana sont en Base58, le plus souvent de 32 à 44 caractères ; **modifier un seul caractère peut produire une adresse qui « ressemble » à une adresse valide, mais les fonds sont irrécupérables**. Vérifiez toujours l’adresse complète avant un virement. Voir [Bonnes pratiques avec les adresses Solana](../solana-basic-knowledge/precautions-for-using-solana-addresses.md).
* N’envoyez pas de tokens sur une « adresse de pool » pour l’approvisionner ; pour ajouter de la liquidité, passez par l’instruction d’ajout de l’interface officielle ou de l’outil.

## Questions fréquentes

### Q: Pourquoi les entrées de la vidéo diffèrent-elles de la version actuelle ?

**A:** Après la refonte du produit, certains outils ont été fusionnés (par exemple la création de pool est regroupée dans CreatePool). Fiez-vous aux URL actuelles et au tableau de cette page ; la vidéo sert de référence conceptuelle.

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
