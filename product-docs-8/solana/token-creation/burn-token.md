---
description: "Détruisez une quantité donnée de tokens depuis le portefeuille connecté pour réduire l’offre totale. Le burn est irréversible."
---

# Brûler des tokens Solana

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/Token/management/actions/burn-token)** <!-- tool-cta -->

L’outil de burn de GTokenTool détruit des tokens présents dans votre portefeuille : une fois brûlés, ils en sont définitivement retirés et l’offre totale diminue. Aucun contrat à écrire : choisissez le token, saisissez la quantité et confirmez dans le portefeuille.

Les équipes de projet l’utilisent pour appliquer un plan de déflation ou organiser une opération de burn, et afficher ainsi leur engagement sur le long terme. À noter : un burn ne garantit pas une hausse du cours.

## Prérequis

1. Un portefeuille Solana, par exemple Phantom ([installer Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Assez de SOL dans le portefeuille. Les frais de burn sont de 0.01 SOL ; les frais de réseau on-chain sont payés séparément par le portefeuille connecté.
3. L’adresse de contrat du token à brûler et la quantité prévue. Le token doit se trouver dans le portefeuille connecté.

## Étapes

### 1. Connecter le portefeuille

Ouvrez la page de burn de [GTokenTool](https://www.gtokentool.com) : [https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)

Cliquez sur la connexion en haut à droite, choisissez Phantom, puis sélectionnez le nœud **Main** (mainnet). Les captures ci-dessous utilisent le testnet ; pour une opération réelle, choisissez Main.

<figure><img src="../../.gitbook/assets/en-soltokb-burn-connect.png" alt=""><figcaption><p>Connecter le portefeuille et choisir le réseau</p></figcaption></figure>

### 2. Saisir le token à brûler

Renseignez l’adresse du token à brûler dans le champ prévu. Une fois le chargement terminé, la page affiche les informations du token : vérifiez qu’il s’agit bien du bon.

<figure><img src="../../.gitbook/assets/en-solburn-loaded.png" alt=""><figcaption><p>Saisir le token et charger ses informations</p></figcaption></figure>

### 3. Définir la quantité à brûler

Saisissez directement la quantité dans « Quantité à brûler », ou cliquez sur 25 %, 50 %, 75 % ou « Tout » pour remplir automatiquement une part du solde. Le solde disponible dans le portefeuille s’affiche sous le champ, ce qui permet de vérifier.

{% hint style="warning" %}
Le burn est irréversible : les tokens détruits quittent définitivement la circulation et ne peuvent pas être récupérés.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solburn-amount.png" alt=""><figcaption><p>Saisir ou sélectionner la quantité à brûler</p></figcaption></figure>

### 4. Envoyer le burn

Après une dernière vérification de la quantité, cliquez sur « `Confirmer le burn` » et confirmez la transaction dans la fenêtre du portefeuille. Une fois la transaction terminée, la page confirme le burn.


<figure><img src="../../.gitbook/assets/en-solburn-confirm.png" alt=""><figcaption><p>Confirmation dans le portefeuille</p></figcaption></figure>
<figure><img src="../../.gitbook/assets/en-solburn-success.png" alt=""><figcaption><p>Message de réussite du burn</p></figcaption></figure>

## Résultat et points importants

* Une fois le burn confirmé, le solde du portefeuille et l’offre totale du token diminuent d’autant.
* Avant de brûler, assurez-vous de bien comprendre l’objectif de l’opération et son impact sur l’économie du projet.
* Le burn est irréversible : les tokens brûlés sortent définitivement de la circulation. Vérifiez la quantité avec soin, car une erreur peut entraîner une perte financière inattendue.

## Questions fréquentes

### Q : Que signifie « fermer un compte » ?

**R :** Chaque fois que vous recevez un nouveau token, Solana ouvre automatiquement un compte de stockage dédié à ce token sous votre adresse. « Fermer le compte » consiste à détruire tous les tokens de ce compte et à le clôturer. Cela n’affecte pas votre portefeuille lui-même, aucune inquiétude à avoir.

### Q : Peut-on détruire un NFT ?

**R :** Il s’agit ici des jetons LP obtenus en ajoutant de la liquidité. Sur Orca, l’ajout de liquidité donne un NFT, dont le burn (burn de pool) n’est pas pris en charge pour l’instant ; seuls les LP de Raydium et de Meteora peuvent être détruits actuellement.

### Q : Peut-on retirer la liquidité après avoir brûlé le pool ?

**R :** Non. Après le burn du pool, il est définitivement impossible de retirer la liquidité.

### Q : Un burn peut-il être annulé ?

**R :** Non. Les tokens brûlés sont définitivement retirés et ne peuvent pas être récupérés.

### Q : Un burn fait-il monter le cours ?

**R :** Un burn ne garantit pas une hausse du cours, mais la réduction de l’offre peut créer un effet de rareté.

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
