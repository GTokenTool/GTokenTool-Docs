---
description: "Créer un NFT sur Solana pas à pas, dans l’ordre de l’interface : connecter le portefeuille, importer l’image, renseigner les informations, configurer les autorités et confirmer."
hidden: true
---

# Comment créer un NFT sur Solana

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/Token/createToken)** <!-- tool-cta -->

Ce guide suit l’ordre de la page de création pour expliquer pas à pas comment créer un NFT sur Solana avec GTokenTool : connecter le portefeuille, choisir le mode NFT, importer l’image, renseigner les informations, configurer les autorités, puis confirmer. Chaque étape est illustrée par une capture, pour une première utilisation en suivant l’écran.

Il s’agit de la même fonction que dans [Créer un NFT sur Solana](mint-nft.md), où une démonstration vidéo est disponible.

## Prérequis

1. Un portefeuille Solana ([installer Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Les frais de service de la plateforme sont de 0.05 SOL. En ajoutant le loyer des comptes, les frais de réseau et divers frais annexes, prévoyez plus de 0.05 SOL sur le portefeuille ; le montant exact est celui affiché sur la page avant l’envoi.
3. Un logiciel de contournement (VPN ou accélérateur) pour garder une connexion stable.
4. L’image du NFT (importée comme logo) et les informations associées.
5. Sur mobile, utilisez Phantom ou le portefeuille Web3 d’OKX, pas le portefeuille TP : TP ne permet pas d’importer de logo.

## Étapes

### 1. Connecter Phantom

Ouvrez la page de création : [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken), cliquez sur « Connecter le portefeuille », puis sélectionnez le nœud **Main** (mainnet). Les captures ci-dessous utilisent le testnet ; pour une création réelle, choisissez Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-36-13.png" alt=""><figcaption><p>Cliquer sur la connexion et choisir le réseau</p></figcaption></figure>

Après avoir cliqué sur « Connecter le portefeuille », une fenêtre de sélection s’ouvre : choisissez Phantom et confirmez la connexion dans le portefeuille. Le portefeuille doit contenir assez de SOL pour payer les 0.05 SOL de frais de service, le loyer des comptes, les frais de réseau et divers frais annexes ; le montant exact est celui affiché sur la page avant l’envoi.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-11.png" alt=""><figcaption><p>Choisir Phantom</p></figcaption></figure>

Une fois connecté, votre adresse s’affiche en haut à droite.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>L’adresse du portefeuille s’affiche en haut à droite</p></figcaption></figure>

### 2. Choisir le mode NFT

Ouvrez la liste déroulante « Mode de token » et sélectionnez « NFT » : la page bascule sur les champs dédiés.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>Choisir le mode NFT</p></figcaption></figure>

### 3. Importer l’image du NFT

Cliquez sur la zone du logo et choisissez l’image qui servira de NFT. La page conseille 1000×1000 pixels, aux formats png, jpg et gif. Si l’import échoue, changez de réseau et réessayez. Une fois l’import réussi, l’image et le nom du fichier s’affichent dans la zone.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>Importer l’image du NFT</p></figcaption></figure>

### 4. Renseigner les informations du NFT

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>Renseigner les informations du NFT</p></figcaption></figure>

**Nom complet du NFT** : le nom du NFT, 32 caractères maximum.

**Symbole du NFT** : l’abréviation du NFT, 10 caractères maximum.

**Description du NFT** : la présentation de ce NFT.

### 5. Renseigner les champs facultatifs

Tous les champs suivants sont facultatifs ; laissez vide ce qui ne vous concerne pas :

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>Renseigner les champs facultatifs</p></figcaption></figure>

**Site officiel** : l’URL du site du projet.

**Telegram** : le lien Telegram.

**Twitter** : le lien Twitter (X).

**Discord** : le lien Discord.

**Tags** : 5 au maximum. Saisissez le contenu du tag puis cliquez sur « Ajouter » ; un tag inadapté peut être supprimé.

### 6. Configurer les options avancées (facultatif)

Une fois l’interrupteur « Options avancées » activé, choisissez si vous renoncez, dès la création, aux autorités suivantes :

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>Options avancées</p></figcaption></figure>

**Renoncer à l’autorité de mise à jour** : une fois renoncé, les métadonnées du NFT (nom, symbole, image, etc.) ne pourront plus être modifiées.

**Renoncer à l’autorité de gel** : une fois renoncé, les tokens détenus dans les portefeuilles ne pourront plus être gelés.

### 7. Cliquer sur « Confirmer » pour finaliser la création

Après vérification, cliquez sur « Confirmer » et validez le paiement dans la fenêtre du portefeuille. Une fois la création réussie, une fenêtre « Token créé avec succès » affiche l’adresse de contrat du token, que vous pouvez copier.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>Création réussie : l’adresse du contrat s’affiche</p></figcaption></figure>

## Résultat et points importants

* Si la fenêtre affiche « Token créé avec succès » et l’adresse du contrat, le NFT est créé. Vous pouvez rechercher cette adresse sur l’explorateur de blocs Solana [https://solscan.io](https://solscan.io).
* Renoncer à une autorité est irréversible : réfléchissez avant de créer le NFT.
* Si l’image ou le nom n’apparaît pas tout de suite dans le portefeuille, c’est généralement un délai de mise à jour : consultez l’explorateur de blocs en attendant.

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
