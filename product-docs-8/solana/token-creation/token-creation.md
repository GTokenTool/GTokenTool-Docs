---
description: "Créez un token SPL sur Solana en un clic, sans coder, avec la possibilité de générer une adresse de contrat vanity."
---

# Créer un token Solana en un clic (adresse vanity)

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/Token/createToken)** <!-- tool-cta -->

L’outil de création de token en un clic de GTokenTool transforme l’émission d’un token SPL en un simple formulaire : saisissez le nom, le symbole, la précision et l’offre totale, importez le logo, puis confirmez pour émettre le token sur Solana, sans écrire une ligne de code. L’outil génère aussi des adresses de contrat « vanity » et permet de renoncer dès la création aux autorités de mise à jour, de gel et de mint.

Cette page traite des tokens SPL standard. Pour un token avec frais de transfert, consultez [Créer un token SPL Token-2022 avec frais de transfert](token-2022-creation.md).

## Tutoriel vidéo

{% embed url="https://youtu.be/lWb8YsgsTTA?si=t8B6hd5b8YZ32Qix" %}

## Prérequis

1. Un portefeuille Solana ([installer Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Les frais de service de la plateforme sont de 0.05 SOL. En ajoutant le loyer des comptes, les frais de réseau et divers frais annexes, prévoyez plus de 0.05 SOL sur le portefeuille, soit environ 0.07 SOL ou davantage ; le montant exact est celui affiché sur la page avant l’envoi.
3. Un logiciel de contournement (VPN ou accélérateur) pour garder une connexion stable.
4. Le logo du token et les informations associées (nom, symbole, offre, description, liens sociaux, etc.).
5. Sur mobile, utilisez Phantom ou le portefeuille Web3 d’OKX, pas le portefeuille TP : TP ne permet pas d’importer de logo.

## Étapes

### 1. Connecter Phantom

Ouvrez la page de création : [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Cliquez sur « Connecter le portefeuille », confirmez la connexion dans le portefeuille, puis sélectionnez le nœud **Main** (mainnet). Une fois connecté, votre adresse s’affiche en haut à droite. Les captures ci-dessous utilisent le testnet ; pour une émission réelle, choisissez Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Connecter le portefeuille</p></figcaption></figure>

### 2. Choisir le mode de création, saisir les informations et importer le logo

Dans « Mode de token », choisissez d’abord le mode de création (ici, un token SPL standard : sélectionnez « Token standard »), puis renseignez les champs suivants :

<figure><img src="../../.gitbook/assets/en-soltokb-spl-details.png" alt=""><figcaption><p>Saisir les informations du token</p></figcaption></figure>

**Nom complet du token** : le nom du token (par exemple GTokenTool). Lettres latines, caractères chinois ou mélange des deux, 32 caractères maximum.

**Symbole du token** : l’abréviation du token, autrement dit son ticker (par exemple GTT). Lettres latines, caractères chinois ou mélange des deux, 10 caractères maximum.

**Précision du token** : définit la plus petite unité divisible du token. Pour un token SPL, la précision maximale est de 9 ; les valeurs courantes sont 6 (token utilitaire) et 9 (applications à haute précision), la précision 0 étant réservée aux NFT. Voir le tableau ci-dessous :

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>Référence des valeurs de précision</p></figcaption></figure>

**Offre totale** : le nombre total de tokens émis. Le plafond dépend de la précision : jusqu’à 10 milliards avec une précision de 9, jusqu’à 100 milliards avec une précision de 8, et ainsi de suite.

**Description (facultatif)** : la présentation du token.

**Logo** : l’image du token, affichée dans les portefeuilles et ailleurs. Taille maximale : 2 Mo.

### 3. Ajouter les liens du projet (facultatif)

Pour afficher les liens sociaux du projet, activez l’interrupteur « `Ajouter des liens` » et remplissez uniquement les champs utiles ; les autres peuvent rester vides.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Ajouter des liens</p></figcaption></figure>

**Site officiel** : l’URL du site du projet.

**Telegram** : le lien Telegram.

**Twitter** : le lien Twitter (X).

**Discord** : le lien Discord.

### 4. Options avancées (facultatif)

**Contrat vanity** : pour personnaliser l’apparence de l’adresse du contrat, générez une adresse avec la fonction contrat vanity, puis créez le token avec cette adresse.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Génération d’un contrat vanity</p></figcaption></figure>

**Autorités** : choisissez ici si vous renoncez, dès la création, aux autorités de mise à jour, de gel et de mint, et si le token doit être minté vers une autre adresse.

* **Renoncer à l’autorité de mise à jour** : une fois renoncé, les métadonnées du token (nom, symbole, logo, etc.) ne pourront plus être modifiées.
* **Renoncer à l’autorité de gel** : une fois renoncé, les tokens détenus dans les portefeuilles ne pourront plus être gelés.
* **Renoncer à l’autorité de mint** : une fois renoncé, aucun nouveau token ne pourra être créé et l’offre totale sera figée. Renoncer au mint rassure généralement les investisseurs.
* **Minter vers une adresse spécifique** : le token est minté vers l’adresse indiquée, et non vers le portefeuille qui effectue la création.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Paramètres avancés</p></figcaption></figure>

{% hint style="warning" %}
Renoncer à une autorité est irréversible. Si vous prévoyez ensuite d’ajouter de la liquidité sur Raydium, vous devrez renoncer aux autorités de gel et de mint. L’autorité de mise à jour reste à votre convenance : une fois renoncé, les métadonnées ne pourront plus être modifiées.
{% endhint %}

### 5. Cliquer sur « Confirm » pour créer le token

Après vérification, cliquez sur le bouton « `Confirm` ». Le portefeuille affiche la transaction : cliquez sur « `Confirm` » dans le portefeuille pour payer les frais et finaliser la création.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-deploy.png" alt=""><figcaption><p>Confirmation dans le portefeuille</p></figcaption></figure>

### 6. Consulter les informations du token

Une fois la création réussie, une fenêtre affiche l’adresse du token : copiez-la et conservez-la. Vous pouvez aussi rechercher cette adresse sur l’explorateur de blocs Solana [https://solscan.io](https://solscan.io) pour consulter les informations du token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>Informations du token dans l’explorateur de blocs</p></figcaption></figure>

## Résultat et points importants

* Si la fenêtre affiche l’adresse du token et que le token apparaît sur Solscan, la création est terminée. Vous pouvez ensuite créer un pool de liquidité pour rendre le token échangeable.
* Il est normal que le portefeuille affiche « token inconnu » ou aucun logo dans un premier temps : les informations du portefeuille se mettent souvent à jour avec un certain délai. Voir la FAQ ci-dessous.
* Renoncer aux autorités de mise à jour, de gel ou de mint est définitif. Si vous pensez avoir besoin d’émettre des tokens supplémentaires, conservez l’autorité de mint lors de la création.

## Questions fréquentes

### Q : Faut-il publier le code source du contrat pour créer un token sur Solana ?

**R :** Non. Sur Solana, un token est un compte créé par un contrat officiel déjà déployé : tous les tokens SPL utilisent le même contrat.

### Q : Pourquoi le portefeuille affiche-t-il un token inconnu ou aucun logo après la création ?

**R :** Les informations de Phantom arrivent parfois avec du retard et il faut un certain temps avant que le logo et le nom s’affichent. En attendant, recherchez l’adresse du token dans l’explorateur Solana.

### Q : Dans quels cas faut-il renoncer aux autorités ?

**R :** Un token destiné à recevoir de la liquidité sur Raydium doit renoncer aux autorités de gel et de mint. L’autorité de mise à jour des métadonnées reste à votre choix : une fois renoncé, les métadonnées ne pourront plus être modifiées.

### Q : L’import du logo est-il payant ?

**R :** Non. La plateforme stocke les images sur IPFS : l’import est gratuit.

### Q : Que faire si le logo du token a disparu ?

**R :** Le token ne respecte peut-être pas les critères d’affichage du portefeuille. Pour que les utilisateurs voient le logo, le token doit être référencé sur CoinGecko ou Birdeye.so. Pour des raisons de performance et de ressources, Phantom n’affiche pas le logo de tous les tokens, en particulier les tokens récents ou ceux dont la TVL ou la capitalisation est faible.

### Q : Qu’est-ce que le symbole du token ?

**R :** C’est l’identifiant court du token, généralement quelques lettres majuscules comme SOL ou USDC. Il correspond au champ « Symbole du token » de la page de création.

### Q : Qu’est-ce que la précision et quelle valeur choisir ?

**R :** La précision définit la plus petite unité divisible du token. Pour un token SPL, la précision maximale est de 9 ; les valeurs courantes sont 6 (token utilitaire) et 9 (applications à haute précision), la précision 0 étant réservée aux NFT.

### Q : Pourquoi renoncer à l’autorité de mise à jour des métadonnées ?

**R :** Une fois renoncé, les caractéristiques de base du token (nom, symbole, image, etc.) ne peuvent plus être modifiées. Cette démarche sert souvent à renforcer la transparence du projet : elle prouve que l’équipe ne touchera plus aux informations du token.

### Q : Qu’est-ce que renoncer à l’autorité de gel ?

**R :** Après renonciation, le créateur ne peut plus geler ni dégeler les tokens d’un détenteur, ce qui inspire davantage confiance aux utilisateurs.

### Q : Qu’est-ce que renoncer à l’autorité de mint ?

**R :** Après renonciation, l’offre est figée dès la fin de l’émission et aucun token supplémentaire ne peut être créé, ce qui limite l’inflation.

### Q : Comment garantir la sécurité du token que je crée ?

**R :** L’outil de création de GTokenTool suit les bonnes pratiques de sécurité du réseau Solana. La clé de la sécurité reste de protéger votre clé privée et de ne jamais la partager avec un tiers non fiable.

### Q : Combien de temps prend la création d’un token ?

**R :** Quelques minutes en général. Une fois les informations envoyées et les frais payés, le token est actif sur Solana presque immédiatement.

### Q : Peut-on émettre des tokens SPL supplémentaires ?

**R :** Oui, à condition d’avoir conservé l’autorité de mint lors de la création. Si vous y avez renoncé, aucune émission supplémentaire n’est possible.

### Q : Que faire si les frais de réseau (gas) sont insuffisants ?

**R :** Les frais de service de la plateforme sont de 0.05 SOL. La création du token et des comptes associés implique aussi le loyer des comptes, les frais de réseau et divers frais annexes, soit environ 0.13 SOL au total : vérifiez que votre portefeuille est suffisamment approvisionné. Il ne s’agit pas d’un prix fixe : le montant exact est celui affiché sur la page avant l’envoi.

### Q : Que faire si je ne peux pas transférer le token ?

**R :** Le destinataire doit d’abord créer le compte de token associé (avec `spl-token create-account`).

### Q : J’ai renoncé à une autorité par erreur, que faire ?

**R :** Une autorité abandonnée ne peut pas être restaurée. Si vous détruisez par erreur l’autorité de mint (mint authority), plus aucune émission supplémentaire n’est possible : réfléchissez avant d’agir.

### Q : Que faut-il faire pour afficher l’icône et les informations sur CoinMarketCap et d’autres plateformes ?

**R :** Il faut publier les métadonnées du token via Metaplex.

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
