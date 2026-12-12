---
description: "Créez un pool de staking minier : récompense quotidienne, durée de minage, période de verrouillage et commission de parrainage, avec des récompenses accumulées à la seconde."
---

# Créer un staking minier

**[Ouvrir l'outil](https://www.gtokentool.com/fr/mining?chainId=56)** <!-- tool-cta -->

Le staking minier consiste à déposer ses tokens dans un pool pour en produire d’autres en continu, au fil du temps. Plus l’utilisateur stake et plus il stake longtemps, plus il accumule de récompenses : elles s’accumulent à la seconde, peuvent être réclamées à tout moment, et le dépôt d’origine est rendu au retrait.

L’outil de staking minier de GTokenTool déploie un pool en un clic : il suffit de définir la date de début, la durée de minage, la récompense quotidienne et la période de verrouillage. Ensuite, les utilisateurs stakent, retirent et réclament depuis la page du pool, tandis que le projet complète les informations et ajuste la durée de verrouillage depuis la page de gestion.



## Prérequis

1. Un portefeuille EVM ([guide d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), avec de la monnaie native pour les frais de déploiement et le gas.
2. Deux tokens définis :
   * **Token de staking** : celui que les utilisateurs déposent.
   * **Token de récompense** : celui qu’ils minent, distribué depuis le portefeuille du créateur.
3. Assez de tokens de récompense : **récompense totale = récompense quotidienne × nombre de jours de minage**. Au déploiement, ils sont approuvés au pool en cours de création, qui les prélève ensuite sur le portefeuille du créateur.
4. Décidez si vous fixez un montant minimum et maximum de staking par adresse, une commission de parrainage et une période de verrouillage.

## Étapes

### 1. Connectez le portefeuille et choisissez le réseau

Ouvrez [https://www.gtokentool.com/mining?chainId=56](https://www.gtokentool.com/mining?chainId=56), connectez le portefeuille et choisissez le réseau. Les frais de déploiement s’affichent selon le réseau courant.

<figure><img src="../.gitbook/assets/en-ft-staking-form.png" alt=""><figcaption><p>Saisie des paramètres de minage</p></figcaption></figure>

### 2. Renseignez les paramètres de minage

<figure><img src="../.gitbook/assets/en-ft-staking-tokens.png" alt=""><figcaption><p>Saisie du token de staking, du token de récompense et de la récompense quotidienne</p></figcaption></figure>

* **Date de début** : les intérêts ne courent qu’à partir de ce moment, qui peut être dans le futur.
* **Durée de minage (jours)** : pendant combien de jours le pool fonctionne.
* **Token de staking** : l’adresse de l’ERC-20 que les utilisateurs déposent.
* **Token de récompense** : l’adresse du token que les utilisateurs minent. Le nom et les décimales sont lus automatiquement.
* **Adresse du propriétaire** : l’administrateur du pool, qui peut modifier les informations du projet et la durée de verrouillage. Par défaut, le portefeuille courant.
* **Récompense quotidienne** : la quantité de token de récompense distribuée chaque jour ; les décimales sont acceptées.

### 3. Limites facultatives

<figure><img src="../.gitbook/assets/en-ft-staking-limits.png" alt=""><figcaption><p>Réglage de la période de verrouillage et d’un plafond par adresse, entre autres options</p></figcaption></figure>

* **Staking maximum** : plafond de dépôt par adresse.
* **Staking minimum** : dépôt minimal par adresse.
* **Commission de parrainage (%)** : part des gains de minage des filleuls versée à l’invite.
* **Période de verrouillage (jours)** : nombre de jours à attendre avant de pouvoir retirer ; 0 signifie aucun verrouillage.

La page calcule en temps réel le « montant total de récompenses » : avant l’envoi, vérifiez qu’il correspond au solde de tokens de récompense du portefeuille.

### 4. Vérifiez les frais et créez

Le bas de page affiche les frais de service de déploiement. Après vérification, cliquez sur `Confirmer la création du staking minier`, puis approuvez le token de récompense et payez les frais de déploiement et le gas dans le portefeuille. Si l’approbation existante suffit, elle est ignorée et le déploiement démarre directement.

<figure><img src="../.gitbook/assets/en-ft-staking-submit.png" alt=""><figcaption><p>Vérification des frais de déploiement avant la création du pool</p></figcaption></figure>

## Résultat et points importants

* Le pool apparaît dans la [liste des stakings miniers](https://www.gtokentool.com/miningList) : les utilisateurs peuvent chercher par adresse du token de staking et ouvrir la page du pool.
* La page du pool affiche le nombre de participants, le total staké, les dates de début et de fin, le total distribué, la durée de verrouillage et les tokens de staking et de récompense. C’est là que les utilisateurs stakent, retirent et réclament.

<figure><img src="../.gitbook/assets/en-ft-staking-pool-data.png" alt=""><figcaption><p>Données on-chain affichées sur la page du pool</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ft-staking-pool-stake.png" alt=""><figcaption><p>Staking et réclamation des gains par l’utilisateur</p></figcaption></figure>

* Le propriétaire peut, depuis la [gestion du pool](https://www.gtokentool.com/mining/info?chainId=56) :
  * modifier le nom du projet, sa description, son site officiel, Telegram, Twitter et YouTube, affichés sur la page de staking ;
  * modifier la durée de verrouillage, le décompte repartant du dernier staking de l’utilisateur ;
  * consulter le montant staké, le solde de récompenses et d’autres données on-chain.
* Hormis les informations du projet et la durée de verrouillage, les récompenses, la durée et les quotas ne sont plus modifiables après la création.

<figure><img src="../.gitbook/assets/en-ft-staking-console.png" alt=""><figcaption><p>Page de gestion du pool</p></figcaption></figure>

## Questions fréquentes

### Q : Comment les récompenses sont-elles calculées ?

**R :** Elles s’accumulent à la seconde. La récompense quotidienne du pool est fixe et chaque utilisateur en reçoit une part proportionnelle à son dépôt dans le total staké. Les gains en attente affichés sont un instantané on-chain en temps réel, réclamables à tout moment.

### Q : Les tokens stakés par les utilisateurs sont-ils prélevés ?

**R :** Non. Pendant le staking, les tokens sont conservés par le contrat du pool et rendus à l’utilisateur au retrait. Le créateur doit fournir le token de récompense, pas les tokens stakés par les utilisateurs.

### Q : Peut-on retirer pendant la période de verrouillage ?

**R :** Non. La période de verrouillage démarre au dernier staking de l’utilisateur et le retrait n’est possible qu’à son terme. Les récompenses déjà produites restent réclamables pendant cette période.

### Q : Peut-on modifier la récompense quotidienne ou la durée après la création ?

**R :** Non. Ces deux paramètres sont inscrits dans le contrat. Le propriétaire peut modifier les informations du projet et la durée de verrouillage ; pour le reste, il faut créer un nouveau pool.

### Q : Que se passe-t-il quand le pool de récompenses est épuisé ?

**R :** Le staking reste possible, mais aucune nouvelle récompense n’est produite tant que le projet n’a pas réapprovisionné le token de récompense.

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
