---
description: "Envoyez des tokens depuis une même adresse vers plusieurs destinataires. Import de fichier CSV. Plusieurs transferts en une seule transaction, jusqu’à 90 % de gas économisé."
---

# Envoi de NFT par lots

L’**outil d’envoi de NFT par lots** de **GTokenTool** est une solution de distribution on-chain efficace, pensée pour simplifier les transferts de NFT à grande échelle. Il prend en charge **l’import de plusieurs adresses en un clic, l’exécution automatique par lots et le suivi en temps réel de l’état des envois**. Son atout : économiser fortement du gas et du temps, tout en garantissant que chaque actif arrive à la bonne adresse. Il s’adresse en particulier aux **équipes de projets NFT, aux artistes numériques et aux community managers** qui lancent des campagnes d’airdrop ou animent leur communauté, et qui cherchent à stimuler l’engagement et la visibilité de leur marque.

## Prérequis

* Connectez le portefeuille et vérifiez le réseau ; prévoyez le token natif pour payer le gas.
* Préparez l’adresse du contrat NFT.
* Préparez les adresses de réception et les tokenId, une entrée par ligne.
* Vérifiez que le portefeuille connecté détient bien ces NFT.

## Étapes

### 1. Connecter le portefeuille et renseigner le contrat NFT

Ouvrez [Envoi de NFT par lots](https://gtokentool.com/sendernft?chainId=56), connectez le portefeuille et saisissez l’adresse du contrat ERC-721 à envoyer.

<figure><img src="../.gitbook/assets/en-batch2-nft-contract.png" alt=""><figcaption><p>Saisir l’adresse du contrat NFT</p></figcaption></figure>

### 2. Approuver et saisir les adresses de réception

Approuvez d’abord le droit de transfert de ce contrat NFT auprès du contrat de l’outil par lots (une seule fois), puis renseignez « adresse de réception,TokenID » ligne par ligne, avec un maximum de 200 entrées par lot.

<figure><img src="../.gitbook/assets/en-batch2-nft-list.png" alt=""><figcaption><p>Saisir les adresses de réception et les TokenID</p></figcaption></figure>

### 3. Vérifier et envoyer

Après avoir vérifié les frais de service, cliquez sur envoyer et confirmez la transaction dans le portefeuille.

<figure><img src="../.gitbook/assets/en-batch2-nft-submit.png" alt=""><figcaption><p>Vérifier puis envoyer</p></figcaption></figure>

## Résultat et points importants

* L’envoi de NFT par lots ne prélève aucun frais de plateforme, seulement le gas.
* Chaque tokenId ne peut être transféré qu’une fois : le nombre d’adresses et de tokenId doit correspondre.
* Avant l’envoi, faites un essai avec un petit lot pour vérifier le contrat et les tokenId.

## Questions fréquentes

### Q : Comment les frais sont-ils calculés ?

**R :** L’outil est gratuit : seul le gas est à payer.

### Q : Peut-on annuler un envoi erroné ?

**R :** Une transaction on-chain ne peut pas être annulée : vérifiez avant d’envoyer.

### Q : Les NFT sont-ils rendus en cas d’échec ?

**R :** Les NFT concernés par un échec reviennent automatiquement dans le portefeuille d’origine.

### Se connecter à GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Le prix des actifs virtuels est très volatil ; négocier des actifs virtuels comporte un risque important. **Investissez avec prudence.**
