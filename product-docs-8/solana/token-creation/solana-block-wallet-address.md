---
description: "Utilisez l’autorité de gel d’un token pour geler ou dégeler un ou plusieurs comptes de détenteurs."
---

# Geler un compte Solana

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/Token/management/actions/freeze)** <!-- tool-cta -->

L’outil de gel de compte permet à l’équipe qui détient l’autorité de gel (Freeze Authority) de bloquer les comptes de token d’utilisateurs donnés. Un compte gelé ne peut plus recevoir ni envoyer ce token : c’est l’équivalent on-chain d’un blocage. Le dégel reste possible à tout moment. Compatible avec les tokens SPL et Token-2022.

Usages courants : geler des fonds volés lors d’un hack ou d’un piratage pour empêcher leur transfert, ou limiter les actions d’utilisateurs malveillants et de bots sur le token du projet. L’outil gère un compte à la fois, ou plusieurs après filtrage des comptes de détenteurs.

## Prérequis

1. Avoir conservé l’autorité de gel à la création du token, et que le portefeuille connecté soit bien l’adresse de cette autorité. Si l’autorité de gel a été abandonnée, la fonction est indisponible.
2. L’adresse cible à geler (ou dégeler) : il peut s’agir d’une adresse de portefeuille de détenteur ou d’un compte de token.
3. Assez de SOL dans le portefeuille pour les frais et les frais de réseau on-chain. Le « Récapitulatif de l’opération » à droite indique le coût (sur les captures, 0.05 SOL pour un gel unitaire et 0.0001 SOL par adresse pour un gel par lots ; le montant affiché sur la page fait foi).

## Étapes

### 1. Ouvrir la page « Geler un compte » et connecter le portefeuille

Ouvrez la page de gel de compte : [https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)

Connectez le portefeuille, puis sélectionnez le nœud **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-connect-modal.png" alt=""><figcaption><p>Connecter le portefeuille et choisir le réseau</p></figcaption></figure>

### 2. Choisir le mode : gel unitaire ou dégel

Deux modes sont proposés en haut de page : « Geler / Dégeler » traite une seule adresse ; « Gel / Dégel par lots » filtre les adresses de détenteurs puis agit en série (voir l’étape 4).

Pour une opération unitaire, cliquez sur « Geler / Dégeler ». Ce mode permet de geler ou de dégeler un portefeuille de détenteur ou un compte de token. Un compte gelé ne peut plus recevoir ni envoyer ce token.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-single.png" alt=""><figcaption><p>Gel unitaire</p></figcaption></figure>

### 3. Saisir les adresses et lancer « Geler » ou « Dégeler »

Saisissez d’abord l’adresse du token dans « Adresse du token ». Après chargement, le « Récapitulatif de l’opération » à droite affiche l’adresse de l’autorité de gel et indique si le portefeuille connecté la détient (il faut voir « Le portefeuille actuel détient l’autorité » pour continuer).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-token.png" alt=""><figcaption><p>Saisir l’adresse du token</p></figcaption></figure>

Renseignez ensuite les champs de « Adresse de l’opération » :

1. **Type d’adresse** : choisissez « Adresse du portefeuille de détenteur » ou « Adresse du compte de token ».
2. **Adresse** : saisissez l’adresse concernée.
3. **Action** : choisissez « Geler » ou « Dégeler ».

Une fois les champs remplis, le récapitulatif de droite affiche le symbole du token, la quantité détenue par l’adresse cible et l’état de gel. Après vérification, cliquez sur le bouton à droite et confirmez la transaction dans le portefeuille.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-target.png" alt=""><figcaption><p>Choisir le type d’adresse, saisir l’adresse et sélectionner l’action</p></figcaption></figure>

### 4. Gel / dégel par lots

Pour traiter plusieurs adresses d’un coup, cliquez sur « Gel / Dégel par lots ». L’outil filtre d’abord les adresses de détenteurs, puis applique le gel ou le dégel aux comptes sélectionnés.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk.png" alt=""><figcaption><p>Gel par lots</p></figcaption></figure>

**① Saisir l’adresse du token** : comme pour l’opération unitaire, commencez par l’adresse du token.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-token.png" alt=""><figcaption><p>Saisir l’adresse du token</p></figcaption></figure>

**② Choisir le type d’adresse et l’action** : le type d’adresse peut être « Adresse du portefeuille de détenteur » ou « Adresse du compte de détenteur » ; l’action est « Geler » ou « Dégeler ».

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-type.png" alt=""><figcaption><p>Choisir le type d’adresse et l’action</p></figcaption></figure>

**③ Définir les filtres (facultatif)** : vous pouvez indiquer une « Valeur de la position » (≥ un certain montant en SOL) et un « Solde de tokens » (≥ un certain montant). La valeur de la position est convertie en quantité de tokens au prix courant ; si les deux filtres sont renseignés, les adresses qui remplissent l’un ou l’autre sont conservées.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-filters.png" alt=""><figcaption><p>Valeur de la position et solde de tokens, champs facultatifs</p></figcaption></figure>

**④ Renseigner la liste blanche (facultatif)** : une adresse de portefeuille par ligne. Les adresses de la liste blanche ne sont pas gelées.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-allowlist.png" alt=""><figcaption><p>Liste blanche (exclusions)</p></figcaption></figure>

**⑤ Générer la liste de gel** : cliquez sur « Rechercher les portefeuilles de détenteurs ». Les adresses correspondantes sont ajoutées à la « liste noire » et leur nombre s’affiche. Vérifiez la liste point par point, puis envoyez l’opération par lots et confirmez la transaction dans le portefeuille.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-query.png" alt=""><figcaption><p>Rechercher les portefeuilles de détenteurs et générer la liste de gel</p></figcaption></figure>

## Résultat et points importants

* Une fois l’opération terminée, saisissez à nouveau l’adresse en mode unitaire et consultez l’« État de gel » à droite pour vérifier le résultat.
* Le gel ne concerne que les comptes gelés et n’affecte pas la circulation globale du token.
* Avant un gel par lots, vérifiez attentivement la liste noire et la liste blanche pour ne pas geler des utilisateurs légitimes. Un compte gelé par erreur peut être rétabli avec « Dégeler ».

## Questions fréquentes

### Q : En quoi consiste le blocage (gel) d’un compte ?

**R :** Geler un compte revient à suspendre temporairement les entrées et sorties de ce token pour ce compte. Un compte gelé ne peut plus recevoir le token, ni le retirer, ni le trader, jusqu’au dégel.

### Q : Qui peut geler un compte ?

**R :** Seul le portefeuille qui détient l’autorité Freeze (gel) du token peut effectuer cette opération.

### Q : Un compte gelé peut-il encore recevoir des tokens ?

**R :** Non. Un compte gelé ne peut plus recevoir ce token, ni en envoyer.

### Q : Comment dégeler un compte après l’avoir gelé ?

**R :** Le portefeuille qui détient l’autorité Freeze peut lancer le dégel à tout moment depuis cette page : il suffit de choisir « Dégeler » comme action.

### Q : Le gel d’un compte affecte-t-il la circulation normale du token ?

**R :** Il ne touche que les comptes gelés, sans impact sur la circulation globale du token.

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
