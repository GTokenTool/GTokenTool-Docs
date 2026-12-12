---
description: "Procédure complète pour envoyer des tokens par lots sur TON"
---

# Envoyer des tokens par lots sur TON

**[Ouvrir l'outil](https://ton.gtokentool.com/send)** <!-- tool-cta -->

Avec l’outil d’envoi par lots, envoyez du TON natif ou des Jetton à plusieurs adresses en une seule opération. Renseignez l’adresse du token, collez ou importez la liste des destinataires, vérifiez l’aperçu, puis signez lot par lot dans votre portefeuille. Chaque lot compte 100 adresses maximum ; les frais de service sont de 0.02 TON/adresse, gas on-chain en plus.

## Tutoriel vidéo

{% embed url="https://youtu.be/4CttLC6Gg10" %}

## Prérequis

1. Un portefeuille Tonkeeper ([tutoriel d’installation du portefeuille Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Pour envoyer du TON, prévoyez le montant du transfert et le gas ; pour envoyer des Jetton, réservez le gas indiqué par la page, le surplus est automatiquement remboursé.
3. Liste des destinataires : deux colonnes adresse et montant, avec collage direct, CSV, TXT, XLSX ; vous pouvez aussi cliquer sur « Télécharger le modèle ».
4. Chaque lot compte 100 adresses maximum ; frais de service 0.02 TON/adresse.
5. Le mainnet TON est utilisé par défaut ; pour le testnet, ajoutez `?testnet` à la fin de l’URL.

## Étapes

### 1. Connecter le portefeuille

Ouvrez la page d’envoi par lots [https://ton.gtokentool.com/send](https://ton.gtokentool.com/send), cliquez sur « Connecter le portefeuille » en haut à droite, choisissez Tonkeeper et confirmez la connexion.

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>Cliquez sur « Connecter le portefeuille » en haut à droite</p></figcaption></figure>

### 2. Choisir l’actif à envoyer

* Pour envoyer du **TON natif** : laissez le champ d’adresse du token vide.
* Pour envoyer **un autre token (Jetton)** : saisissez l’adresse du contrat principal ; la page récupère automatiquement le nom, le symbole et les décimales.

<figure><img src="../.gitbook/assets/ton-send-object-2026-12.png" alt=""><figcaption><p>Laissez l’adresse du token vide pour envoyer du TON natif</p></figcaption></figure>

### 3. Renseigner les adresses de réception

Trois méthodes, au choix :

* **Coller directement :** une adresse par ligne ; la virgule et l’espace sont aussi acceptés comme séparateurs.
* **Importer une liste :** formats CSV / TXT / XLSX, deux colonnes « adresse, montant » ; cliquez sur « Télécharger le modèle » si besoin.
* **Coller les adresses, puis les montants :** quand il y a beaucoup d’adresses, ne remplissez d’abord que la colonne adresse, puis complétez d’un coup avec « Montant uniforme » à droite.

Chaque lot compte 100 adresses maximum ; au-delà, la répartition en lots est automatique.

### 4. Renseigner les montants

Adresses et montants se correspondent ligne par ligne, avec un nombre de lignes identique :

* **Montant uniforme :** un même montant pour tout le lot ; une fois saisi, cliquez sur « Appliquer à tout ».
* **Montant aléatoire dans une plage :** saisissez le minimum et le maximum ; un montant est tiré au hasard pour chaque adresse.

Le nombre de lignes valides s’affiche en haut des deux colonnes ; les adresses mal formées et les lignes sans montant sont surlignées en rouge, corrigez-les avant de continuer.

<figure><img src="../.gitbook/assets/ton-send-list-2026-12.png" alt=""><figcaption><p>Adresses et montants se correspondent ligne par ligne ; l’aperçu des paires s’affiche en dessous</p></figcaption></figure>

### 5. Vérifier l’aperçu et envoyer

« Aperçu des paires » liste ligne par ligne l’adresse, le montant et l’état. Avant de signer, vérifiez :

* le nombre d’adresses valides et le montant total ;
* la cohérence des frais avec le nombre d’adresses (0.02 TON/adresse).

Cliquez ensuite sur « Envoyer » et confirmez lot par lot dans le portefeuille :

* envoi de TON : une confirmation par lot, l’envoi part directement ;
* envoi de Jetton : deux confirmations par lot, d’abord l’approbation du contrat de lots pour le quota du lot, puis la distribution.

Le contrat de lots réserve du gas ; le surplus est automatiquement remboursé.

### 6. Détail des frais

* **Frais de service :** 0.02 TON/adresse.
* **Gas on-chain :** montant affiché sur la page de confirmation du portefeuille.
* **Exemple :** 100 adresses = 2 TON de frais de service (hors gas), envoyées automatiquement en un seul lot.

## Résultat et points importants

* Après chaque confirmation dans le portefeuille, la page affiche le résultat par lot ; vous pouvez vérifier dans l’explorateur de blocs TON avec le hash de transaction ou l’adresse du destinataire.
* Au-delà de 100 adresses, la répartition en lots est automatique, avec une confirmation par lot ; pour les Jetton, chaque lot demande deux confirmations : approbation puis envoi.
* Les frais sont calculés sur le nombre réel d’adresses, à 0.02 TON par adresse ; le gas réservé par le contrat de lots est remboursé s’il n’est pas utilisé.
* Adresses et montants doivent se correspondre ligne par ligne : les lignes incohérentes ou mal formées sont surlignées en rouge, ne les ignorez pas avant d’envoyer.

## Questions fréquentes

### Q : La procédure est-elle la même pour le TON et pour les Jetton ?

**R :** La liste et l’aperçu sont identiques, mais les Jetton exigent d’abord l’approbation du contrat de lots pour le quota du lot, puis la distribution : chaque lot demande donc deux confirmations. Le TON s’envoie directement, avec une seule confirmation.

### Q : Que se passe-t-il si la liste dépasse 100 adresses ?

**R :** L’outil découpe automatiquement la liste en lots de 100 adresses et demande une signature par lot. Les frais sont calculés sur le nombre réel d’adresses, à 0.02 TON par adresse.

### Q : Pourquoi le montant affiché dans le portefeuille est-il supérieur aux frais de service ?

**R :** Le montant à confirmer inclut aussi le gas on-chain et le solde de réserve requis par le contrat de lots. Les frais de service ne sont qu’une partie ; le gas non utilisé est généralement remboursé automatiquement.

### Q : Pourquoi deux confirmations pour envoyer des Jetton ?

**R :** La première autorise le contrat de lots à utiliser le quota de tokens du lot, la seconde distribue les tokens aux adresses de la liste. L’envoi n’est terminé qu’après les deux confirmations.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoignez le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [Abonnez-vous à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre purement indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et investir ou trader ces actifs comporte un risque majeur. **Investissez avec prudence.**
