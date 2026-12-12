---
description: "Fermer les comptes de tokens du portefeuille connecté pour récupérer le rent ; frais de service de 5 % du montant récupéré."
---

# Solana : récupérer le rent

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/walletManagement/rentRecovery)** <!-- tool-cta -->

Sur Solana, chaque compte de token immobilise environ **0.00204 SOL** de rent. L’outil de **récupération du rent** de GTokenTool scanne et ferme les comptes de tokens vides ou devenus inutiles, puis reverse le rent au portefeuille. Token-2022 est pris en charge. La page propose deux modes : « Portefeuille actuel » et « Importer des portefeuilles par lots » ; pour le mode par lots, voir le [guide de récupération du rent par lots](rent-bulk-withdrawal.md).

Les frais de service représentent **5 %** du montant récupéré (environ **0.0001 SOL** par compte). Le solde du portefeuille doit dépasser **0.001 SOL** pour lancer la récupération (afin de payer les frais de réseau).

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Un portefeuille ayant déjà reçu des tokens et comportant des comptes vides ou fermables.
3. Au moins environ **0.001 SOL** sur le portefeuille pour payer les frais de réseau.
4. Choisissez le réseau **Solana Mainnet**. Les captures de démonstration peuvent afficher « Connect » sans connexion réelle : connectez le portefeuille et sélectionnez le mainnet.

## Étapes

### 1. Ouvrir la récupération du rent et connecter le portefeuille

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)

Choisissez **Solana Mainnet**, puis cliquez sur « Connect ». Vous arrivez par défaut sur l’onglet « Portefeuille actuel ».

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-top.png" alt="Récupération du rent sur le portefeuille actuel"><figcaption><p>Fermer des comptes et récupérer du SOL (portefeuille actuel)</p></figcaption></figure>

### 2. Lire les consignes de sécurité et filtrer les comptes

Ouvrez impérativement « Consignes de sécurité, à lire une fois » :

1. Récupérer des comptes vides est sans conséquence : vous pouvez récupérer le rent correspondant sans crainte.
2. Récupérer un **compte non vide** brûle d’abord les tokens ou NFT avant de le fermer : vérifiez qu’ils n’ont plus aucune valeur.
3. Le montant récupéré dépend uniquement de la fermeture du compte, pas du nombre de tokens qu’il contient (1 token ou 100 000 tokens donnent le même rent).
4. Le montant estimé peut différer légèrement du montant réel : la transaction fait foi.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-safety-notice.png" alt="Consignes de sécurité"><figcaption><p>Fenêtre des consignes de sécurité</p></figcaption></figure>

Utilisez le filtre « Tous / Comptes vides », puis « Tout sélectionner » ou cochez les lignes une à une. Vous pouvez activer « Récupérer les comptes vides » pour fermer aussi les comptes vides.

### 3. Confirmer et signer la récupération

Après avoir vérifié « Récupération estimée » et le nombre de comptes à fermer, lancez la récupération avec le bouton de la page et confirmez dans le portefeuille. La ligne de frais indique que les frais de service de cette transaction sont de 5 %.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-list.png" alt="Liste des tokens et récupération des comptes vides"><figcaption><p>Liste des tokens et interrupteur « Récupérer les comptes vides »</p></figcaption></figure>

{% hint style="danger" %}
Une fois un compte non vide brûlé, l’opération est irréversible. Vérifiez encore une fois qu’aucun token ni NFT de valeur ne figure dans la liste.
{% endhint %}

### 4. Pour traiter plusieurs clés privées

Passez à l’onglet « Importer des portefeuilles par lots » (l’URL devient `rentRecovery?mode=batch`) ; la procédure est décrite dans le guide par lots. Vous pouvez aussi passer par l’[entrée par lots](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery) (qui redirige vers le mode par lots de la même page).

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-batch-mode.png" alt="Onglet d'import de portefeuilles par lots"><figcaption><p>Mode « Importer des portefeuilles par lots » de la même page</p></figcaption></figure>

## Résultats et points importants

* La page indique une récupération réussie et le solde SOL du portefeuille augmente : vérifiez la transaction sur [Solscan](https://solscan.io).
* Chaque compte fermé reverse environ **0.00204 SOL**, dont environ 5 % de frais de service.
* Les règles pour l’USDC et les autres cas sont celles indiquées dans le mode par lots ; en mode portefeuille actuel, fiez-vous aux comptes sélectionnables dans la liste.

## Questions fréquentes

### Q : Qu’est-ce que le rent d’un compte Solana ?

**R :** Chaque compte de token doit immobiliser un certain montant de SOL pour exister ; à la fermeture du compte, ce rent est restitué.

### Q : Quelle différence entre un compte vide et un compte non vide ?

**R :** Un compte vide a un solde nul : le fermer suffit à récupérer le rent. Un compte non vide voit d’abord son solde détruit, puis il est fermé — une opération irréversible.

### Q : Pourquoi un message de solde insuffisant ?

**R :** Le portefeuille doit contenir plus d’environ 0.001 SOL pour payer les frais de réseau. Transférez un peu de SOL puis réessayez.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion présent sur cette plateforme. Les prix des actifs virtuels sont très volatils et le trading d’actifs virtuels comporte un risque élevé. **Investissez avec prudence.**
