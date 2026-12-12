---
description: "Déployez un contrat de vente NFT avec mint payant et jusqu’à 8 niveaux de parrainage : prix, devise de paiement et limites par adresse."
---

# Vendre un NFT

**[Ouvrir l'outil](https://www.gtokentool.com/fr/nft/sale?chainId=56)** <!-- tool-cta -->

La vente NFT déploie un contrat avec mint payant : les utilisateurs frappent des NFT au prix et dans la devise que vous fixez, et les parrains touchent une commission par niveau. Prix, devise de paiement, quantité maximale et limite par adresse se définissent à la création, puis restent ajustables dans la console.

Si vous voulez seulement une collection que l’on peut frapper en continu, sans prix ni commission, utilisez [Minter un NFT](nft-minting.md).



## Prérequis

1. Un portefeuille EVM ([guide d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), avec de la monnaie native pour les frais de déploiement et le gas.
2. Le nom, le symbole et la description de la vente.
3. Une image NFT : téléversez-la ou collez un lien `ipfs://` / `https://`.
4. Un prix de mint, une devise de paiement, une quantité maximale et un plafond par adresse définis.
5. Si vous activez les commissions de parrainage, prévoyez les pourcentages des 8 niveaux au maximum.

## Étapes

### 1. Connectez le portefeuille et choisissez le réseau

Ouvrez [https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56) et connectez le portefeuille. La page vérifie si la factory de ventes NFT est déployée sur le réseau courant.

<figure><img src="../.gitbook/assets/en-ft-sale-form.png" alt=""><figcaption><p>Saisie des paramètres de la vente NFT</p></figcaption></figure>

### 2. Renseignez les informations de base

<figure><img src="../.gitbook/assets/en-ft-sale-basics.png" alt=""><figcaption><p>Saisie du nom de la vente, du contrat NFT et de la devise de paiement</p></figcaption></figure>

* **Nom de la vente** : par exemple `G Token Pass`.
* **Symbole de la vente** : par exemple `GTP`.
* **Description de la vente** : affichée sur la page de mint.

### 3. Ajoutez les visuels

<figure><img src="../.gitbook/assets/en-ft-sale-artwork.png" alt=""><figcaption><p>Téléversement du visuel de couverture et des éléments de présentation</p></figcaption></figure>

* **Image du NFT** : l’image affichée sur la page de mint ; téléversez-la ou collez un lien.
* **Lien du groupe** : le lien du groupe Telegram, par exemple `https://t.me/gtoken`, affiché aux participants.

### 4. Définissez les règles de vente

<figure><img src="../.gitbook/assets/en-ft-sale-rules.png" alt=""><figcaption><p>Réglage du prix, des limites d’achat et des dates</p></figcaption></figure>

* **Prix de mint** : ce que l’utilisateur paie pour un NFT.
* **Devise de paiement** : les devises courantes de la chaîne, ou l’adresse d’un ERC-20 saisie à la main.
* **Quantité maximale** : le nombre de NFT mis en vente pour cette campagne.
* **Adresse de réception** : les sommes payées par les utilisateurs y arrivent en temps réel ; le portefeuille courant par défaut.
* **Plafond par adresse** : nombre maximal de NFT par adresse ; vide signifie aucune limite.

### 5. Configurez les commissions de parrainage (facultatif)

Jusqu’à 8 niveaux, chacun reversant au parrain du niveau correspondant un pourcentage du montant du mint. Cliquez sur `Ajouter un niveau` pour en ajouter, ou sur `✕` à droite pour supprimer.

### 6. Vérifiez les frais et créez

Le bas de page affiche :

* **Frais de service de déploiement** : facturés dans la monnaie de la chaîne courante, voir ce qu’affiche la page.
* **Frais de plateforme** : 2 % du montant des ventes NFT.

Après vérification, cliquez sur `Créer la vente NFT` et payez les frais et le gas dans le portefeuille. Une fois la création réussie, la page affiche l’adresse du contrat de vente.

<figure><img src="../.gitbook/assets/en-ft-sale-submit.png" alt=""><figcaption><p>Vérification des frais avant la création de la vente</p></figcaption></figure>

## Résultat et points importants

* Dans [Mes ventes NFT](https://www.gtokentool.com/nft/sales?chainId=56), vous retrouvez tous vos contrats de vente ; cliquez sur « Console » pour les gérer.
* La console permet de modifier le prix de mint, les commissions de parrainage et les quotas, et de continuer à frapper.
* Envoyez le lien de la vente aux utilisateurs : ils participent au mint selon les règles que vous avez définies.

## Questions fréquentes

### Q : Quelle différence entre vendre un NFT et en créer un ?

**R :** Créer un NFT déploie seulement une collection ; la vente déploie un contrat avec prix, devise de paiement, limites d’achat et commissions de parrainage, adapté à une mise en vente publique.

### Q : Peut-on encaisser dans son propre token ?

**R :** Oui. La devise de paiement accepte les devises courantes de la chaîne, ou l’adresse de n’importe quel token ERC-20 saisie à la main.

### Q : Combien de niveaux de parrainage au maximum ?

**R :** Jusqu’à 8 niveaux, chacun reversant au parrain du niveau correspondant un pourcentage du montant du mint.

### Q : Peut-on modifier le prix et les limites après la création ?

**R :** Oui. Le prix de mint, les commissions de parrainage et les quotas restent ajustables dans la console.

### Q : Comment sont prélevés les frais de plateforme ?

**R :** 2 % du montant des ventes NFT, réglés au moment du paiement lors du mint ; les frais de service de déploiement sont facturés séparément à la création.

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
