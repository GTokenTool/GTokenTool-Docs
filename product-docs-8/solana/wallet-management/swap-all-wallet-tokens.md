---
description: "Vendre en un clic les tokens sélectionnés du portefeuille contre du SOL ; frais de service de 1 % des SOL reçus à la vente."
---

# Solana : solder tous les tokens en un clic

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/walletManagement/swapWalletAllToken)** <!-- tool-cta -->

L’outil de **liquidation en un clic** de GTokenTool scanne les positions du portefeuille et vend les tokens cochés contre du SOL. Deux sources sont prises en charge : **portefeuille** (connecté) et **clé privée**, avec l’option « Sélection automatique ≥ $ » pour cocher les tokens par valeur en dollars.

Frais de service de la plateforme : **1 %** des SOL reçus à chaque vente, prélevés dans la transaction ; **aucun frais en cas d’échec du swap**. Les SOL natifs restent dans le portefeuille d’origine ; SPL et Token-2022 sont pris en charge. La liquidation **ne ferme pas** automatiquement les comptes de tokens vides (environ 0.00204 SOL de rent chacun, à récupérer via la [récupération du rent](rent-withdrawal.md)).

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), ou la clé privée du portefeuille à solder.
2. Assez de SOL dans le portefeuille pour payer les frais de réseau et les frais de service.
3. Des tokens à vendre disposant de liquidité ; sans liquidité, le swap peut échouer.
4. Choisissez le réseau **Solana Mainnet**. Les captures de démonstration peuvent afficher « Connect » sans connexion réelle : connectez le portefeuille et sélectionnez le mainnet.

## Étapes

### 1. Ouvrir la liquidation en un clic et choisir la source

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)

Le mode « Portefeuille » est actif par défaut : connectez le portefeuille actuel, puis cliquez sur « Actualiser la liste ».

<figure><img src="../../.gitbook/assets/en-solwal-swap-source.png" alt="Mode portefeuille de la liquidation en un clic"><figcaption><p>Portefeuille source : modes portefeuille / clé privée</p></figcaption></figure>

En mode « Clé privée », importez la clé privée en suivant les indications (n’opérez pas dans un environnement non fiable).

<figure><img src="../../.gitbook/assets/en-solwal-swap-private-key.png" alt="Mode clé privée de la liquidation en un clic"><figcaption><p>Mode clé privée : importer la clé privée puis actualiser la liste</p></figcaption></figure>

### 2. Cocher les tokens à vendre

La liste affiche le symbole du token, l’adresse, la valeur et le solde. Cochez manuellement, ou définissez « Sélection automatique ≥ $ » puis cliquez sur « Sélectionner » (la valeur de démonstration est souvent 1, modifiable selon vos besoins). La page récapitule le nombre de tokens sélectionnés, la valeur sélectionnée et la valeur totale du portefeuille.

<figure><img src="../../.gitbook/assets/en-solwal-swap-list.png" alt="Liste des tokens et sélection automatique"><figcaption><p>Liste des tokens, seuil de sélection automatique et récapitulatif</p></figcaption></figure>

{% hint style="warning" %}
Solder signifie vendre : un slippage et un échec d’exécution restent possibles. Vérifiez la liste avant de soumettre ; pour un montant important, faites d’abord un essai avec un petit montant.
{% endhint %}

### 3. Confirmer et signer

Vérifiez la ligne de frais (**Frais : 1 %**) puis lancez la transaction et confirmez dans le portefeuille. Un swap échoué n’entraîne pas de frais de service, mais des frais de réseau peuvent avoir été consommés.

<figure><img src="../../.gitbook/assets/en-solwal-swap-submit.png" alt="Confirmation et ligne de frais"><figcaption><p>Récapitulatif et ligne de frais : signer et soumettre après « Connect »</p></figcaption></figure>

## Résultats et points importants

* La page indique un succès et le solde SOL augmente : vérifiez sur [Solscan](https://solscan.io).
* Les frais de service correspondent à 1 % des SOL reçus à la vente.
* Les comptes vides ne sont pas fermés automatiquement ; utilisez la récupération du rent si nécessaire.

## Questions fréquentes

### Q : Tous les tokens sont-ils vendus de force ?

**R :** Non. La vente ne concerne que les tokens cochés ; le seuil de valeur permet de les cocher en masse.

### Q : Pourquoi garder un peu de SOL ?

**R :** Pour payer les frais de réseau et les 1 % de frais de service. Un solde trop faible peut empêcher la soumission.

### Q : Que faire si la liste est vide ?

**R :** Cliquez sur « Actualiser la liste ». Si elle reste vide, il peut s’agir d’une absence de positions, d’un délai du nœud ou de tokens temporairement non échangeables.

### Q : Des frais de service sont-ils prélevés en cas d’échec ?

**R :** Un swap échoué n’entraîne pas de frais de service ; le gas on-chain peut néanmoins être consommé.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion présent sur cette plateforme. Les prix des actifs virtuels sont très volatils et le trading d’actifs virtuels comporte un risque élevé. **Investissez avec prudence.**
