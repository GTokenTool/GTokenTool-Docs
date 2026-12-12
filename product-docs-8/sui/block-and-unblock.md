---
description: "Bloquer et débloquer des adresses sur Sui : gelez ou dégelez des comptes depuis la page de gestion."
---

# Guide : bloquer et débloquer des adresses sur Sui

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/Token/management)** <!-- tool-cta -->

La page de gestion des tokens Sui de GTokenTool intègre les fonctions de gel et de dégel : ouvrez « Gérer les tokens », recherchez ou sélectionnez un token, puis basculez sur l’onglet « Geler le compte / Dégeler le compte » pour ajouter une adresse à la liste noire ou l’en retirer. Le blocage global et sa levée sont aussi disponibles, sans changer de page.

Condition indispensable : le token doit avoir été émis avec la fonction de liste noire activée, et le portefeuille de gestion doit détenir la permission de gel correspondante. Les frais de service de la plateforme sont de **1 SUI / transaction**, auxquels s’ajoute le gas du réseau.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Prévoyez au moins **2 SUI** dans le portefeuille : 1 SUI de frais de service, plus de quoi couvrir le gas du réseau.
3. Le token doit avoir été émis avec la fonction « Liste noire » activée, et le portefeuille connecté doit détenir la permission de gel.

## Étapes

### 1. Ouvrez la gestion des tokens et connectez le portefeuille

Gérer les tokens : [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

En haut à droite, vérifiez que le réseau est « Mainnet » et cliquez sur « Connecter le wallet ». Sui Wallet (Slush) est recommandé.

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Connexion du portefeuille en haut à droite"><figcaption><p>En haut à droite, vérifiez Mainnet et cliquez sur « Connecter le wallet »</p></figcaption></figure>

### 2. Recherchez ou sélectionnez le token

Saisissez l’adresse du token dans « Rechercher un token » et cliquez sur « Rechercher », ou cliquez directement sur le token concerné dans « Mes tokens ».

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="Recherche ou sélection du token"><figcaption><p>Recherchez un token ou sélectionnez-le dans « Mes tokens »</p></figcaption></figure>

### 3. Gelez le compte (bloquez une adresse)

Cliquez sur l’onglet « Geler le compte », puis saisissez dans « Adresse » l’adresse à bloquer :

* **Bloquer** : ajoute l’adresse à la liste noire
* **Blocage global** : bloque d’un coup tous les transferts de ce token, utile pour stopper une urgence
* **Lever le blocage global** : rétablit les transferts globaux

<figure><img src="../.gitbook/assets/en-sui2-manage-freeze.png" alt="Opérations de gestion des tokens"><figcaption><p>Gestion des tokens : zone d’action de l’onglet</p></figcaption></figure>

Vérifiez l’adresse, cliquez sur le bouton correspondant et confirmez la transaction dans la fenêtre du portefeuille (frais 1 SUI).

### 4. Dégelez le compte (débloquez une adresse)

Cliquez sur l’onglet « Dégeler le compte », saisissez l’adresse à débloquer, cliquez sur « Débloquer » et confirmez dans le portefeuille.

<figure><img src="../.gitbook/assets/en-sui2-manage-unfreeze.png" alt="Opérations de gestion des tokens"><figcaption><p>Gestion des tokens : zone d’action de l’onglet</p></figcaption></figure>

### 5. Consultez le résultat

Une fois l’opération réussie, la page affiche un hash de transaction ; cliquez dessus pour voir le résultat sur Suiscan.

## Résultat et points importants

* En cas de succès, un hash de transaction s’affiche et la transaction est visible sur Suiscan.
* Une adresse bloquée ne peut plus recevoir ni envoyer ce token ; le déblocage rétablit les transferts.
* Seuls les tokens émis avec la liste noire et dont le portefeuille de gestion détient la permission de gel peuvent exécuter ces opérations.
* Les frais de service sont de **1 SUI / transaction** (montant affiché sur la page), plus le gas réseau ; le blocage global et le blocage simple sont facturés séparément.

## Questions fréquentes

### Q : Où se trouve l’entrée du blocage ?

**R :** Ouvrez « Gérer les tokens », sélectionnez le token, puis cliquez sur l’onglet « Geler le compte » ou « Dégeler le compte ». Aucune page dédiée n’est nécessaire.

### Q : Pourquoi un message indique-t-il que le blocage est impossible ?

**R :** Le token doit avoir été émis avec la fonction « Liste noire » activée, et le portefeuille connecté doit détenir la permission de gel. Les deux conditions sont indispensables.

### Q : Peut-on débloquer une adresse après l’avoir bloquée ?

**R :** Oui. Basculez sur « Dégeler le compte », saisissez l’adresse et validez une fois.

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
