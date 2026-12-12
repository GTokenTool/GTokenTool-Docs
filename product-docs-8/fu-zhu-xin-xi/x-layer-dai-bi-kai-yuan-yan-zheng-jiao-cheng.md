---
description: "Vérifier et publier le code source d’un token X Layer sur l’explorateur OKLink"
---

# Vérifier et publier le code source d’un token X Layer

**[Ouvrir l'outil](https://www.gtokentool.com/fr/managetokens?chainId=196)** <!-- tool-cta -->

Beaucoup d’utilisateurs créent un token avec GTokenTool sans savoir comment le rendre open source. Ce guide explique comment vérifier et publier le code source d’un token X Layer (la chaîne OK).

## **Qu’est-ce que l’open source ?** <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

Rendre un token open source, c’est exposer publiquement et intégralement le code du contrat : n’importe qui peut consulter votre code depuis un explorateur de blocs et voir d’un coup d’œil s’il contient une porte dérobée. L’objectif est avant tout de rassurer les utilisateurs.

## **Étapes de publication d’un token X Layer** <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### **1. Accéder à la gestion des tokens** Commencez par ouvrir la page de gestion des tokens : [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

Une fois la page ouverte, sélectionnez la chaîne X Layer et connectez le portefeuille.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>Connectez le portefeuille et sélectionnez la chaîne X Layer</p></figcaption></figure>

### **2. Sélectionner le token pour ouvrir la console**

### **3. Cliquer sur « Ouvrir l’explorateur de blocs »**

### **4. Cliquer sur « Contrat »**

### **5. Cliquer sur « Vérifier le contrat »**

### 6. Renseigner les paramètres correspondants

**Adresse du contrat :** saisissez l’adresse du contrat du token.

**Type de compilateur :** Solidity (SingleFile)

**Version du compilateur :** v0.8.6+commit.11564f7e

Une fois les champs remplis, cliquez sur « Suivant ».

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>Renseignez les paramètres correspondants</p></figcaption></figure>

### 7. Sélectionner les paramètres correspondants

**Optimisation activée :** Oui

**Optimisation (runs) :** 200

**Basé sur l’IR :** Non

**Type de licence open source :** MIT License (MIT)

**Version de la machine virtuelle :** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>Sélectionnez les paramètres correspondants</p></figcaption></figure>

### 8. Copier le code source

Revenez à la console et cliquez sur « Copier le code source ».

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>Copier le code source</p></figcaption></figure>

Une fois le code copié, collez-le dans la page de vérification.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>Collez le code source du contrat</p></figcaption></figure>

### 9. Cliquer sur « Soumettre »

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>Cliquez sur « Soumettre »</p></figcaption></figure>

Patientez quelques instants : la publication aboutit.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>Code source publié</p></figcaption></figure>

Cliquez sur l’adresse du contrat, puis sur « Contrat » : le contrat apparaît comme publié et vérifié.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>Code source du contrat vérifié</p></figcaption></figure>

### Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
