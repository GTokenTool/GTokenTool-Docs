---
description: "Transfert plusieurs vers plusieurs sur Solana : plusieurs portefeuilles émetteurs envoyés en correspondance ligne par ligne vers plusieurs adresses de réception."
---

# Solana : transferts plusieurs vers plusieurs

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/batchTool/batchTransfer/ManyToManyTransfer)** <!-- tool-cta -->

Le transfert plusieurs vers plusieurs de GTokenTool sert aux transferts ciblés par lots de type **plusieurs portefeuilles émetteurs → plusieurs adresses de réception** : la clé privée de la ligne N correspond à l’adresse de réception de la ligne N. Chaque paire est signée et payée par son propre portefeuille émetteur, ce qui convient à la répartition de fonds entre plusieurs comptes. Vous pouvez aussi le combiner avec l’[envoi par lots](transfer-token.md) (un vers plusieurs), puis avec la [collecte groupée](batch-collection.md) selon vos besoins.

Les frais de service de la plateforme sont de **0.001 SOL / paire**, payés par **le portefeuille émetteur de la paire** (frais de réseau en sus).

## Tutoriel vidéo

{% embed url="https://youtu.be/vBxTNOHb1wE" %}

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), pour connecter la page si elle le demande.
2. La **clé privée de chaque adresse émettrice** et les **adresses de réception** correspondantes, une pour une (l’ordre des lignes doit être aligné : clé privée de la ligne N → adresse de réception de la ligne N).
3. Assez de SOL dans chaque portefeuille émetteur pour payer les **0.001 SOL** de frais de service, les frais de réseau et l’actif à transférer.
4. Choisissez le réseau **Mainnet (Main)**. Les captures de démonstration peuvent afficher « Connect » sans connexion réelle : sélectionnez bien le mainnet.
5. Les clés privées importées ne servent qu’à signer côté front-end et ne sont jamais téléversées ; utilisez malgré tout un portefeuille dédié avec un petit solde et vérifiez l’adresse officielle du site.

## Étapes

La page se déroule en trois temps : **Préparation → Confirmation → Envoi**. L’étape 1 ci-dessous dispose de captures de la nouvelle plateforme ; les étapes 2 et 3 n’ont pas de nouvelles captures, les explications s’appuient donc sur les libellés actuels de la page — fiez-vous au formulaire en ligne pour l’opération.

### 1. Ouvrir la page et remplir la « Préparation »

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer)

En haut à droite, choisissez **Solana Mainnet**. Dans « Préparation », renseignez :

* **Adresse du token** : le Mint du token à transférer ; **laissez vide pour transférer des SOL**
* **Adresses d’envoi (clés privées)** : une clé privée par ligne ; vous pouvez importer un fichier ou tout effacer pour recommencer
* **Adresses de réception** : une adresse publique par ligne, en correspondance ligne par ligne avec les clés privées de gauche

Après avoir vérifié que le nombre de lignes correspond et que les adresses sont correctes, cliquez sur « Suivant ». En bas de page, les frais sont indiqués à environ **0.001 SOL** (par paire).

<figure><img src="../../.gitbook/assets/en-solliq-m2m-prepare.png" alt="Étape de préparation du transfert plusieurs vers plusieurs"><figcaption><p>Transfert plusieurs vers plusieurs · étape 1 : préparation</p></figcaption></figure>

### 2. « Confirmation » : définir les montants et l’intervalle

Dans « Confirmation », la page récapitule les informations du token, le nombre de paires d’adresses et les frais estimés. C’est ici que vous définissez :

**Montant du transfert (un seul choix) :**

* **Montant fixe** : le même montant pour chaque paire
* **Solde total** : transférer le solde disponible de ce token (ou de SOL)
* **Conserver un montant fixe** : garder le montant indiqué et transférer le reste
* **Plage aléatoire** : un montant aléatoire entre le minimum et le maximum
* **Montant personnalisé** : un montant propre à chaque paire

**Intervalle (facultatif) :**

* **Aucun intervalle** : envoi aussi simultané que possible
* **Intervalle fixe / aléatoire** : envoi **séquentiel** selon l’intervalle, pour réduire les pics de requêtes

Actualisez les soldes, vérifiez que chaque portefeuille émetteur dispose de suffisamment d’actifs, puis cliquez sur le bouton d’envoi pour passer à l’étape suivante.

{% hint style="warning" %}
Un transfert on-chain est irréversible. Une adresse de réception erronée rend les fonds irrécupérables : vérifiez ligne par ligne avant d’envoyer.
{% endhint %}

### 3. « Envoi » et consultation du résultat

Exécutez les transactions à l’étape « Envoi ». Plus il y a de paires d’adresses, plus l’opération est longue : ne actualisez pas la page pendant l’exécution. Une fois terminé, vous pouvez consulter l’état et le hash de chaque transaction, puis les coller dans [Solscan](https://solscan.io) pour vérification.

{% hint style="info" %}
La clé privée sert uniquement à signer en local ; la plateforme ne la collecte ni ne la téléverse. Le service officiel ne vous demandera jamais votre clé privée. Privilégiez un portefeuille dédié avec un petit solde et faites attention à la sécurité de votre environnement lorsque vous copiez une clé privée.
{% endhint %}

## Résultats et points importants

* Un statut réussi et un hash retrouvable dans l’explorateur signifient que la paire est bien on-chain.
* Les frais s’élèvent à **0.001 SOL / paire**, payés par le portefeuille émetteur concerné ; un solde SOL insuffisant sur l’un des portefeuilles émetteurs peut faire échouer sa paire.
* Sans intervalle, l’envoi est simultané ; avec un intervalle, il est séquentiel. Les libellés exacts des contrôles sont ceux de la page (les étapes 2 et 3 ne sont pas illustrées par de nouvelles captures ici).

## Questions fréquentes

### Q : Comment les clés privées d’envoi et les adresses de réception sont-elles associées ?

**R :** Par alignement des lignes : la clé privée de la ligne N envoie vers l’adresse de réception de la ligne N. Le nombre de lignes doit être identique des deux côtés.

### Q : Peut-on définir un montant différent pour chaque paire ?

**R :** Oui. Choisissez « Montant personnalisé », ou utilisez « Plage aléatoire » pour générer des montants différents.

### Q : Les clés privées sont-elles en sécurité ?

**R :** Les clés privées ne servent qu’à signer côté front-end et ne sont jamais enregistrées sur un serveur. Un portefeuille dédié avec un petit solde reste recommandé, et vérifiez que vous êtes bien sur le site officiel.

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
