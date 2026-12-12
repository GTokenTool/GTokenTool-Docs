---
description: "Lancez une campagne IDO : horaires, quotas, taux de conversion et jusqu’à 8 niveaux de parrainage, avec un modèle de site projet au choix."
---

# Créer un IDO

**[Ouvrir l'outil](https://www.gtokentool.com/fr/idov2?chainId=56)** <!-- tool-cta -->

Un IDO est la vente publique de tokens d’un projet sur la chaîne : les utilisateurs échangent une devise donnée contre des tokens du projet à un taux fixe, les fonds levés arrivent en temps réel à l’adresse de réception que vous indiquez, puis chaque participant récupère ses tokens sur la page de l’IDO.

La création de l’IDO couvre les réglages de base : horaires, quotas, taux de conversion et récompenses de parrainage. Le nom du projet, le logo, la bannière, les liens sociaux et le token du projet se renseignent ensuite dans la console. La plateforme prélève 2 % de frais sur le montant levé.



## Prérequis

1. Un portefeuille EVM ([guide d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), avec de la monnaie native pour les frais de déploiement et le gas.
2. Le choix de la devise de participation (BNB ou un ERC-20).
3. Si vous activez les récompenses de parrainage payées en token du projet, préparez ces tokens et déposez-les au préalable dans la console.
4. Les informations du projet : nom, logo, bannière, site officiel et liens sociaux. Elles peuvent être ajoutées après la création, dans la console.
5. Facultatif : votre propre nom de domaine, si vous voulez présenter le projet sous la forme d’un site dédié. Il n’est pas nécessaire pour créer l’IDO.

## Étapes

### 1. Connectez le portefeuille et choisissez le réseau

Ouvrez [https://www.gtokentool.com/idov2?chainId=56](https://www.gtokentool.com/idov2?chainId=56), connectez le portefeuille et choisissez le réseau. Les frais de déploiement et les frais de plateforme s’affichent selon le réseau courant.

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Saisie des paramètres de l’IDO</p></figcaption></figure>

### 2. Définissez les dates de début et de fin

<figure><img src="../.gitbook/assets/en-mx2-ido-1.png" alt=""><figcaption><p>Réglage des dates d’ouverture et de clôture des souscriptions</p></figcaption></figure>

* **Date de début** : les utilisateurs ne peuvent souscrire qu’à partir de ce moment.
* **Date de fin** : elle doit être postérieure à la date de début.

Ces deux dates restent modifiables dans la console après la création.

### 3. Choisissez la devise de paiement et le taux de conversion

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Choix de la devise de paiement et du taux de conversion</p></figcaption></figure>

* **Devise payée par l’utilisateur (devise de levée)** : ce avec quoi les utilisateurs achètent — BNB, ou l’adresse de n’importe quel ERC-20. Ce n’est pas le token du projet qu’ils recevront.
* **Achat minimum / maximum** : les bornes basse et haute par adresse. Vide signifie aucune limite.
* **Taux de conversion** : indiquez « combien de tokens du projet pour 1 devise de participation ». Par exemple `10000` signifie 1 BNB = 10000 tokens du projet. Le taux n’est plus modifiable après la création.
* **Adresse de réception** : les fonds déposés par les utilisateurs y arrivent en temps réel.

### 4. Configurez les récompenses de parrainage (facultatif)

En activant « Récompenses de parrainage », vous pouvez définir jusqu’à **8 niveaux**, chacun reversant à l’invite du niveau correspondant un pourcentage du montant souscrit par l’utilisateur, avec un maximum de 100 % par niveau.

Deux devises de paiement au choix :

* **Payer immédiatement dans la devise de participation** : la récompense est envoyée à l’invite au moment de la souscription, dans la devise de participation, et arrive aussitôt.
* **Payer en token du projet** : la récompense est convertie en tokens du projet et récupérée en même temps que la part souscrite par l’utilisateur. Cette option exige d’avoir associé le token du projet et déposé un solde dans la console.

<figure><img src="../.gitbook/assets/en-mx-ido-referral.png" alt=""><figcaption><p>Réglage des niveaux de parrainage</p></figcaption></figure>

### 5. Adresse vanity (facultatif)

Dans « Adresse vanity », saisissez un suffixe hexadécimal et cliquez sur `Démarrer le balayage` : la page cherche en arrière-plan une adresse de contrat se terminant par ces caractères. Vous pouvez aussi créer sans balayer ; l’adresse sera alors générée à partir d’un horodatage.

### 6. Choisissez le modèle de site projet

<figure><img src="../.gitbook/assets/en-mx2-ido-2.png" alt=""><figcaption><p>Choix du modèle de site projet</p></figcaption></figure>

À la création, vous pouvez choisir un modèle de site pour cette campagne ; la console reprend ensuite le même par défaut :

* **#1 Classique, une colonne** : noir absolu, minimaliste.
* **#2 Console spatiale** : noir et or, affiche à gauche et console d’achat à droite.
* **#3 Aurora** : dégradés profonds et glassmorphism.
* **#4 Sérénité** : esprit papier de riz et zen, affiche pleine largeur avec carte de souscription à droite.
* **#5 Horizon** : texture papier crème, visuel révélé au défilement avec panneau de souscription à droite.

<figure><img src="../.gitbook/assets/en-mx-ido-templates.png" alt=""><figcaption><p>Choix du modèle de site projet</p></figcaption></figure>

### 7. Vérifiez les frais et créez

Le bas de page affiche les frais de service de déploiement et les « 2 % de frais de plateforme sur le montant levé ». Après vérification des paramètres, cliquez sur `Confirmer la création de l’IDO` et payez les frais de déploiement et le gas dans le portefeuille.

Une fois la création réussie, la page attribue un domaine temporaire à cette campagne, que vous pouvez ouvrir pour voir le site du projet.

<figure><img src="../.gitbook/assets/en-mx2-ido-submit.png" alt=""><figcaption><p>Vérification des frais avant la création de l’IDO</p></figcaption></figure>

## Résultat et points importants

Rendez-vous dans [Mes IDO](https://www.gtokentool.com/idov2/list?chainId=56), sélectionnez la campagne et ouvrez la console pour poursuivre :

* **Compléter les informations du projet** : nom, description, logo, bannière, site officiel, Telegram, Twitter, etc., affichés sur le site du projet.
* **Modifier les dates et les quotas** : dates de début et de fin, achat minimum et maximum par adresse, adresse de réception.
* **Associer le token du projet et déposer un solde** : définissez le token que les utilisateurs récupéreront et alimentez le pool de récompenses ; vous pouvez aussi choisir si la récupération est immédiate.
* **Activer les options** : achats répétés, mode sans participation (recevoir des récompenses de parrainage sans participer à l’IDO), affichage du montant total levé, montant de vente privée virtuelle, etc.
* **Ajuster les récompenses de parrainage** : les niveaux restent modifiables.
* **Associer votre propre domaine** : achetez un domaine chez un registrar et configurez les enregistrements indiqués par la console ; le site du projet sera alors accessible via votre domaine. Si la configuration vous dépasse, contactez l’administrateur pour obtenir de l’aide.

## Questions fréquentes

### Q : Les fonds déposés par les utilisateurs passent-ils d’abord par la plateforme ?

**R :** Non. Lors d’un paiement, les fonds arrivent en temps réel à l’adresse de réception que vous avez indiquée ; la plateforme prélève 2 % de frais sur le montant levé.

### Q : Le taux de conversion est-il modifiable après la création ?

**R :** Non. Il est figé à la création : pour le changer, il faut créer une nouvelle campagne IDO. Les dates, les quotas et l’adresse de réception restent ajustables dans la console.

### Q : Quand les utilisateurs reçoivent-ils leurs tokens du projet ?

**R :** Il faut d’abord associer le token du projet dans la console et alimenter le pool de récompenses, puis la distribution suit le réglage « récupération immédiate ». Sans association ni solde suffisant dans le pool, les utilisateurs ne peuvent pas récupérer leurs tokens.

### Q : Combien de niveaux de parrainage au maximum, et payés comment ?

**R :** Jusqu’à 8 niveaux. Le paiement peut se faire immédiatement dans la devise de participation, ou en tokens du projet remis au moment de la récupération.

### Q : Peut-on changer le domaine de l’IDO ?

**R :** Oui. Un domaine temporaire est attribué à la création ; une fois votre domaine associé, le site du projet est accessible via celui-ci. Le domaine doit être acheté et configuré chez un registrar.

### Q : Pourquoi la création de l’IDO échoue-t-elle ?

**R :** Le plus souvent : date de fin antérieure à la date de début, adresse de la devise de participation illisible, format du taux ou du quota incorrect, adresse de réception erronée, ou monnaie native insuffisante pour les frais. La page liste le motif précis avant l’envoi.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion proposé sur cette plateforme. Le cours des actifs virtuels est très volatil et investir ou négocier des actifs virtuels comporte des risques considérables. **Investissez avec prudence.**
