---
description: "Outil gratuit et tout-en-un pour vérifier en une fois le solde de plusieurs adresses de portefeuille et exporter les résultats, côté particuliers comme équipes."
---

# Vérifier les soldes des portefeuilles par lots

L’**outil de vérification des soldes par lots** de **GTokenTool** est une solution efficace de gestion d’actifs on-chain : il permet de contrôler en un clic l’état de nombreux portefeuilles à la fois. Il repose sur la **requête simultanée d’un grand nombre d’adresses, la couverture des soldes natifs et de tokens, et l’export de données actualisées en temps réel**. Plus besoin de vérifier adresse par adresse : l’inventaire gagne beaucoup en rapidité et en fiabilité. Il est particulièrement adapté aux **investisseurs Web3, chasseurs d’airdrops et équipes de gestion** qui pilotent de nombreux comptes, et devient vite indispensable pour surveiller l’ensemble d’un patrimoine et arbitrer les mouvements de fonds.

## Prérequis

* Une liste d’adresses de portefeuille à interroger, une par ligne.
* Vérifiez le réseau : l’outil est en lecture seule et n’envoie aucune transaction.

## Étapes

### 1. Collez les adresses et choisissez ce qu’il faut interroger

Ouvrez [Vérification des soldes par lots](https://gtokentool.com/batchCheckBalance?chainId=56) et collez vos adresses dans la liste. Les séparateurs retour à la ligne, virgule, point-virgule et espace sont acceptés, et les doublons sont supprimés automatiquement. Laissez l’adresse de token vide pour interroger la monnaie native.

<figure><img src="../.gitbook/assets/en-ft-balance-list.png" alt=""><figcaption><p>Collez les adresses et vérifiez leur nombre validé ; l’adresse de token peut rester vide</p></figcaption></figure>

### 2. Cliquez sur « Interroger les soldes »

Toutes les adresses partent dans une seule requête groupée ; le résultat liste le solde en monnaie native ou en token de chaque adresse.

<figure><img src="../.gitbook/assets/en-ft-balance-result.png" alt=""><figcaption><p>Résultat : adresses, soldes et total</p></figcaption></figure>

### 3. Exportez ou poursuivez

Les résultats s’exportent en tableau, ou s’envoient directement dans le transfert par lots pour la distribution.

## Résultat et points importants

* Lecture groupée des soldes natifs et des soldes de tokens, sans frais.
* Les résultats sont exportables, pratique pour vérifier une liste d’airdrop.
* Une adresse mal formée est ignorée ou signalée en rouge.

## Questions fréquentes

### Q : Quels actifs sont pris en charge ?

**R :** L’outil interroge les soldes de tokens sur plusieurs blockchains.

### Q : Pourquoi certains soldes affichent-ils 0 ?

**R :** Soit l’adresse n’a réellement aucun solde, soit l’adresse du contrat du token est mal renseignée.

### Q : Cela consomme-t-il du gas ou des frais ?

**R :** La lecture des soldes est une opération on-chain en lecture seule : ni gas, ni frais.

### Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion proposé sur cette plateforme. Le cours des actifs virtuels est très volatil et investir ou négocier des actifs virtuels comporte des risques considérables. **Investissez avec prudence.**
