---
description: "Exportez gratuitement les adresses et les positions des détenteurs d’un token Solana, avec filtrage par classement ou par position minimale, sans connecter de portefeuille."
---

# Snapshot d’un token Solana

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/Token/Snapshot)** <!-- tool-cta -->

L’outil de snapshot de GTokenTool lit la répartition des positions d’un token à un instant donné, filtre les adresses de détenteurs selon vos critères et exporte le résultat dans un fichier xlsx. L’outil est gratuit et ne demande aucune connexion de portefeuille.

Un snapshot sert souvent à préparer un airdrop, à établir une liste de droits de vote ou de récompenses ; il permet aussi de mesurer la concentration des positions et d’identifier les gros détenteurs.

## Tutoriel vidéo

{% embed url="https://youtu.be/_0CcJeQTcHs" %}

## Prérequis

1. L’adresse du contrat du token à snapshoter (Mint Address).
2. Aucune connexion de portefeuille et aucun frais ne sont nécessaires.

## Étapes

### 1. Ouvrir la page de snapshot et choisir le mainnet

Ouvrez la page [Snapshot de token](https://sol.gtokentool.com/zh-CN/Token/Snapshot) et sélectionnez le nœud **Main** (mainnet). Cette fonction ne nécessite pas de connecter un portefeuille.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-page.png" alt=""><figcaption><p>Ouvrir la page de snapshot et choisir le mainnet</p></figcaption></figure>

### 2. Saisir l’adresse du token

Collez dans « Adresse du token » l’adresse du token à snapshoter. Une fois l’adresse reconnue, le nom et l’icône du token s’affichent en dessous : vérifiez qu’il s’agit bien du token recherché.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-token.png" alt=""><figcaption><p>Saisir l’adresse et afficher les informations du token</p></figcaption></figure>

### 3. Définir les filtres et cliquer sur « Snapshot immédiat »

Dans « Filtres des données du snapshot », définissez le périmètre à exporter :

* **Classement des positions** : choisissez un palier comme TOP100, TOP500, TOP1000 ou TOP2000, ou indiquez dans « Quantité » le nombre d’adresses à exporter.
* **Détention minimale de tokens** : facultatif. Si vous renseignez une valeur, seules les adresses détenant au moins ce montant sont conservées.

Cliquez ensuite sur « Snapshot immédiat ».

### 4. Consulter et télécharger le résultat

Une fois le snapshot terminé, vous pouvez consulter le résultat sur la page et télécharger les données (fichier xlsx, nommé wallets.xlsx par défaut) pour préparer un airdrop ou vos analyses.

<figure><img src="../../.gitbook/assets/image (531).png" alt=""><figcaption><p>Télécharger les données du snapshot</p></figcaption></figure>

## Résultat et points importants

* Si la page confirme le téléchargement et que vous obtenez un fichier xlsx, le snapshot est terminé.
* Les données correspondent à la hauteur de bloc ou à l’instant de la génération : les mouvements de positions ultérieurs n’apparaissent pas dans le fichier exporté. Pour des données à jour, relancez un snapshot.

## Questions fréquentes

### Q : Quels types de tokens l’outil prend-il en charge ?

**R :** Tous les tokens conformes au standard SPL : tokens standard, Token-2022 et tokens à dividendes.

### Q : Quelles adresses peut-on filtrer ?

**R :** Vous pouvez cibler les 100 à 10 000 premières adresses de détenteurs ou fixer une détention minimale pour définir votre audience.

### Q : Le résultat est-il exportable ?

**R :** Oui, il s’exporte au format xlsx, pratique pour un airdrop ou une analyse de marché.

### Q : Les données du snapshot sont-elles exactes ?

**R :** Elles correspondent à une hauteur de bloc ou à un instant précis ; passé ce point, les positions peuvent avoir changé.

### Q : L’outil de snapshot est-il payant ?

**R :** Non, il est gratuit.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [suivre les actualités](https://x.com/gtokentool)
* **Documentation officielle** : [consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [s’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, pour quelque raison que ce soit et à sa seule discrétion, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion disponible sur sa plateforme. Le prix des actifs virtuels est très volatil : investir ou trader des actifs virtuels comporte des risques importants. **Investissez avec prudence.**
