# Créer un token sur Tron en un clic

**[Ouvrir l'outil](https://tron.gtokentool.com/createToken)** <!-- tool-cta -->

L’outil d’émission de GTokenTool pour Tron permet de lancer sur TRON un token TRC-20 standard ou un TRC-20 avec taxe : renseignez le nom, le symbole, les décimales, l’offre totale et l’adresse administrateur, puis signez le déploiement avec votre portefeuille. Aucun code à écrire.

Les frais de déploiement de la plateforme sont fixes : **500 TRX**. L’énergie nécessaire à l’émission est louée automatiquement au prix du marché au moment où vous cliquez sur « Créer », sans staking préalable : comptez environ **720,000** d’énergie pour un token standard et **950,000** pour un token avec taxe. La page affiche le total estimé au tarif en temps réel.

## Tutoriel vidéo

{% embed url="https://youtu.be/MRlMsS9LBxg" %}

## Prérequis

1. TronLink, ou n’importe quel portefeuille de navigateur qui injecte l’objet Tron.
2. Assez de TRX dans le portefeuille : 500 TRX de frais de plateforme + la location d’énergie + un peu de bande passante ; le devis affiché sur la page fait foi.
3. Ayez en tête le nom du token, son symbole, ses décimales et son offre totale ; les décimales vont de 0 à 18 (entier), 6 par défaut.
4. Sélectionnez le réseau « Mainnet ». Vous pouvez passer au testnet pour vous familiariser avec le processus, mais les tokens émis sur le testnet n’ont aucune valeur : les deux réseaux tiennent des registres séparés.

## Étapes

### 1. Ouvrir la page d’émission et connecter le portefeuille

Ouvrez la page : [https://tron.gtokentool.com/createToken](https://tron.gtokentool.com/createToken)

Vérifiez d’abord que le réseau sélectionné en haut à droite est « Mainnet », cliquez sur « Connecter le portefeuille », puis choisissez TronLink dans la fenêtre du portefeuille et autorisez la connexion. En haut de la page, la section « Énergie » affiche l’énergie et la bande passante de l’adresse courante : inutile de staker à l’avance, le complément manquant est loué automatiquement au prix du marché lorsque vous cliquez sur « Commencer la création ».

<figure><img src="../.gitbook/assets/en-tron2-create-connect.png" alt="Connecter le portefeuille"><figcaption><p>Vérifiez le réseau en haut à droite et connectez le portefeuille</p></figcaption></figure>

### 2. Choisir le type de token

La page propose deux contrats TRC-20 :

* **Token standard** : un TRC-20 classique, sans taxe sur les transferts ; environ 720,000 d’énergie pour le déploiement.
* **Token avec taxe** : chaque transfert prélève une taxe de marché et une taxe de burn, dont les taux (0 à 100 chacun) sont définis au déploiement et ne peuvent plus être modifiés ensuite ; la part brûlée est envoyée à `0xdead`. Environ 950,000 d’énergie pour le déploiement.

Si vous voulez un token classique, choisissez simplement le token standard.

<figure><img src="../.gitbook/assets/en-tron2-create-type.png" alt="Choisir le type de token"><figcaption><p>Choisissez le token standard ou le token avec taxe</p></figcaption></figure>

### 3. Renseigner les informations du token

* **Nom complet du token** : le nom complet, par exemple `GToken`.
* **Symbole du token** : celui affiché par les portefeuilles et les sites de cotation, par exemple `GT`.
* **Décimales** : un entier de 0 à 18, 6 par défaut.
* **Offre totale** : la totalité est frappée en une fois vers l’adresse administrateur au déploiement ; le contrat n’a pas de fonction d’émission supplémentaire, l’offre ne changera donc plus.
* **Adresse administrateur** : l’adresse du portefeuille qui détiendra les tokens, en général celui qui est connecté. Elle est enregistrée comme owner du contrat et ne conserve que deux droits : transferOwnership et renounceOwnership. Aucune fonction de pause, de liste noire ou de modification des taxes n’est prévue.

<figure><img src="../.gitbook/assets/en-tron2-create-fields.png" alt="Renseigner les informations du token"><figcaption><p>Renseignez les informations du token</p></figcaption></figure>

### 4. Vérifier les frais et créer le token

Le bas du formulaire affiche en temps réel le coût de ce déploiement :

* **Frais de déploiement** : 500 TRX fixes, perçus par le contrat de la plateforme.
* **Location d’énergie** : l’énergie nécessaire à l’émission est louée automatiquement au prix du marché en temps réel ; à partir d’environ 63 TRX pour un token standard, davantage pour un token avec taxe, selon le devis affiché.
* **Bande passante** : prévoyez en plus un peu de TRX pour couvrir sa combustion.

Vérifiez que le total « Estimation nécessaire » tient dans le solde du portefeuille, cliquez sur « Commencer la création » et contrôlez la transaction dans la fenêtre TronLink avant de confirmer. Une fois la transaction confirmée on-chain, la page affiche l’adresse du contrat du nouveau token ainsi que le code source utilisé pour ce déploiement.

<figure><img src="../.gitbook/assets/en-tron2-create-fee.png" alt="Vérifier les frais et créer le token"><figcaption><p>Après vérification des frais, cliquez sur « Commencer la création »</p></figcaption></figure>

### 5. Publier le code source (facultatif)

La page fournit le code source Solidity utilisé au déploiement (Solidity v0.8.6, optimiseur activé, 200 exécutions, licence MIT). En soumettant ce code à la vérification sur TronScan, vous pouvez marquer le contrat comme open source ; la procédure est détaillée dans le guide « Ouvrir le code source d’un token ».

{% hint style="info" %}
Le prix de la location d’énergie varie avec le marché : avant de valider, fiez-vous au total « Estimation nécessaire » affiché sur la page.
{% endhint %}

## Résultat et points importants

* La page affiche l’adresse du contrat et celle-ci est visible sur [TronScan](https://tronscan.org) : le déploiement a réussi.
* L’offre totale est frappée en une seule fois au déploiement ; aucune émission supplémentaire n’est possible ensuite.
* Sur un token avec taxe, la taxe de marché et la taxe de burn sont figées au déploiement et ne peuvent plus être modifiées ; la part brûlée est envoyée à `0xdead`.
* L’owner ne dispose que des droits de transfert et d’abandon de propriété : aucune fonction de pause, de liste noire ou de modification des taxes.
* Le testnet et le mainnet sont deux chaînes indépendantes : un token émis sur le testnet n’apparaît jamais sur le mainnet.

## Questions fréquentes

### Q : Faut-il staker de l’énergie à l’avance pour émettre un token ?

**R :** Non. L’énergie manquante est louée automatiquement au prix du marché lorsque vous cliquez sur « Commencer la création » ; il suffit de laisser assez de TRX dans le portefeuille pour les frais de plateforme, la location et la bande passante.

### Q : Combien de TRX faut-il prévoir au total ?

**R :** 500 TRX de frais de plateforme fixes, plus la location d’énergie et un peu de bande passante. La page affiche le total « Estimation nécessaire » : il n’y a pas de seuil fixe en TRX.

### Q : Peut-on émettre des tokens supplémentaires après le déploiement ?

**R :** Non. Le token standard comme le token avec taxe frappent la totalité de l’offre dans le constructor, et le contrat n’a pas de méthode mint.

### Q : Comment choisir entre token standard et token avec taxe ?

**R :** Sans taxe sur les transferts, prenez le token standard. Si chaque transfert doit prélever une taxe de marché et une taxe de burn, prenez le token avec taxe : les deux taux sont fixés au déploiement et ne peuvent plus être modifiés ensuite.

### Q : Comment rendre le contrat open source sur TronScan ?

**R :** Soumettez à la vérification TronScan le code source Solidity fourni par la page (v0.8.6, optimiseur 200 exécutions, licence MIT). Une fois la vérification validée, le contrat apparaît comme open source.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
