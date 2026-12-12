---
description: "Créer un token sur Sui en un clic : connectez le portefeuille, remplissez les paramètres et signez."
---

# Guide : créer un token sur Sui

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/Token/createToken)** <!-- tool-cta -->

L’outil de création de tokens Sui de GTokenTool ne demande aucune ligne de code : connectez le portefeuille, saisissez le nom et le symbole, importez le logo, puis signez une seule fois pour déployer le token sur Sui. Le nom, le symbole et la précision sont inscrits dans les métadonnées on-chain et ne pourront plus être modifiés après l’émission ; l’offre totale fixe la quantité du premier mint.

Les frais de service de la plateforme sont de **10 SUI / transaction**, auxquels s’ajoute le gas du réseau.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Si vous n’avez installé aucun de ces deux portefeuilles, le portefeuille Web3 OKX fonctionne aussi.
3. Prévoyez au moins **11 SUI** dans le portefeuille : 10 SUI de frais de service, plus de quoi couvrir le gas du réseau ; un solde insuffisant fait échouer l’émission.
4. Sur mobile, privilégiez le portefeuille Web3 OKX : TP Wallet ne permet pas d’importer de logo.

## Étapes

### 1. Ouvrez la page de création de token et connectez le portefeuille

Créer un token : [https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

Une fois sur la page, vérifiez en haut à droite que le réseau est bien **Mainnet**, cliquez sur « Connecter le wallet » et autorisez la connexion dans l’extension de portefeuille. Une fois connecté, votre adresse s’affiche en haut à droite.

<figure><img src="../.gitbook/assets/en-sui3-create-token-connect.png" alt="Connexion du portefeuille en haut à droite"><figcaption><p>En haut à droite, vérifiez Mainnet et cliquez sur « Connecter le wallet »</p></figcaption></figure>

### 2. Remplissez les informations de base

La section « Informations de base » comporte quatre champs :

* **Nom du token :** 32 caractères maximum, uniquement des lettres, des chiffres et de la ponctuation en alphabet latin.
* **Symbole du token :** 8 caractères maximum, le premier caractère ne peut pas être un chiffre.
* **Précision du token :** 9 recommandé ; avec une précision de 9, l’offre totale maximale est de 10,000,000,000.
* **Offre totale :** nombre entier uniquement ; la totalité est mintée sur le portefeuille connecté.

<figure><img src="../.gitbook/assets/en-sui3-create-token-base-info.png" alt="Saisie des informations de base"><figcaption><p>Informations de base : nom, symbole, précision et offre totale</p></figcaption></figure>

### 3. Importez le logo et la description (facultatif)

* **Logo du token (obligatoire) :** formats PNG / JPG / GIF / WebP ; importez une image ou collez directement un lien. Privilégiez une image carrée (1000×1000).
* **Description du token (facultatif) :** un court texte de présentation, 320 caractères maximum, enregistré dans les métadonnées avec le logo.

### 4. Choisissez les options

Les « options de fonctionnalités » modifient les capacités du contrat on-chain et ne peuvent pas être ajoutées après l’émission : choisissez-les selon vos besoins.

* **Activer la liste noire :** après l’émission, vous pourrez bloquer des adresses depuis « Gestion des tokens → Liste noire ».
* **Suffixe personnalisé :** le suffixe fait partie du nom du module inscrit dans le contrat ; seules les minuscules sont acceptées.

<figure><img src="../.gitbook/assets/en-sui3-create-token-features.png" alt="Options de fonctionnalités"><figcaption><p>Options : liste noire et suffixe personnalisé</p></figcaption></figure>

### 5. Vérifiez puis signez l’émission

Contrôlez le « Coût de déploiement : **10 SUI** » (gas réseau en plus), cliquez sur « Émettre », puis confirmez l’autorisation et le paiement dans le portefeuille :

<figure><img src="../.gitbook/assets/en-sui3-create-token-launch.png" alt="Bouton d’émission et frais"><figcaption><p>Zone d’émission : coût de déploiement 10 SUI</p></figcaption></figure>

Une fois le déploiement terminé, consultez la transaction et les informations du token dans l’[explorateur Sui](https://suiscan.xyz/) :

<figure><img src="../.gitbook/assets/en-sui4-suiscan-coin-page.png" alt=""><figcaption><p>Page du token sur Suiscan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-suiscan-token-info.png" alt="" width="497"><figcaption><p>Informations du token sur Suiscan</p></figcaption></figure>

## Résultat et points importants

* La page affiche un hash de transaction et la transaction est visible sur Suiscan : l’émission a réussi.
* Les frais de service sont de **10 SUI / transaction**, plus le gas réseau ; un solde insuffisant entraîne un échec immédiat.
* Le nom, le symbole, la précision et les options sont inscrits dans le contrat on-chain : **ils ne peuvent pas être modifiés ni complétés après l’émission**. Vérifiez-les attentivement avant de valider.
* L’offre initiale est entièrement mintée sur le portefeuille connecté ; une fois l’émission terminée, vous pouvez minter davantage ou modifier les métadonnées depuis « Gestion des tokens ».
* Pour une première émission, testez d’abord avec des paramètres modestes, puis lancez la version définitive.

## Questions fréquentes

### Q : Peut-on modifier le nom, le symbole ou l’offre totale après l’émission ?

**R :** Le nom, le symbole et la précision ne sont pas modifiables ; l’offre initiale est fixée au moment de l’émission. Vous pouvez ensuite minter davantage via « Gestion des tokens → Minter des tokens », à condition de détenir la permission de mint.

### Q : Pourquoi le logo est-il obligatoire ?

**R :** Le logo est enregistré on-chain avec les métadonnées ; les portefeuilles et les explorateurs de blocs l’utilisent pour afficher l’icône du token. Un champ vide fait échouer l’émission.

### Q : À quoi servent la liste noire et le suffixe personnalisé ?

**R :** La liste noire donne au token la capacité de bloquer des adresses, à utiliser ensuite depuis « Gestion des tokens → Liste noire ». Le suffixe personnalisé est intégré au nom du module pour faciliter l’identification dans l’explorateur. Ni l’un ni l’autre ne peut être ajouté après l’émission.

### Q : Combien coûte la création d’un token ?

**R :** Actuellement **10 SUI / transaction**, plus le gas réseau. Le montant affiché dans « Coût de déploiement » sur la page fait foi.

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
