---
description: "Burner des tokens sur Sui : détruisez des tokens détenus depuis la page de gestion."
---

# Guide : burner des tokens sur Sui

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/Token/management)** <!-- tool-cta -->

La page de gestion des tokens Sui de GTokenTool intègre le burn : ouvrez « Gérer les tokens », recherchez ou sélectionnez un token, puis basculez sur l’onglet « Burner des tokens » pour détruire les tokens présents dans le portefeuille, sans changer de page. Le burn réduit définitivement l’offre totale et l’opération est entièrement on-chain.

Les frais de service de la plateforme sont de **1 SUI / transaction**, auxquels s’ajoute le gas du réseau.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Prévoyez au moins **2 SUI** dans le portefeuille : 1 SUI de frais de service, plus de quoi couvrir le gas du réseau.
3. Les tokens à détruire doivent se trouver dans le portefeuille connecté.

## Étapes

### 1. Ouvrez la gestion des tokens et connectez le portefeuille

Gérer les tokens : [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

En haut à droite, vérifiez que le réseau est « Mainnet » et cliquez sur « Connecter le wallet ». Sui Wallet (Slush) est recommandé.

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Connexion du portefeuille en haut à droite"><figcaption><p>En haut à droite, vérifiez Mainnet et cliquez sur « Connecter le wallet »</p></figcaption></figure>

### 2. Recherchez ou sélectionnez le token

Saisissez l’adresse du token dans « Rechercher un token » et cliquez sur « Rechercher », ou cliquez directement sur le token à détruire dans « Mes tokens ».

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="Recherche ou sélection du token"><figcaption><p>Recherchez un token ou sélectionnez-le dans « Mes tokens »</p></figcaption></figure>

### 3. Basculez sur « Burner des tokens » et saisissez la quantité

Cliquez sur l’onglet « Burner des tokens » en haut de la page, puis saisissez dans « Montant » le nombre de tokens à détruire.

<figure><img src="../.gitbook/assets/en-sui2-manage-burn.png" alt="Opérations de gestion des tokens"><figcaption><p>Gestion des tokens : zone d’action de l’onglet</p></figcaption></figure>

### 4. Cliquez sur « Burner » et confirmez dans le portefeuille

Vérifiez la quantité, cliquez sur « Burner » et confirmez la transaction dans la fenêtre du portefeuille. La page affiche des frais de 1 SUI.

### 5. Consultez le résultat

Une fois la transaction réussie, la page affiche un hash de transaction ; cliquez dessus pour voir le burn sur Suiscan.

## Résultat et points importants

* La page affiche un hash de transaction visible sur Suiscan : le burn a réussi.
* Le burn **réduit définitivement l’offre totale et ne peut pas être annulé** : vérifiez le token et la quantité avant de signer.
* Il faut détenir la permission du token concerné (TreasuryCap) pour burner ; seul le solde du portefeuille connecté peut être détruit.
* Les frais de service sont de **1 SUI / transaction**, plus le gas réseau.

## Questions fréquentes

### Q : Où se trouve l’entrée du burn ?

**R :** Ouvrez « Gérer les tokens », recherchez ou sélectionnez le token, puis cliquez sur l’onglet « Burner des tokens » en haut de la page.

### Q : Peut-on annuler un burn ?

**R :** Non. Le burn réduit définitivement l’offre totale et la transaction ne peut pas être annulée une fois confirmée. Vérifiez la quantité avec attention.

### Q : Pourquoi un message indique-t-il que je n’ai pas la permission ?

**R :** Le burn exige de détenir le TreasuryCap de ce token (permission de mint et de burn). Si la permission a été transférée à une autre adresse ou abandonnée, l’opération est impossible.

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
