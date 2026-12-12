---
description: "Collecte groupée sur Solana : regrouper les SOL ou les tokens de plusieurs portefeuilles vers une seule adresse de réception."
---

# Solana : collecte groupée

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/batchTool/gather)** <!-- tool-cta -->

L’outil de collecte groupée de GTokenTool permet de transférer les SOL ou les tokens SPL de **plusieurs portefeuilles** vers **une même adresse de réception**. Après avoir importé les portefeuilles à collecter, choisissez le mode (« Tout envoyer / Montant à collecter / Conserver un solde ») et lancez l’opération par lots, sans transférer portefeuille par portefeuille.

Les frais de service de la plateforme sont de **0.0005 SOL / adresse** (calculés sur les adresses réellement collectées). Selon la page, une transaction regroupe environ **8** portefeuilles SOL ou environ **5** portefeuilles de tokens ; référez-vous aux indications affichées avant la soumission.

## Tutoriel vidéo

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), pour connecter la page et vérifier le résultat.
2. Les clés privées des portefeuilles à collecter (ou les portefeuilles déjà enregistrés dans « Assistant portefeuille local »), ainsi que l’adresse de réception finale.
3. Un peu de SOL dans chaque portefeuille émetteur pour payer les frais de réseau ; les frais de service sont facturés par adresse collectée.
4. Choisissez le réseau **Mainnet (Main)**. Les captures de démonstration peuvent encore afficher « Connect » : connectez le portefeuille et sélectionnez le mainnet.
5. Avant d’importer des clés privées, privilégiez un portefeuille dédié à la collecte avec un petit montant ; les clés privées ne servent qu’à signer côté front-end et ne sont jamais envoyées à un serveur, mais sécurisez tout de même votre appareil et votre environnement.

## Étapes

### 1. Ouvrir la page de collecte groupée

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/batchTool/gather](https://sol.gtokentool.com/zh-CN/batchTool/gather)

En haut à droite, choisissez **Solana Mainnet**, puis cliquez sur « Connect » si nécessaire pour connecter le portefeuille.

<figure><img src="../../.gitbook/assets/02-batch-gather-form-top.png" alt="Haut de la page de collecte groupée"><figcaption><p>Collecte groupée : paramètres de réception et liste des portefeuilles</p></figcaption></figure>

### 2. Renseigner l’adresse de réception et le token à collecter

* **Adresse de réception** : l’adresse qui recevra les actifs collectés, à vérifier impérativement.
* **Mint du token** : l’adresse du token à collecter ; **laissez vide pour collecter des SOL**. Token-2022 pris en charge (y compris les tokens avec frais) ; les indications de la page font foi.

### 3. Importer les portefeuilles à collecter

Dans la liste des portefeuilles, cliquez sur « Importer un portefeuille ». Deux options :

* **Assistant portefeuille local** : utiliser les portefeuilles déjà enregistrés sur cet appareil
* **Import manuel** : coller ou importer des clés privées (une par ligne)

<figure><img src="../../.gitbook/assets/02-batch-gather-import-menu.png" alt="Menu d'import de portefeuilles"><figcaption><p>Entrée d'import de portefeuilles</p></figcaption></figure>

Lors du premier import manuel, la page affiche un avertissement de sécurité : la clé privée ne sert à signer qu’en local et n’est pas conservée par la plateforme ; l’environnement Web3 reste risqué, utilisez donc un portefeuille dédié avec un petit montant et vérifiez que vous êtes sur le site officiel.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-security-warning.png" alt="Avertissement de sécurité avant import"><figcaption><p>Avertissement de sécurité avant l'import</p></figcaption></figure>

Dans la fenêtre d’import, collez les clés privées ou importez un fichier, choisissez si vous voulez aussi les enregistrer dans l’assistant portefeuille local, puis confirmez l’import.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-modal.png" alt="Fenêtre d'import manuel de portefeuilles"><figcaption><p>Import manuel de portefeuilles</p></figcaption></figure>

Une fois l’import terminé, la liste affiche les adresses, le solde SOL, etc. Utilisez « Actualiser » pour mettre à jour les soldes et la suppression pour retirer les portefeuilles inutiles.

### 4. Choisir le mode de collecte

Dans « Choisir le mode de collecte », sélectionnez une seule option (évitez les réglages contradictoires) :

* **Tout envoyer / Tout collecter** : transférer autant que possible le solde disponible de ce token (ou de SOL)
* **Montant à collecter** : transférer un montant fixe depuis chaque portefeuille
* **Conserver un solde** : garder un montant défini sur chaque portefeuille et transférer le reste

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-send-all.png" alt="Mode de collecte : tout envoyer"><figcaption><p>Mode de collecte : tout envoyer</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-fixed-amount.png" alt="Mode de collecte : montant défini ou solde conservé"><figcaption><p>Mode de collecte : montant à collecter / conserver un solde (frais 0.0005 SOL / adresse)</p></figcaption></figure>

### 5. Sélectionner les portefeuilles et lancer la collecte

Cochez les portefeuilles concernés, puis cliquez sur « Collecter ». Le système vous demande de confirmer à nouveau l’adresse de réception — **l’opération on-chain est irréversible, vérifiez attentivement**. Après confirmation, attendez la fin de l’exécution ; actualisez pour voir si le solde est bien arrivé sur l’adresse de réception.

{% hint style="warning" %}
Vérifiez l’adresse de réception avant de lancer l’opération. Les clés privées ne servent qu’à signer côté front-end ; en cas de doute, faites un essai avec un nouveau portefeuille et un petit montant avant de passer au lot complet.
{% endhint %}

## Résultats et points importants

* Le solde de la liste baisse, celui de l’adresse de réception augmente et la transaction est visible sur Solscan : la collecte a réussi.
* Les frais sont de **0.0005 SOL / adresse** ; le regroupement porte sur environ 8 portefeuilles SOL ou 5 portefeuilles de tokens par transaction, selon la page.
* Si un portefeuille émetteur n’a pas assez de SOL pour les frais de réseau, son adresse peut échouer : ajoutez des SOL puis relancez les éléments en échec.

## Questions fréquentes

### Q : Pourquoi certaines adresses échouent-elles lors de la collecte ?

**R :** Le plus souvent, le portefeuille n’a pas assez de SOL pour payer les frais de réseau, ou le réseau était congestionné. Ajoutez un peu de SOL sur l’adresse concernée, actualisez et réessayez.

### Q : La plateforme conserve-t-elle les clés privées ?

**R :** Non. La signature se fait côté front-end et la plateforme ne stocke pas les clés privées. Un portefeuille dédié avec un petit montant reste recommandé, et vérifiez que l’URL correspond au site officiel.

### Q : Peut-on collecter des Token-2022 ?

**R :** Oui, la page prend en charge Token-2022 (y compris les tokens avec frais) ; les détails de compatibilité sont indiqués à côté du formulaire.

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
