---
description: "Créez un NFT sur Solana : choisissez le mode NFT, importez l’image, renseignez le nom et la description, puis configurez les autorités."
---

# Créer un NFT sur Solana

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/Token/createToken)** <!-- tool-cta -->

La fonction de création de NFT de GTokenTool sert à minter un NFT (jeton non fongible) sur Solana : importez une image, renseignez le nom, le symbole et la description, puis confirmez pour générer une pièce numérique unique on-chain. L’outil respecte le standard officiel Metaplex : nul besoin de connaître les détails du protocole ni d’écrire du code.

Il convient aux artistes numériques qui publient leurs œuvres, aux projets qui créent des billets ou des cartes de membre en NFT, et aux utilisateurs qui veulent minter leur propre souvenir on-chain. Pour une version illustrée écran par écran, voir [Comment créer un NFT sur Solana](solana-mint-nft.md).

## Tutoriel vidéo

{% embed url="https://youtu.be/Ld5lywJEUQw?si=qwP-sdUb3izH-Psy" %}

## Prérequis

1. Un portefeuille Solana ([installer Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Les frais de service de la plateforme sont de 0.05 SOL. En ajoutant le loyer des comptes, les frais de réseau et divers frais annexes, prévoyez plus de 0.05 SOL sur le portefeuille, soit environ 0.07 SOL ; le montant exact est celui affiché sur la page avant l’envoi.
3. Un logiciel de contournement (VPN ou accélérateur) pour garder une connexion stable.
4. L’image du NFT (importée comme logo) et les informations associées.
5. Sur mobile, utilisez Phantom ou le portefeuille Web3 d’OKX, pas le portefeuille TP : TP ne permet pas d’importer de logo.

## Étapes

### 1. Connecter Phantom

Ouvrez la page de création : [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Cliquez sur « Connecter le portefeuille », confirmez la connexion dans le portefeuille, puis sélectionnez le nœud **Main** (mainnet). Les captures ci-dessous utilisent le testnet ; pour une création réelle, choisissez Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Connecter le portefeuille et choisir le mainnet</p></figcaption></figure>

### 2. Choisir le mode NFT et renseigner les informations

Dans « Mode de token », sélectionnez « NFT » : la page bascule sur les champs dédiés. Importez l’image du NFT, puis renseignez les informations suivantes :

<figure><img src="../../.gitbook/assets/en-soltokb-nft-mode.png" alt=""><figcaption><p>Choisir le mode NFT</p></figcaption></figure>

**Nom complet du NFT** : le nom du NFT, 32 caractères maximum.

**Symbole du NFT** : l’abréviation du NFT, 10 caractères maximum.

**Description du NFT** : la présentation de ce NFT.

### 3. Ajouter les liens du projet (facultatif)

Pour afficher les liens sociaux du projet, activez l’interrupteur « `Ajouter des liens` » et remplissez uniquement les champs utiles.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-social.png" alt=""><figcaption><p>Ajouter des liens</p></figcaption></figure>

**Site officiel** : l’URL du site du projet.

**Telegram** : le lien Telegram.

**Twitter** : le lien Twitter (X).

**Discord** : le lien Discord.

### 4. Configurer les options avancées (facultatif)

Une fois les options avancées ouvertes, choisissez si vous renoncez, dès la création, aux autorités suivantes :

<figure><img src="../../.gitbook/assets/en-soltokb-nft-advanced.png" alt=""><figcaption><p>Autorités</p></figcaption></figure>

* **Renoncer à l’autorité de mise à jour** : une fois renoncé, les métadonnées du NFT (nom, symbole, image, etc.) ne pourront plus être modifiées.
* **Renoncer à l’autorité de gel** : une fois renoncé, les tokens détenus dans les portefeuilles ne pourront plus être gelés.
* **Renoncer à l’autorité de mint** : une fois renoncé, aucune unité supplémentaire ne pourra être mintée.

### 5. Cliquer sur « Confirm » pour créer le NFT

Après vérification, cliquez sur le bouton « `Confirm` ». Le portefeuille affiche la transaction : cliquez sur « `Confirm` » dans le portefeuille pour payer les frais et finaliser la création.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-deploy.png" alt=""><figcaption><p>Confirmation dans le portefeuille</p></figcaption></figure>

### 6. Consulter les informations du NFT

Une fois la création réussie, la page affiche l’adresse de contrat du NFT, que vous pouvez copier.

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>Affichage de l’adresse du contrat</p></figcaption></figure>

Vous pouvez ensuite ouvrir « `Gérer les tokens` », retrouver le NFT créé dans la liste des NFT et le gérer ; vous pouvez aussi saisir directement l’adresse du contrat dans le champ de recherche en haut de la page. L’adresse peut également être recherchée sur l’explorateur de blocs Solana [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>Informations du token dans l’explorateur de blocs</p></figcaption></figure>

## Résultat et points importants

* Si la page affiche l’adresse du contrat et que vous retrouvez le NFT dans la liste des NFT de « Gérer les tokens » ou sur Solscan, la création est terminée.
* Renoncer à une autorité est irréversible : réfléchissez avant de créer le NFT.

## Questions fréquentes

### Q : Faut-il publier le code source du contrat pour créer un NFT sur Solana ?

**R :** Non. Sur Solana, un token est un compte créé par un contrat officiel déjà déployé : tous les tokens SPL utilisent le même contrat.

### Q : Pourquoi le portefeuille affiche-t-il un token inconnu ou aucune image après la création ?

**R :** Les informations de Phantom arrivent parfois avec du retard et il faut un certain temps avant que le logo et le nom s’affichent. En attendant, recherchez l’adresse du contrat dans l’explorateur Solana.

### Q : L’import de l’image est-il payant ?

**R :** Non. La plateforme stocke les images sur IPFS : l’import est gratuit.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [suivre les actualités](https://x.com/gtokentool)
* **Documentation officielle** : [consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [s’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, pour quelque raison que ce soit et à sa seule discrétion, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion disponible sur sa plateforme. Le prix des actifs virtuels est très volatil : investir ou trader des actifs virtuels comporte des risques importants. **Investissez avec prudence.**
