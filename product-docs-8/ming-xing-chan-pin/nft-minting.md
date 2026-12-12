---
description: "Déployez une collection NFT ERC-721 : nom, symbole, description, quantité et visuel de couverture, avec un mint possible en continu par la suite."
---

# Minter un NFT

**[Ouvrir l'outil](https://www.gtokentool.com/fr/nft?chainId=56)** <!-- tool-cta -->

Créer un NFT revient à déployer une collection ERC-721 sur la chaîne. Une fois la collection créée, vous pouvez continuer à frapper vers n’importe quelle adresse, et le nom, le symbole, la description et le visuel restent modifiables dans la console.

Cette page ne sert qu’à créer la collection : ni vente payante, ni commission de parrainage. Pour une vente payante, voir [Vendre un NFT](nft-sale.md).



## Prérequis

1. Un portefeuille EVM ([guide d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), avec de la monnaie native pour les frais de déploiement et le gas.
2. Le nom, le symbole et la description du NFT.
3. Un visuel de couverture : téléversez une image ou collez directement un lien `ipfs://` ou `https://`.
4. Un plafond d’émission : la page accepte jusqu’à 7000 NFT.

## Étapes

### 1. Connectez le portefeuille et choisissez le réseau

Ouvrez [https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56) et connectez le portefeuille. Le réseau courant doit disposer de la factory de collections NFT : la page indique directement s’il est pris en charge.

<figure><img src="../.gitbook/assets/en-ft-nft-collection-form.png" alt=""><figcaption><p>Saisie des informations de la collection NFT</p></figcaption></figure>

### 2. Renseignez les informations de la collection

<figure><img src="../.gitbook/assets/en-ft-nft-fields.png" alt=""><figcaption><p>Saisie du nom, du symbole, de la quantité, de l’adresse propriétaire et du visuel</p></figcaption></figure>

* **Nom du NFT** : le nom de la collection, par exemple `G Token Pass`.
* **Symbole du NFT** : le symbole de la collection, par exemple `GTP`.
* **Description du NFT** : inscrite dans le contrat, peut rester vide.
* **Quantité de NFT** : le nombre maximal d’exemplaires, plafonné à 7000.
* **Adresse propriétaire** : le portefeuille courant par défaut, modifiable.
* **Logo Url** : téléversez le visuel de couverture ou collez directement le lien de l’image.

La page calcule à l’avance l’adresse du contrat après déploiement, ce qui permet de la vérifier avant de créer.

### 3. Créez

Après vérification des frais de déploiement, cliquez sur `Créer le NFT` et payez les frais et le gas dans le portefeuille. Une fois la création réussie, la page affiche l’adresse du contrat NFT.

<figure><img src="../.gitbook/assets/en-ft-nft-submit.png" alt=""><figcaption><p>Vérification des frais de déploiement avant de cliquer sur « Créer le NFT »</p></figcaption></figure>

## Résultat et points importants

* Dans [Mes NFT](https://www.gtokentool.com/nft/mine?chainId=56), vous retrouvez toutes vos collections ; cliquez sur « Console » pour les gérer.
* La console permet de modifier le nom et le visuel, et de continuer à frapper vers n’importe quelle adresse.
* Pour un prix, des limites d’achat et une commission de parrainage, déployez séparément un contrat de vente avec [Vendre un NFT](nft-sale.md).

## Questions fréquentes

### Q : Quelle différence entre créer un NFT et le vendre ?

**R :** Créer un NFT déploie seulement une collection, que vous frappez ensuite à la demande. La vente déploie un contrat dédié avec prix, devise de paiement, limites d’achat et commission de parrainage, adapté à une mise en vente publique.

### Q : Combien de NFT peut contenir une collection ?

**R :** La page plafonne à 7000 exemplaires.

### Q : Quels formats d’image sont acceptés ?

**R :** Les formats courants JPG, PNG, GIF, SVG, etc. Un lien `ipfs://` ou `https://` peut aussi être saisi directement.

### Q : Peut-on modifier le nom et le visuel après la création ?

**R :** Oui. Une fois la collection créée, le nom, le symbole, la description et le visuel sont modifiables dans la console.

### Q : Sur quelle chaîne se trouve le NFT créé ?

**R :** Sur le réseau que vous avez sélectionné. En changeant de réseau, vous créez un contrat sur une autre chaîne.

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
