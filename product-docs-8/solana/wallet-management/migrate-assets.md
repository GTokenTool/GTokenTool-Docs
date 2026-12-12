---
description: "Migrer les tokens du portefeuille connecté ou de portefeuilles importés vers une adresse cible ; frais de service d'environ 0.001 SOL par portefeuille."
---

# Solana : migrer des actifs

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/walletManagement/migrateAssets)** <!-- tool-cta -->

L’outil de **migration d’actifs** de GTokenTool transfère les tokens d’un portefeuille source vers une adresse de réception cible. Il prend en charge le mode **portefeuille unique** (le portefeuille connecté) et le mode **plusieurs portefeuilles** (import puis migration par lots). Pratique pour changer de portefeuille, regrouper des fonds ou isoler un risque.

La plateforme facture le tarif affiché sur la page : **environ 0.001 SOL / portefeuille** (l’aide indique 0.001 SOL par compte de token migré, et la page estime 0.001 SOL par portefeuille). Si le destinataire n’a pas encore de compte de token correspondant, l’émetteur paie en plus environ **0.00204 SOL** de rent par compte. Cet outil **ne ferme pas** les comptes de tokens vides et **ne rembourse pas** le rent.

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Assez de SOL dans le portefeuille source : frais de service, frais de réseau et rent des nouveaux comptes de tokens créés chez le destinataire.
3. Une adresse de réception exacte (vérifiez-la plusieurs fois : un transfert on-chain est irréversible).
4. Choisissez le réseau **Solana Mainnet**. Les captures de démonstration peuvent afficher « Connect » sans connexion réelle : connectez le portefeuille et sélectionnez le mainnet.

## Étapes

### 1. Ouvrir la page de migration et connecter le portefeuille

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)

En haut à droite, choisissez **Solana Mainnet**, puis cliquez sur « Connect » pour connecter le portefeuille.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-source.png" alt="Migration d'actifs depuis un portefeuille unique"><figcaption><p>Portefeuille source : unique / plusieurs</p></figcaption></figure>

### 2. Portefeuille unique : cocher les actifs et saisir l’adresse de réception

Le mode « Portefeuille unique », sélectionné par défaut, scanne le portefeuille connecté. Cliquez sur « Actualiser la liste », puis utilisez « Tout sélectionner » ou cochez les lignes une à une ; activez si besoin « Inclure le transfert de SOL ».

Saisissez l’adresse cible dans « Saisir l’adresse de réception ». En bas, la page récapitule le nombre de portefeuilles sélectionnés, le nombre de tokens et les frais estimés.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-list.png" alt="Liste des tokens"><figcaption><p>Actualiser la liste, cocher les actifs et « Inclure le transfert de SOL »</p></figcaption></figure>

### 3. Plusieurs portefeuilles : importer puis migrer (facultatif)

Passez en mode « Plusieurs portefeuilles », puis cliquez sur « Importer un portefeuille ». Deux options :

* **Assistant portefeuille local**
* **Import manuel de portefeuille**

En import manuel, collez les clés privées ligne par ligne ou importez un fichier ; le système déduplique les doublons. Vous pouvez aussi cocher « Enregistrer également dans l’assistant portefeuille local ».

<figure><img src="../../.gitbook/assets/en-solwal-migrate-multi-wallet.png" alt="Mode plusieurs portefeuilles"><figcaption><p>Mode plusieurs portefeuilles : migrer par lots après l'import</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-menu.png" alt="Menu d'import de portefeuilles"><figcaption><p>Menu d'import : assistant portefeuille local / import manuel</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-modal.png" alt="Fenêtre d'import de portefeuille"><figcaption><p>Import manuel : une clé privée par ligne, fichier accepté</p></figcaption></figure>

{% hint style="warning" %}
La clé privée ne sert qu’à signer en local. Après toute opération impliquant une clé privée, changez de portefeuille ; ne collez jamais une clé privée dans un environnement non fiable.
{% endhint %}

### 4. Vérifier les frais et confirmer la migration

Après avoir vérifié l’adresse de réception et les actifs cochés, cliquez sur le bouton de migration et confirmez la signature dans le portefeuille. Les frais de réseau réels peuvent varier légèrement : le résultat on-chain fait foi.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-receive.png" alt="Adresse de réception et frais"><figcaption><p>Adresse de réception, récapitulatif et frais, signature après « Connect »</p></figcaption></figure>

## Résultats et points importants

* Si l’adresse cible affiche bien les actifs reçus sur [Solscan](https://solscan.io), la migration a réussi.
* Les frais de référence sont ceux indiqués en bas de page (environ 0.001 SOL / portefeuille ; environ 0.00204 SOL par ATA créé chez le destinataire, à la charge de l’émetteur).
* La migration ne fait que déplacer des actifs : elle ne modifie pas les autorisations du contrat du token et ne ferme pas les comptes vides ni ne rembourse le rent. Pour récupérer le rent, utilisez la [récupération du rent](rent-withdrawal.md).

## Questions fréquentes

### Q : La migration affecte-t-elle les autorisations du token ou les droits liés à l’airdrop ?

**R :** En général, non. Les tokens sont simplement transférés vers une nouvelle adresse ; la configuration du contrat et des autorisations ne change pas. Tant que rien n’est brûlé ni vendu, les droits liés à la détention suivent l’adresse.

### Q : Pourquoi les frais estimés diffèrent-ils des frais réels ?

**R :** Si le destinataire n’a pas de compte de token, du rent s’ajoute ; les frais de réseau varient aussi. Fiez-vous au résultat après exécution.

### Q : Peut-on fermer les comptes vides et récupérer le rent au passage ?

**R :** Cet outil ne ferme pas les comptes vides. Utilisez la page de récupération du rent pour cela.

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
