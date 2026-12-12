---
description: "Créer une paire stable sur PancakeSwap V3 avec un seul token : choisir le token de base, saisir le prix et la quantité, le pool est créé en une transaction."
---

# Créer un pool stable V3

**[Ouvrir l'outil](https://www.gtokentool.com/fr/stableSwap?chainId=56)** <!-- tool-cta -->

Le pool stable V3 de GTokenTool ne dépose que le token du projet : au prix que vous indiquez, la liquidité est placée sur un seul côté de la paire « token du projet × stablecoin », dans une plage étroite. Compatible avec PancakeSwap V3, il utilise un palier de frais fixe de 0,01 % et convient aux actifs peu volatils, comme les stablecoins et les tokens fongibles.

Le pool stable n’accepte que les **tokens standards** ; si votre token a une taxe ou un autre mécanisme, passez par un pool V2.

## Prérequis

1. Un ordinateur ou un téléphone.
2. Un portefeuille BSC ([tutoriel d’installation de MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. L’adresse du token du projet pour lequel vous créez le pool, qui doit être un token standard (sans taxe ni mécanisme de transfert).
4. Dans le portefeuille : le token du projet + 0,02 BNB de frais + du gas.
5. Le token de base : un stablecoin comme USDT, USDC ou DAI, selon la liste déroulante de la page.

## Étapes

### 1. Connecter le portefeuille et vérifier le réseau

Rendez-vous sur [https://www.gtokentool.com/stableSwap?chainId=56](https://www.gtokentool.com/stableSwap?chainId=56), cliquez sur « Connecter le portefeuille » en haut à droite, choisissez un portefeuille de navigateur (Injected / MetaMask, par exemple) et basculez sur **BNB Chain**.

Une fois la connexion établie, l’adresse de votre portefeuille s’affiche en haut à droite.

<figure><img src="../.gitbook/assets/en-bz-stable-page.png" alt=""><figcaption><p>Page de création d’un pool stable V3</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-stable-connect-modal.png" alt=""><figcaption><p>Connecter le portefeuille : choisir un portefeuille de navigateur et basculer sur BNB Chain</p></figcaption></figure>

### 2. Choisir le token de base

« Choisir l’échange » est fixé sur **PancakeSwap V3** ; dans « Choisir le token de base », sélectionnez USDT, USDC ou DAI (selon la liste déroulante de la page).

Le token de base est le stablecoin placé de l’autre côté du pool : tous les prix saisis ensuite sont exprimés dans ce token.

<figure><img src="../.gitbook/assets/en-bz-stable-base-asset.png" alt=""><figcaption><p>Choisir l’échange et le token de base</p></figcaption></figure>

### 3. Saisir l’adresse du token du projet

Collez l’adresse du contrat du token du projet dans « Adresse du token ». Une fois le contrat lu, le symbole et la précision du token ainsi que le solde du portefeuille s’affichent en dessous.

{% hint style="info" %}
Le pool stable n’accepte que les tokens standards. Pour un token avec taxe, frais de transfert ou autre mécanisme, créez un pool de liquidité V2 : n’utilisez pas le pool stable.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-stable-token-address.png" alt=""><figcaption><p>Saisir l’adresse du token du projet et vérifier le symbole, la précision et le solde</p></figcaption></figure>

### 4. Saisir le prix et la quantité à déposer

* **Prix** : `1 token du projet = ? tokens de base`. Par exemple, saisir 1 signifie que 1 token du projet = 1 USDT.
* **Quantité à déposer** : la quantité de tokens du projet à placer dans le pool ; « Tout » reprend le solde actuel.

Avec un palier de frais de 0,01 %, la page place la liquidité d’un seul côté, celui du token du projet : si le token du projet est token0, la plage s’ouvre au-dessus du prix actuel ; s’il est token1, elle s’ouvre en dessous. Vérifiez l’ordre du token du projet et du token de base avant de saisir le prix, pour ne pas ouvrir la plage dans le mauvais sens.

<figure><img src="../.gitbook/assets/en-bz-stable-full-card.png" alt=""><figcaption><p>Choisir le token de base, saisir l’adresse du token, le prix et la quantité à déposer</p></figcaption></figure>

### 5. Cliquer sur « Ajouter au pool maintenant »

Après avoir vérifié « Frais : 0,02 BNB » et la quantité à déposer, cliquez sur « Ajouter au pool maintenant ».

Lors du premier usage de ce token, il faut d’abord approuver le routeur de création de pool : le portefeuille demande deux confirmations, **Approbation** puis **Création du pool**. Si la transaction réussit, la page affiche « Pool créé » et le hash de la transaction.

<figure><img src="../.gitbook/assets/en-bz-stable-pool-created.png" alt=""><figcaption><p>Pool créé : le hash de la transaction s’affiche</p></figcaption></figure>

## Résultat et points importants

* Une fois le pool créé, vous obtenez une position V3 dont le prix se situe dans la plage étroite que vous avez définie ; l’ordre du token du projet et du stablecoin détermine le sens de la plage.
* Le pool stable n’accepte que les tokens standards ; pour un token avec taxe ou autre mécanisme, passez par le V2 plutôt que de forcer un pool stable.
* Un prix mal saisi ouvre la plage de l’autre côté du prix actuel et vous oblige à retirer le pool pour recommencer : revérifiez le sens et la quantité avant de valider.
* Le palier de frais est fixé à 0,01 % ; lorsque le prix sort de la plage, la position cesse de générer des frais. Ce pool ne convient qu’aux actifs peu volatils.
* Les frais de plateforme sont de 0,02 BNB, auxquels s’ajoute le gas de l’approbation et de la création du pool ; la ligne « Frais » de la page affiche le montant en vigueur.

## Questions fréquentes

### Q : Qu’est-ce qu’un pool stable V3 à token unique ?

**R :** Un pool de liquidité concentrée de PancakeSwap V3 qui permet de ne déposer qu’un côté, celui du token du projet, et de concentrer la liquidité dans une plage de prix étroite de la paire en stablecoin. L’efficacité du capital est supérieure à celle du V2 et le slippage plus faible.

### Q : Ce pool est-il réservé aux stablecoins ?

**R :** Il convient aux paires d’actifs indexés dont le prix reste proche de 1:1 ; pour un token très volatil, un pool V2 ou un pool V3 à plage classique est plus adapté.

### Q : Faut-il deux tokens pour créer le pool ?

**R :** Non. La page ne demande que le token du projet et calcule l’autre côté selon le prix que vous saisissez ; le token de base sert uniquement de référence de prix et de contrepartie de la paire.

### Q : Peut-on créer un pool stable avec un token soumis à taxe ?

**R :** Non. Le pool stable n’accepte que les tokens standards ; pour un token avec taxe ou autre mécanisme, créez un pool de liquidité V2.

### Q : Que signifie un prix de 1 ?

**R :** Que 1 token du projet = 1 token de base. Le prix détermine la position de la plage de liquidité : un sens erroné ouvre la plage de l’autre côté du prix actuel et vous oblige à retirer le pool pour recommencer.

### Q : Combien coûte l’opération ?

**R :** 0,02 BNB de frais de création de pool, auxquels s’ajoute le gas de l’approbation et de la création. La ligne « Frais » de la page affiche directement le montant en vigueur.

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
