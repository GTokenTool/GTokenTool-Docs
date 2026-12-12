---
description: "Déroulé complet de la création de token en un clic sur TON"
---

# Créer un token sur TON en un clic

**[Ouvrir l'outil](https://ton.gtokentool.com/create)** <!-- tool-cta -->

**L’outil de création de token en un clic sur TON** est une solution d’émission pensée pour les équipes de projet et les développeurs qui veulent lancer un token personnalisé sur TON en quelques instants. Avec **zéro ligne de code, une confirmation on-chain ultra-rapide et un haut niveau de sécurité et de conformité**, il permet de personnaliser les paramètres du token et de déployer le contrat en un clic.

Sur le site TON de GTokenTool, renseignez le nom, le symbole, les décimales, la quantité initiale frappée, la description et le logo du token, connectez votre portefeuille et signez la transaction de déploiement : votre Jetton est émis sur TON, sans écrire de code.

## Tutoriel vidéo

{% embed url="https://youtu.be/O-lJQJFjF0A" %}

## Prérequis

1. Un portefeuille Tonkeeper ([tutoriel d’installation du portefeuille Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Les frais de service de la plateforme sont de **5 TON** ; le gas on-chain est facturé en plus, selon le montant affiché sur la page de confirmation du portefeuille. Prévoyez 5 TON pour les frais, plus un peu de gas.
3. Logo du token : une image de moins de 1 Mo, idéalement un PNG 256×256 à fond transparent ; vous pouvez aussi utiliser directement un lien d’image.
4. Informations du token : nom complet, symbole, décimales (9 par défaut), quantité initiale frappée, description (facultative).
5. Le mainnet TON est utilisé par défaut ; pour le testnet, ajoutez `?testnet` à la fin de l’URL.

## Étapes

### 1. Connecter le portefeuille

Ouvrez la page d’émission [https://ton.gtokentool.com/create](https://ton.gtokentool.com/create) et cliquez sur « Connecter le portefeuille » en haut à droite.

Dans la fenêtre qui s’ouvre, choisissez **Wallets**, puis **Tonkeeper**, et confirmez la connexion dans le portefeuille.

<figure><img src="../.gitbook/assets/en-ton2-connect-wallet.png" alt=""><figcaption><p>Cliquez sur « Connecter le portefeuille » en haut à droite</p></figcaption></figure>

### 2. Renseigner les informations du token

**Logo :** cliquez sur « Téléverser une image » et choisissez une image locale (1 Mo maximum) ; vous pouvez aussi coller directement un lien d’image dans le champ. Un PNG 256×256 à fond transparent est recommandé.

**Nom complet :** le nom du token, par exemple `GToken exemple`, avec des espaces autorisés, généralement 1 à 3 mots.

**Symbole :** le ticker affiché dans le solde du portefeuille, par exemple `GTD`, généralement 3 à 5 lettres majuscules.

**Décimales :** le nombre de décimales, 9 par défaut, ce qui correspond aussi à la valeur par défaut de TON.

**Quantité initiale :** le nombre de tokens frappés et envoyés au portefeuille créateur lors du déploiement ; les décimales sont acceptées.

**Description :** facultative, une phrase pour présenter le projet.

<figure><img src="../.gitbook/assets/en-ton2-create-form.png" alt=""><figcaption><p>Renseignez les informations du token</p></figcaption></figure>

### 3. Vérifier les frais et déployer

Le « Détail des frais » en bas de page indique les frais de service de **5 TON** ; le gas on-chain correspond au montant affiché sur la page de confirmation du portefeuille.

Une fois les informations vérifiées, cliquez sur « Déployer », confirmez la transaction dans Tonkeeper et réglez les frais, puis attendez la confirmation on-chain. (Le titre de la fenêtre du portefeuille peut afficher Keeper : c’est le même portefeuille. Tant que le portefeuille n’est pas connecté, le bouton affiche « Connecter le portefeuille » et ne devient « Déployer » qu’après la connexion.)

<figure><img src="../.gitbook/assets/en-ton3-create-deploy.png" alt=""><figcaption><p>Confirmez la transaction dans le portefeuille</p></figcaption></figure>

### 4. Après le déploiement

Une fois le déploiement réussi, la page redirige automatiquement vers la fiche du token, où vous pouvez consulter l’adresse du contrat, les détenteurs et les informations du token.

* Pour émettre des tokens supplémentaires, modifier le nom, le symbole ou la description, ou renoncer aux droits d’administrateur, passez par « Gérer le token ».
* Le nouveau token n’apparaît pas automatiquement dans la liste des actifs de Tonkeeper : vous pouvez activer son affichage manuellement dans les « Paramètres des tokens » du portefeuille.

## Résultat et points importants

* La redirection vers la fiche du token et la présence de l’adresse du contrat dans l’explorateur de blocs TON signifient que le déploiement est terminé.
* Frais de service 5 TON, gas on-chain en plus ; le montant exact est celui de la page de confirmation du portefeuille.
* Le portefeuille créateur est l’administrateur du token : il peut modifier le nom, le symbole, la description et le logo, et émettre des tokens supplémentaires ; une fois les retouches terminées, il peut renoncer aux droits d’administrateur (frais de service 2 TON, gas en plus, opération irréversible).

## Questions fréquentes

### Q : Que signifie le message d’erreur 503 ?

**R :** La connexion réseau est instable ; actualisez la page et réessayez.

### Q : Pourquoi le token n’apparaît-il pas dans Tonkeeper ?

**R :** Vérifiez d’abord l’adresse du portefeuille : une adresse TON existe en plusieurs versions, il faut utiliser celle réellement employée pour l’émission ; vérifiez ensuite que le token est bien activé dans les « Paramètres des tokens » du portefeuille.

### Q : Combien de TON faut-il prévoir dans le portefeuille d’émission ?

**R :** 5 TON de frais de service, plus le gas on-chain. Prévoyez 5 TON pour les frais, puis un peu de gas.

### Q : Y a-t-il une limite de caractères pour le nom et le symbole ?

**R :** Suivez les indications de la page : le nom complet fait généralement 1 à 3 mots, le symbole 3 à 5 lettres majuscules.

### Q : Peut-on modifier les informations du token après le déploiement ?

**R :** Oui. Le portefeuille créateur est l’administrateur : dans « Gérer le token », il peut modifier le nom, le symbole, la description et le logo, et émettre des tokens supplémentaires ; une fois les retouches terminées, il peut renoncer aux droits (frais de service 2 TON, gas en plus, opération irréversible).

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoignez le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [Abonnez-vous à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre purement indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et investir ou trader ces actifs comporte un risque majeur. **Investissez avec prudence.**
