---
description: "Modifiez le nom, le symbole, le logo, la description et les liens sociaux d’un token, à condition d’avoir conservé l’autorité de mise à jour."
---

# Modifier les informations d’un token Solana

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/Token/management/actions/update)** <!-- tool-cta -->

Ce guide explique comment modifier les informations affichées on-chain d’un token déjà émis (ses métadonnées) : nom, symbole, logo, description, site officiel et liens des réseaux sociaux. Les cas d’usage courants : refonte de marque, changement de logo ou correction d’une information saisie par erreur.

La modification dépend de l’autorité de mise à jour (Update Authority) : il faut ne pas y avoir renoncé à la création et que le portefeuille connecté la détienne. Une fois l’autorité abandonnée, les informations ne peuvent plus être changées.

## Tutoriel vidéo

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## Prérequis

1. Un portefeuille Solana qui détient l’autorité de mise à jour du token.
2. Assez de SOL dans le portefeuille pour payer les frais : la mise à jour des informations coûte 0.05 SOL.
3. L’adresse du token à modifier, ainsi que les nouvelles informations (nom, symbole, logo, etc.).

## Étapes

### 1. Ouvrir la page de mise à jour et connecter le portefeuille

Ouvrez la page de mise à jour : [https://sol.gtokentool.com/zh-CN/Token/management/actions/update](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)

Connectez le portefeuille, puis sélectionnez le nœud **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltokb-update-connect.png" alt=""><figcaption><p>Connecter le portefeuille et choisir le mainnet</p></figcaption></figure>

### 2. Saisir le token et vérifier l’autorité de mise à jour

Saisissez l’adresse du token : la page charge et affiche ses informations actuelles.

<figure><img src="../../.gitbook/assets/en-soltokb-update-loaded.png" alt=""><figcaption><p>Saisir l’adresse pour charger les informations du token</p></figcaption></figure>

Si le portefeuille connecté ne détient pas l’autorité de mise à jour, la page indique en bas que la modification est impossible. Utilisez alors le portefeuille qui détient cette autorité ; si l’autorité a été abandonnée, les informations du token ne peuvent plus être modifiées.

<figure><img src="../../.gitbook/assets/en-soltokb-update-noperm.png" alt=""><figcaption><p>Rendu sans autorité</p></figcaption></figure>

### 3. Saisir les nouvelles informations

Une fois l’autorité confirmée, renseignez les informations à mettre à jour :

**Nom du token** : le nom du token (par exemple GTEST). Lettres latines, caractères chinois ou mélange des deux, 32 caractères maximum.

**Symbole du token** : l’abréviation du token (par exemple GTT). Lettres latines, caractères chinois ou mélange des deux, 10 caractères maximum.

**Logo** : l’image du token, affichée dans les portefeuilles et ailleurs. Taille maximale : 2 Mo.

Les champs suivants sont facultatifs :

**Description (facultatif)** : la présentation du token.

**Site officiel** : l’URL du site du projet.

**Telegram** : le lien Telegram.

**Twitter** : le lien Twitter (X).

**Discord** : le lien Discord.

### 4. Cliquer sur « Confirmer » pour valider

Après vérification, cliquez sur « Confirmer ». Quand le portefeuille affiche la transaction, cliquez sur « `Confirm` ».

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>Confirmation dans le portefeuille</p></figcaption></figure>

{% hint style="warning" %}
En général, si les frais ont bien été débités, la modification a réussi. Si le portefeuille a été débité mais que la page signale un échec, ne cliquez pas de nouveau : recherchez d’abord l’adresse du contrat dans l’explorateur Solana pour vérifier si les informations ont été modifiées.
{% endhint %}

### 5. Vérifier que la modification a bien été appliquée

Vous pouvez consulter les informations du token dans le portefeuille ou rechercher son adresse dans l’[explorateur Solana](https://solscan.io/).

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>Comparaison des informations on-chain</p></figcaption></figure>

## Résultat et points importants

* Si l’explorateur Solana affiche les nouvelles informations, la modification a réussi. Les données on-chain sont mises à jour immédiatement ; l’affichage dans le portefeuille attend que celui-ci récupère à nouveau les données.
* Tant que vous ne renoncez pas à l’autorité de mise à jour, vous pouvez théoriquement modifier les informations un nombre illimité de fois. Pour la pérennité du projet, restez toutefois prudent.

## Questions fréquentes

### Q : Quelles informations peut-on mettre à jour via GTokenTool ?

**R :** Le nom complet, le symbole, le logo, la description et les liens associés, c’est-à-dire les métadonnées du token.

### Q : Combien coûte la mise à jour des informations ?

**R :** La mise à jour des informations d’un token coûte 0.05 SOL.

### Q : La mise à jour est-elle immédiate ?

**R :** Oui. Les données on-chain sont mises à jour instantanément ; l’affichage dans le portefeuille ne change qu’après une nouvelle récupération des données.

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
