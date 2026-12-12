---
description: "Créez un pool de staking NFT : les utilisateurs déposent des NFT d’une collection donnée, minent des récompenses à la seconde, avec verrouillage et commission de parrainage."
---

# Créer un staking NFT minier

**[Ouvrir l'outil](https://www.gtokentool.com/fr/pledgeNFT?chainId=56)** <!-- tool-cta -->

Le staking NFT minier consiste à déposer des NFT dans un pool pour produire du token de récompense au fil du temps. Un utilisateur peut staker plusieurs NFT à la fois ; les récompenses s’accumulent à la seconde, se réclament à tout moment, et le retrait rend exactement les mêmes NFT.

Le processus de création est presque identique à [Créer un staking minier](create-mining.md) ; la différence tient au dépôt, qui est une collection NFT plutôt qu’un ERC-20.



## Prérequis

1. Un portefeuille EVM ([guide d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), avec de la monnaie native pour les frais de déploiement et le gas.
2. L’**adresse du contrat NFT** accepté. Le pool n’accepte que les NFT de cette collection, et l’utilisateur doit approuver ses NFT avant de staker.
3. Le **token de récompense** : celui que les utilisateurs minent, distribué depuis le portefeuille du créateur. Prévoyez « récompense quotidienne × nombre de jours ».
4. Décidez si vous fixez une période de verrouillage et une commission de parrainage.

## Étapes

### 1. Connectez le portefeuille et choisissez le réseau

Ouvrez [https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56), connectez le portefeuille et choisissez le réseau.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-form.png" alt=""><figcaption><p>Saisie des paramètres du staking NFT minier</p></figcaption></figure>

### 2. Renseignez les paramètres de minage

<figure><img src="../.gitbook/assets/en-ft-nftstaking-fields.png" alt=""><figcaption><p>Saisie du contrat NFT, du token de récompense et de la récompense quotidienne</p></figcaption></figure>

* **Date de début** : les intérêts ne courent qu’à partir de ce moment.
* **Durée de minage (jours)** : pendant combien de jours le pool fonctionne.
* **Adresse du contrat NFT** : seuls les NFT de cette collection sont acceptés.
* **Token de récompense** : l’adresse du token que les utilisateurs minent.
* **Adresse du propriétaire** : l’administrateur du pool, qui peut modifier les informations du projet et la durée de verrouillage ; le portefeuille courant par défaut.
* **Récompense quotidienne** : la quantité de token de récompense distribuée chaque jour ; les décimales sont acceptées.

### 3. Limites facultatives

<figure><img src="../.gitbook/assets/en-ft-nftstaking-limits.png" alt=""><figcaption><p>Réglage de la période de verrouillage et d’un plafond par adresse, entre autres options</p></figcaption></figure>

Une fois les interrupteurs correspondants activés, vous pouvez définir :

* **Staking maximum / minimum** : le nombre de NFT déposables par adresse.
* **Commission de parrainage (%)** : part des gains de minage des filleuls versée à l’invite.
* **Période de verrouillage (jours)** : nombre de jours à attendre avant de pouvoir retirer ; 0 signifie aucun verrouillage.

La page calcule le total de récompenses en temps réel : vérifiez le solde de tokens de récompense avant l’envoi.

### 4. Vérifiez les frais et créez

Après vérification, cliquez sur `Confirmer la création du staking NFT`, puis approuvez le token de récompense et payez les frais de déploiement et le gas dans le portefeuille. Une fois le déploiement réussi, le pool apparaît immédiatement dans la [liste des stakings NFT](https://www.gtokentool.com/miningListnft).

<figure><img src="../.gitbook/assets/en-ft-nftstaking-submit.png" alt=""><figcaption><p>Vérification des frais avant la confirmation de la création du staking NFT</p></figcaption></figure>

## Résultat et points importants

* Les utilisateurs trouvent le pool dans la [liste des stakings NFT](https://www.gtokentool.com/miningListnft), puis peuvent y staker plusieurs NFT à la fois, retirer et réclamer leurs gains.
* La page du pool affiche le nombre de participants, le total staké, les dates de début et de fin, le total distribué, la durée de verrouillage, ainsi que la collection NFT acceptée et le token de récompense.
* Le propriétaire peut, depuis la [gestion du pool](https://www.gtokentool.com/mining/info?chainId=56), modifier le nom du projet, sa description, les liens sociaux et la durée de verrouillage ; récompenses, durée et quotas ne sont plus modifiables après la création.
* Les NFT sont conservés par le pool pendant le staking et rendus avec les mêmes tokenId au retrait.

## Questions fréquentes

### Q : Quels NFT peuvent être stakés ?

**R :** Uniquement ceux de la collection définie au déploiement du pool. La page du pool affiche son adresse : vérifiez-la avant de staker.

### Q : Combien de NFT peut-on staker à la fois ?

**R :** Vous pouvez en sélectionner plusieurs. La page limite la sélection au nombre de NFT de cette collection que vous détenez ; chaque adresse reste soumise aux réglages de staking minimum et maximum.

### Q : Récupère-t-on les mêmes NFT ?

**R :** Oui. Les NFT sont conservés par le contrat du pool pendant le staking et rendus avec les mêmes tokenId au retrait.

### Q : Peut-on retirer pendant la période de verrouillage ?

**R :** Non. La période de verrouillage démarre au dernier staking et le retrait n’est possible qu’à son terme ; les récompenses déjà produites restent réclamables pendant cette période.

### Q : Que se passe-t-il si le pool de récompenses se vide ?

**R :** Le staking reste possible, mais aucun nouveau gain n’est produit tant que le projet n’a pas réapprovisionné le token de récompense.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion proposé sur cette plateforme. Le cours des actifs virtuels est très volatil et investir ou négocier des actifs virtuels comporte des risques considérables. **Investissez avec prudence.**
