---
description: "Achetez un domaine chez GoDaddy et faites-le pointer vers un site IDO."
---

# Résolution de domaine : le guide

Ce guide se déroule en deux parties : acheter un domaine chez GoDaddy, puis le faire pointer vers le site IDO de GTokenTool et l’associer dans la console IDO.

## Prérequis

1. Un compte GoDaddy et un moyen de paiement valide.
2. Un projet IDO déjà créé (la console doit proposer « Réglages du domaine »).
3. Un domaine choisi, par exemple `votremarque.com`.

## 1. Acheter un domaine chez GoDaddy

### 1. Ouvrez le site GoDaddy et créez un compte

[Accéder au site GoDaddy](https://www.godaddy.com/)

### 2. Descendez en bas de page et choisissez le moyen de paiement

<figure><img src=".gitbook/assets/image (384).png" alt=""><figcaption><p>Choix du moyen de paiement</p></figcaption></figure>

### 3. Choisissez le domaine souhaité et ajoutez-le au panier

<figure><img src=".gitbook/assets/image (383).png" alt=""><figcaption><p>Choix du domaine</p></figcaption></figure>

### 4. Cliquez sur Continuer pour ouvrir le panier

<figure><img src=".gitbook/assets/image (385).png" alt=""><figcaption><p>Ouverture du panier</p></figcaption></figure>

### 5. Cliquez sur « Je suis prêt à payer »

<figure><img src=".gitbook/assets/image (388).png" alt=""><figcaption><p>Passage au paiement</p></figcaption></figure>

### 6. Finalisez le paiement

Suivez les instructions de paiement : le domaine apparaît ensuite dans « Mes produits ».

## 2. Faire pointer le domaine vers le site IDO

### 1. Ouvrez la page « Mes produits »

[Accéder à la page Mes produits](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src=".gitbook/assets/image (389).png" alt=""><figcaption><p>Mes produits</p></figcaption></figure>

### 2. Sélectionnez le domaine acheté et cliquez sur DNS

<figure><img src=".gitbook/assets/image (390).png" alt=""><figcaption><p>Ouverture des réglages DNS</p></figcaption></figure>

### 3. Cliquez sur « Ajouter un enregistrement »

<figure><img src=".gitbook/assets/image (391).png" alt=""><figcaption><p>Ajout d’un enregistrement</p></figcaption></figure>

### 4. Renseignez l’enregistrement comme sur la capture, puis enregistrez

* Type : `CNAME`
* Nom : `ido`
* Valeur : `dns.gtokentool.com`

<figure><img src=".gitbook/assets/image (393).png" alt=""><figcaption><p>Saisie de l’enregistrement CNAME</p></figcaption></figure>

### 5. Associez le domaine dans la console IDO

Ouvrez « Réglages du domaine » dans la console IDO, saisissez `ido.votredomaine` (par exemple `ido.example.com`) et confirmez.

<figure><img src=".gitbook/assets/image (394).png" alt=""><figcaption><p>Association du domaine dans la console</p></figcaption></figure>

### 6. Attendez la propagation

Un domaine récemment acheté peut demander environ 1 heure, souvent une dizaine de minutes. Une fois la propagation faite, `ido.votredomaine` ouvre le site IDO.

## Résultat et points importants

* L’enregistrement doit être de type `CNAME`, pas un enregistrement A ; la valeur est toujours `dns.gtokentool.com`.
* Le nom de l’enregistrement se limite à `ido`, sans le suffixe du domaine ; c’est la console qui reçoit l’adresse complète `ido.votredomaine`.
* La propagation d’un nouveau domaine prend du temps, de 10 minutes à 1 heure, ce qui est normal : inutile de modifier l’enregistrement en boucle pendant ce délai.
* Si le site reste inaccessible après 1 heure, vérifiez d’abord que le CNAME a bien été enregistré, puis signalez-le sur la communauté Telegram officielle.

## Questions fréquentes

### Q : Combien de temps prend la propagation du domaine ?

**R :** Une dizaine de minutes en général, jusqu’à 1 heure pour un domaine récent.

### Q : Quelle valeur mettre dans le CNAME ?

**R :** Toujours `dns.gtokentool.com`, avec le nom d’enregistrement `ido`.

### Q : Pourquoi le site reste-t-il inaccessible après l’association ?

**R :** Attendez d’abord la propagation DNS, puis vérifiez que la console contient bien `ido.votredomaine` et que l’enregistrement CNAME n’est pas écrasé par un autre.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion proposé sur cette plateforme. Le cours des actifs virtuels est très volatil et investir ou négocier des actifs virtuels comporte des risques considérables. **Investissez avec prudence.**
