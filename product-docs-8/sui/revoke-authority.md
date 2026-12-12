---
description: "Renoncer aux permissions d’un token sur Sui : abandonnez le mint ou le gel depuis la page de gestion."
---

# Guide : renoncer aux permissions d’un token sur Sui

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/Token/management)** <!-- tool-cta -->

La page de gestion des tokens Sui de GTokenTool intègre la fonction « Renoncer aux permissions » : ouvrez « Gérer les tokens », recherchez ou sélectionnez un token, basculez sur l’onglet « Renoncer aux permissions », cochez les permissions à abandonner et validez, sans changer de page. L’abandon d’une permission est irréversible : vérifiez le token et le type de permission avant de valider.

Cette opération **n’entraîne aucuns frais de service (0 SUI)** : seul le gas réseau est à payer.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Prévoyez un peu de SUI dans le portefeuille pour payer le gas du réseau.
3. Le portefeuille connecté doit détenir les permissions à abandonner (mint / gel).

## Étapes

### 1. Ouvrez la gestion des tokens et connectez le portefeuille

Gérer les tokens : [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

En haut à droite, vérifiez que le réseau est « Mainnet » et cliquez sur « Connecter le wallet ». Sui Wallet (Slush) est recommandé.

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Connexion du portefeuille en haut à droite"><figcaption><p>En haut à droite, vérifiez Mainnet et cliquez sur « Connecter le wallet »</p></figcaption></figure>

### 2. Recherchez ou sélectionnez le token

Saisissez l’adresse du token dans « Rechercher un token » et cliquez sur « Rechercher », ou cliquez directement sur le token concerné dans « Mes tokens ».

<figure><img src="../.gitbook/assets/sui-manage-revoke-pick.png" alt="Recherche ou sélection du token"><figcaption><p>Recherchez un token ou sélectionnez-le dans « Mes tokens »</p></figcaption></figure>

### 3. Basculez sur « Renoncer aux permissions » et cochez les permissions

Cliquez sur l’onglet « Renoncer aux permissions » en haut de la page : l’adresse du token et deux interrupteurs s’affichent.

* **Renoncer à la permission de gel**
* **Renoncer à la permission de mint**

Cochez ce qui vous concerne, vérifiez, puis cliquez sur « Abandonner les permissions sélectionnées ». La page rappelle que « cette opération est irréversible : n’abandonnez que les permissions dont vous n’aurez plus besoin ».

<figure><img src="../.gitbook/assets/en-sui2-manage-revoke.png" alt="Opérations de gestion des tokens"><figcaption><p>Gestion des tokens : zone d’action de l’onglet</p></figcaption></figure>

### 4. Confirmez dans le portefeuille

Confirmez la transaction dans la fenêtre du portefeuille. Les frais sont de 0 SUI : seul le gas réseau s’applique.

## Résultat et points importants

* L’abandon d’une permission est **irréversible** : après avoir renoncé au mint, plus aucun token ne peut être créé ; après avoir renoncé au gel, plus aucune adresse ne peut être gelée ni dégelée.
* Seul un portefeuille détenant la permission concernée peut exécuter l’opération ; si elle a été transférée, l’opération est impossible.
* Vérifiez le token et le type de permission avant de valider, pour ne pas compromettre vos opérations futures.
* Les frais de service de cette opération sont de 0 SUI : seul le gas réseau s’applique.

## Questions fréquentes

### Q : Où se trouve l’entrée pour renoncer aux permissions ?

**R :** Ouvrez « Gérer les tokens », sélectionnez le token, puis cliquez sur l’onglet « Renoncer aux permissions ». Aucune page dédiée n’est nécessaire.

### Q : Peut-on récupérer une permission abandonnée ?

**R :** Non. Une permission abandonnée on-chain ne peut pas être restaurée : vérifiez le token et le type de permission avant l’opération.

### Q : Quelle différence entre renoncer au mint et renoncer au gel ?

**R :** Après avoir renoncé au mint, vous ne pouvez plus créer de nouveaux tokens ; après avoir renoncé au gel, vous ne pouvez plus geler ni dégeler d’adresses. Les deux permissions peuvent être abandonnées séparément.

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
