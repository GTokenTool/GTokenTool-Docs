---
description: "Un mécanisme innovant qui séduit le monde entier : échange sans swap et délai anti-sandwich entre deux transactions."
---

# Token ERC314

## Tutoriel vidéo

{% embed url="https://youtu.be/EJruZv9vP_w" %}

## 1. Présentation

Le protocole 314 est un nouveau standard de token expérimental, conçu pour réduire les frais de transaction élevés et les approbations fastidieuses. Contrairement aux swaps classiques, le protocole 314 introduit un fonctionnement inédit où « transférer, c’est trader ».

* Achat : l’utilisateur envoie du BNB à l’adresse du contrat et reçoit des tokens
* Vente : l’utilisateur envoie des tokens à l’adresse du contrat et reçoit du BNB
* Délai entre transactions : un utilisateur ne peut effectuer qu’une transaction toutes les 30 s
* Verrouillage du pool : sur la plage de blocs définie, le projet ne peut pas retirer le pool

## 2. Étapes

Astuce : installez d’abord l’extension MetaMask, guide : [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

### (1) Connecter le portefeuille

Rendez-vous sur la page de création : [https://token.gtokentool.com/#/](https://token.gtokentool.com/#/), cliquez en haut à droite, connectez MetaMask et basculez sur le mainnet (ici, nous prenons le testnet BSC en exemple).

Remarque : la chaîne utilisée est par défaut celle du portefeuille.

Une fois la connexion faite, votre « adresse de portefeuille » s’affiche, comme ci-dessous :

<figure><img src="https://lh7-us.googleusercontent.com/2gNL5Tmk66SC-5n-yP0q19PqA9mMByVVBFVPL06RtlpuPGp4dEzc1c7pNFsAV9SFE-9jfi-XGST3CXL4XZ524Jd2rHHPLsjaObZ-2doNmmVO4DZvMmjZDrlrcwKdYdLDnH4a9hUHSpjFIUreeHG3dF4" alt=""><figcaption><p>Connecter le portefeuille</p></figcaption></figure>

### (2) Choisir le modèle de token

Ouvrez la liste déroulante et choisissez « ERC314 ».

<figure><img src="https://lh7-us.googleusercontent.com/qvc8KnVqywG9WzZDdcABeWpjHI5qO6CEHBQbDGj4r3lxOMc7HRcIUpQeqBqp-OecfoB6W6m2fbnxEX1OuJfHmIPE1PKqx_9oI9DZGUrUTJfRWHC-2dmQi6oOytQRWcorwnctEYmX3mEAlXYV5Pd4PlI" alt=""><figcaption><p>Choisir ERC314</p></figcaption></figure>

### (3) Renseigner les informations du token

Renseignez les informations du token dans l’ordre. Imaginons que nous créons un token nommé « G TOKEN », avec les valeurs suivantes :

* **Nom complet du token :**&#x47; TOKEN
* **Symbole du token :**&#x47; T
* **Décimales du token :**&#x31;8 (nombre de chiffres après la virgule)
* **Offre totale :**&#x31;0000 (quantité de tokens)
* **Frais marketing (%) :**&#x32; (entier requis)
* **Frais de burn (%) :**&#x32; (entier requis)
* **Adresse du portefeuille marketing :**&#x30;x89ed16F6BCb78d05d38E4765C10CF89e2a782D77
* **Solde de tokens de liquidité à saisir :**&#x32;000 (quantité de tokens à ajouter au pool, sans dépasser l’offre totale)
* **Verrouillage pendant N heures :**&#x33;7025
* **Frais de dividendes aux détenteurs (%) :**&#x33; (entier requis)
* **Détention minimale pour les dividendes :**&#x31;000
* **Burn du pool par heure (‰) :**&#x35;

<figure><img src="https://lh7-us.googleusercontent.com/8b8YwuccKdRGR7aP1j0k-ae-xjdyBDw7Ylspd1UZQxkG86WRUVu49i5MNrK_ELZVMN3nT9rgsuXcSGAar794UxHt2rLLULRwZ9ovb1BLUmQFREvBTo2qtaAOWrej4rQOCxFalzf9LgOJfAACh_KEaHk" alt="" width="563"><figcaption><p>Renseigner les informations du token</p></figcaption></figure>

Une fois les champs remplis, cliquez sur « `Créer le token` » et payez le gas : c’est terminé.

## Questions fréquentes (FAQ)

### Q : Pourquoi peut-on transférer le token sans pouvoir le trader ?

**R :** Une fois le token créé, il ne permet que des transferts. Pour le rendre négociable, il faut d’abord créer un pool de liquidité sur PancakeSwap. Guide : [https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity](https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity)

### Q : Dans quelle devise le portefeuille marketing et les dividendes sont-ils versés ?

**R :** Le portefeuille marketing et les dividendes aux détenteurs sont versés dans la devise de gas de la chaîne (BNB sur BNB Chain).

### Q : Les fonctions du portefeuille marketing restent-elles actives après l’abandon de propriété ?

**R :** Si le portefeuille marketing et le portefeuille de propriété sont identiques, abandonner la propriété n’empêche pas d’utiliser les fonctions du portefeuille marketing : vous pouvez toujours ajouter et retirer de la liquidité et piloter celle-ci.

### Q : Comment calculer le prix initial du token ?

**R :** Prix initial = « solde de tokens de liquidité » ÷ « montant du premier envoi de BNB »

### Q : Peut-on trader ou apparier en USDT ou en WBNB avec le protocole 314 ?

**R :** Non. Les transactions du protocole 314 se font uniquement en BNB.

### Q : Pourquoi Ave n’affiche-t-il pas de chandeliers ?

**R :** Ave applique un délai : après l’ajout de liquidité, il faut plusieurs transactions avant que les chandeliers ne s’affichent.

### Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
