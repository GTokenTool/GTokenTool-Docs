---
description: "Mettre à jour les informations d’un token sur Sui : modifiez le nom, le symbole et le logo depuis la page de gestion."
---

# Guide : mettre à jour les informations d’un token sur Sui

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/Token/management)** <!-- tool-cta -->

La page de gestion des tokens Sui de GTokenTool intègre la fonction « Modifier les informations » : ouvrez « Gérer les tokens », recherchez ou sélectionnez un token, puis basculez sur l’onglet « Modifier les informations » pour changer le nom, le symbole, le logo et la description, sans changer de page. La modification dépend de la permission de mise à jour des métadonnées conservée par le token.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Prévoyez un peu de SUI dans le portefeuille pour payer le gas du réseau.
3. Le portefeuille connecté doit détenir la permission de mise à jour des métadonnées de ce token.

## Étapes

### 1. Ouvrez la gestion des tokens et connectez le portefeuille

Gérer les tokens : [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

En haut à droite, vérifiez que le réseau est « Mainnet » et cliquez sur « Connecter le wallet ». Sui Wallet (Slush) est recommandé.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connexion du portefeuille en haut à droite"><figcaption><p>En haut à droite, vérifiez Mainnet et cliquez sur « Connecter le wallet »</p></figcaption></figure>

### 2. Recherchez ou sélectionnez le token

Saisissez l’adresse du token dans « Rechercher un token » et cliquez sur « Rechercher », ou cliquez directement sur le token à modifier dans « Mes tokens ». Une fois le token sélectionné, la zone d’informations de base affiche son nom, son adresse de création, son offre totale et ses différentes permissions.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Recherche ou sélection du token"><figcaption><p>Recherchez un token ou sélectionnez-le dans « Mes tokens »</p></figcaption></figure>

### 3. Basculez sur « Modifier les informations »

Cliquez sur l’onglet « Modifier les informations » en haut de la page. Si la « permission de mise à jour des métadonnées » du token n’est pas détenue, cet onglet n’apparaît pas et la modification est impossible.

### 4. Modifiez les informations et confirmez

Dans « Modifier les informations », mettez à jour les champs souhaités (nom, symbole, logo, description, etc.), vérifiez le résultat, puis cliquez sur le bouton de confirmation pour signer et payer le gas dans la fenêtre du portefeuille.

### 5. Consultez le résultat

Une fois la transaction réussie, la page affiche un hash de transaction ; cliquez dessus pour voir la mise à jour sur Suiscan.

## Résultat et points importants

* La page affiche un hash de transaction visible sur Suiscan : la mise à jour a réussi.
* La modification dépend de la permission de métadonnées du token ; si elle a été abandonnée ou transférée, l’onglet « Modifier les informations » n’apparaît pas.
* Les métadonnées (nom, symbole, etc.) sont répercutées dans les portefeuilles et les explorateurs de blocs ; un rafraîchissement du cache peut être nécessaire.
* Le gas réseau reste à votre charge, selon les indications affichées sur la page.

## Questions fréquentes

### Q : Où se trouve l’entrée pour modifier les informations ?

**R :** Ouvrez « Gérer les tokens », sélectionnez le token et cliquez sur l’onglet « Modifier les informations ». Si l’onglet est absent, le portefeuille connecté ne détient pas la permission de mise à jour des métadonnées.

### Q : Quelles informations peut-on modifier ?

**R :** En général le nom, le symbole, le logo et la description ; seuls les champs éditables du formulaire « Modifier les informations » font foi.

### Q : Rien n’a changé dans mon portefeuille après la modification ?

**R :** Les portefeuilles et les explorateurs peuvent conserver en cache l’ancienne icône ou l’ancien nom. Patientez un moment ou réimportez le token pour voir la mise à jour.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les dernières annonces](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre purement indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou opération promotionnelle présenté sur sa plateforme. Le prix des actifs virtuels est extrêmement volatil ; investir et négocier des actifs virtuels comporte des risques majeurs. **Investissez avec prudence.**
