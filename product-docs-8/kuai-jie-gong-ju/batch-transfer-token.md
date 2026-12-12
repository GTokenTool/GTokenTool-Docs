---
description: "Envoyez des tokens depuis une même adresse vers plusieurs destinataires. Import de fichier CSV, répartition égale ou variable. Plusieurs transferts en une seule transaction, jusqu’à 90 % de gas économisé."
---

# Envoi par lots / airdrop

L’outil d’envoi par lots est conçu pour les développeurs et les équipes projet qui doivent distribuer des tokens fréquemment et en grande quantité. Son interface simple permet de passer de l’import des adresses à la confirmation de l’envoi en moins d’une minute.

## Tutoriel vidéo

{% embed url="https://youtu.be/_h8hc6uVms8" %}

## Prérequis

* Connectez le portefeuille et vérifiez le réseau ; prévoyez le token natif pour payer le gas et les frais de service.
* Préparez les actifs à envoyer : laissez l’adresse du token vide pour envoyer le token natif, ou indiquez une adresse ERC-20 / BEP-20.
* Préparez les adresses et les montants : fichier CSV / TXT, ou collez directement « adresse,montant », une ligne par entrée.
* Frais de service : 0,01 token natif par lot de 200 adresses, facturés au lot.

## Étapes

### 1. Connecter le portefeuille

Ouvrez [Envoi par lots](https://gtokentool.com/sendertoken?chainId=56), connectez le portefeuille et vérifiez le réseau.

<figure><img src="../.gitbook/assets/en-batch2-send-connect.png" alt=""><figcaption><p>Connecter le portefeuille et vérifier le réseau</p></figcaption></figure>

### 2. Renseigner les destinataires et la liste

Si l’adresse du token est vide, vous envoyez le token natif ; si vous indiquez une adresse ERC-20, une approbation du montant total est demandée une fois. Les adresses et les montants peuvent être importés depuis un fichier CSV/TXT ou collés directement, une ligne par entrée.

<figure><img src="../.gitbook/assets/en-batch2-send-list.png" alt=""><figcaption><p>Une fois les adresses et les montants saisis, le nombre de lignes valides s’affiche à droite</p></figcaption></figure>

### 3. Vérifier les frais de service et envoyer

Au-delà de 200 adresses, l’envoi est automatiquement découpé en lots, et les frais de service sont facturés au lot ; vérifiez les montants, cliquez sur envoyer et confirmez lot par lot dans le portefeuille.

<figure><img src="../.gitbook/assets/en-batch2-send-submit.png" alt=""><figcaption><p>Vérifier les frais de service puis envoyer</p></figcaption></figure>

## Résultat et points importants

* Chaque lot contient au maximum 200 adresses ; au-delà, l’envoi est découpé automatiquement et chaque lot demande une confirmation.
* Pour un ERC-20, l’approbation n’a lieu qu’une fois, sur le premier lot, et sert aux suivants ; le token natif n’a pas besoin d’approbation.
* Les frais de service sont facturés au lot, indépendamment du nombre d’adresses ; le gas est payé en plus.
* Les adresses et les montants sont vérifiés avant l’envoi : un format incorrect est signalé avant tout paiement.

## Questions fréquentes

### Q : Qu’est-ce que l’envoi par lots ?

**R :** L’envoi simultané de tokens vers plusieurs adresses, pour gagner du temps et économiser du gas.

### Q : Comment les frais sont-ils calculés ?

**R :** 0,01 BNB pour 200 adresses, soit moins cher qu’un transfert individuel.

### Q : Peut-on envoyer du BNB ?

**R :** L’envoi par lots prend en charge les tokens comme le BNB.

### Q : Les montants sont-ils remboursés en cas d’échec ?

**R :** Les montants en échec sont remboursés automatiquement ; les envois déjà réussis ne sont pas annulés.

GTokenTool est un outil d’automatisation on-chain Solana efficace et sécurisé, conçu pour permettre aux utilisateurs de réaliser sans code des airdrops et des distributions multi-adresses de SOL et de tokens SPL à grande échelle.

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

