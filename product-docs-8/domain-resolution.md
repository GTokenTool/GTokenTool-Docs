---
description: Achetez un domaine chez GoDaddy et pointez un CNAME vers GTokenTool.
icon: globe
---

# Tutoriel de résolution de domaine

## Acheter un domaine chez GoDaddy

### 1. Ouvrez GoDaddy et créez un compte

[Aller sur GoDaddy](https://www.godaddy.com/fr)

![Page d’accueil GoDaddy en français et recherche de domaine](.gitbook/assets/domain-godaddy-home-fr.png)

Page d’accueil GoDaddy（France - Français）. Navigation : Domaines, Sites Web, E-mail, Hébergement. Placeholder : saisissez le domaine souhaité. Bouton de recherche de domaines. En haut à droite : connexion.

### 2. Vérifiez le pied de page（langue et liens juridiques）

Le pied de page public actuel affiche le sélecteur de langue/devise et les liens juridiques. **Aucun logo de moyen de paiement** n’apparaît sur le pied public（ni sur le panier sans compte）. Ne cherchez pas des icônes de paiement qui n’y sont plus.

![Pied de page GoDaddy（français）](.gitbook/assets/domain-godaddy-footer-fr.png)

Pied de page（français）: sélecteur France - Français, USD $, liens juridiques et confidentialité. Pas de logos de paiement.

### 3. Recherchez le domaine souhaité

Saisissez le nom dans la recherche. L’exemple ci-dessous utilise un nom fictif uniquement pour le tutoriel.

![Résultats de recherche de domaine GoDaddy（français）](.gitbook/assets/domain-godaddy-search-fr.png)

Recherche de nom de domaine（français）. Onglets résultats / historique / favoris / domaines premium. Bouton d’ajout au panier. Les prix à l’écran suivent les offres live de GoDaddy.

### 4. Ouvrez le panier

Après avoir choisi un domaine, ouvrez le panier. Le panier public est visible sans connexion. **Arrêtez-vous avant le paiement.**

![Panier GoDaddy（interface en anglais）](.gitbook/assets/domain-godaddy-cart-en.png)

La capture du panier public est en anglais（Your Cart, Ready for Checkout）. Aucun formulaire de paiement ni champ carte n’a été ouvert. Pas de logos de moyens de paiement sur le panier non plus.

### 5. Finalisez le paiement chez GoDaddy

Quand vous êtes prêt, continuez le checkout chez GoDaddy et payez là-bas. Ce tutoriel ne décrit pas la saisie de carte ni un achat terminé.

## Pointer le domaine vers GTokenTool

### 1. Mes produits et le DNS exigent une connexion

Ouvrir [Mes produits](https://account.godaddy.com/products?go_redirect=disabled) sans compte mène à la page de connexion. **Mes produits, l’éditeur DNS, l’ajout de CNAME et l’enregistrement ne peuvent pas être montrés sans compte GoDaddy.** Nous n’inventons pas ces écrans.

![Mur de connexion GoDaddy（Mes produits）](.gitbook/assets/domain-godaddy-login-wall.png)

Sign In to Your Account - GoDaddy（anglais）. Confirme uniquement le mur de connexion — l’UI DNS n’a pas été ouverte.

Après connexion avec votre compte : **My Products** → sélectionnez le domaine → **DNS** → **Add New Record**.

### 2. Ajouter le CNAME（après connexion）

Sur la page DNS（connexion requise）:

* **Type:** CNAME
* **Name:** `ido`
* **Value:** `dns.gtokentool.com`
* Enregistrez l’enregistrement.

### 3. Console GTokenTool — paramètres de domaine

Dans la console GTokenTool, ouvrez les paramètres de domaine, saisissez `ido.votre-domaine`, puis confirmez. **Cette étape console nécessite aussi une session / wallet sur le site produit**, donc pas de capture publique.

### 4. Résolution terminée

Un domaine tout juste acheté peut mettre environ une heure à se propager（souvent \~10 minutes）. Ensuite ouvrez `ido.votre-domaine` pour le site IDO. Si après une heure cela échoue encore, contactez le support.

### Se connecter à GTokenTool

* **💬 Communauté Telegram**: [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **🐦 X (Twitter)**: [Nous suivre](https://x.com/gtokentool)
* **📚 Documentation**: [Lire les docs](https://docs.gtokentool.com/fr)
* **💻 Open source**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Tutoriels vidéo**: [YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Avertissement sur les risques
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et les négociations comportent un risque important. **Investissez avec prudence.**
