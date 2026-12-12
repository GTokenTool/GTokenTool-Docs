---
description: "Verrouiller des tokens ERC-20 jusqu’à une date donnée, puis les récupérer au déverrouillage ; prolongation et ajout de quantité pris en charge."
---

# Créer un verrou de tokens

**[Ouvrir l'outil](https://www.gtokentool.com/fr/lockrecords?chainId=56)** <!-- tool-cta -->

Le verrou de tokens consiste à placer une quantité définie de tokens dans un contrat de verrouillage : personne ne peut les retirer avant la date de déverrouillage. C’est utile pour les parts d’équipe, la trésorerie communautaire, les allocations d’investisseurs ou tout engagement public.

Le verrouillage est enregistré on-chain : la communauté peut le vérifier dans un explorateur de blocs. À l’échéance, rendez-vous dans [Mes verrouillages](https://www.gtokentool.com/lockrecords?chainId=56) pour déverrouiller et récupérer vos tokens.



## Prérequis

1. Un portefeuille EVM ([tutoriel d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), avec le token natif nécessaire pour payer le gas.
2. Les tokens ERC-20 à verrouiller, avec un solde suffisant.
3. Une date de déverrouillage future.

{% hint style="warning" %}
Si le token applique une taxe de transfert, des dividendes (y compris des dividendes LP) ou un plafond de détention par adresse, ajoutez d’abord l’adresse du contrat de verrouillage du réseau concerné à la liste blanche ou à la liste d’exclusion. Sinon, le transfert de verrouillage peut être taxé, les dividendes peuvent être anormaux, ou le verrouillage peut échouer à cause du plafond de détention par adresse.
{% endhint %}

La page affiche l’adresse du contrat de verrouillage du réseau en cours ; elle diffère d’un réseau à l’autre.

## Étapes

### 1. Connecter le portefeuille et choisir le réseau

Ouvrez [https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56), connectez le portefeuille et choisissez le réseau.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Choisir Injected lors de la connexion du portefeuille</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-tokenlock-form.png" alt=""><figcaption><p>Renseigner les paramètres du verrou de tokens</p></figcaption></figure>

### 2. Renseigner les informations de verrouillage

* **Adresse du token** : l’adresse du contrat ERC-20 à verrouiller. Une fois saisie, le nom, le symbole, la précision et le solde du portefeuille sont lus.
* **Quantité verrouillée** : la quantité de tokens à verrouiller, sans dépasser le solde du portefeuille. `Max` à côté permet de reprendre tout le solde en un clic.
* **Date de déverrouillage** : obligatoirement dans le futur ; le déverrouillage n’est possible qu’à l’échéance.
* **Nom du verrou** : inscrit dans le contrat, facultatif, par exemple « Verrou d’équipe », 200 caractères maximum.

<figure><img src="../.gitbook/assets/en-lock2-token-form-2026-12.png" alt=""><figcaption><p>Renseigner l’adresse du token, la quantité verrouillée, la date de déverrouillage et le nom du verrou</p></figcaption></figure>

### 3. Envoyer

Le premier verrouillage nécessite d’approuver le token auprès du contrat de verrouillage ; si l’approbation existante est suffisante, cette étape est ignorée et le verrouillage se fait directement.

<figure><img src="../.gitbook/assets/en-lock2-token-submit-2026-12.png" alt=""><figcaption><p>Cliquer sur « Confirmer le verrouillage » et effectuer l’approbation puis le verrouillage dans le portefeuille</p></figcaption></figure>

Cliquez sur `Confirmer le verrouillage` et effectuez l’approbation puis la transaction de verrouillage dans le portefeuille. En cas de succès, le verrou apparaît dans [Mes verrouillages](https://www.gtokentool.com/lockrecords?chainId=56).

## Résultat et points importants

* Dans [Mes verrouillages](https://www.gtokentool.com/lockrecords?chainId=56), vous pouvez consulter les quantités verrouillées, déverrouillables et déverrouillées, ainsi que la date de déverrouillage.
* À l’échéance, cliquez sur `Déverrouiller` pour récupérer vos tokens.
* Avant l’échéance, vous pouvez encore :
  * `Prolonger le verrou` : repousser la date de déverrouillage ;
  * `Ajouter des tokens` : ajouter une quantité. Le contrat ne permet que d’augmenter la quantité verrouillée, jamais de la réduire.

Pour le détail complet des opérations, voir [Mes verrouillages : déverrouillage, prolongation et ajout](lock-records.md).

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Après la création, le verrou est visible dans « Mes verrouillages »</p></figcaption></figure>

## Questions fréquentes

### Q : Peut-on déverrouiller avant l’échéance ?

**R :** Non. La date de déverrouillage est inscrite dans le contrat de verrouillage : personne ne peut retirer les tokens avant l’échéance, et c’est précisément ce qui rend le verrou crédible aux yeux de la communauté.

### Q : Peut-on modifier la durée du verrouillage ?

**R :** Elle peut être prolongée, jamais raccourcie. Dans « Mes verrouillages », cliquez sur « Prolonger le verrou » et choisissez une date plus lointaine.

### Q : Peut-on verrouiller en plusieurs fois ?

**R :** Oui. Chaque verrouillage crée une entrée distincte ; vous pouvez aussi ajouter une quantité à une entrée existante via « Ajouter des tokens ».

### Q : Les données de verrouillage sont-elles publiques ?

**R :** Oui. L’adresse du contrat de verrouillage, la date de déverrouillage et les quantités sont inscrites on-chain : la communauté peut les vérifier dans un explorateur de blocs.

### Q : Pourquoi faut-il ajouter le token à la liste blanche lorsqu’il a une taxe ou des dividendes ?

**R :** Parce que le contrat de verrouillage reçoit les tokens comme une adresse ordinaire. Si le token prélève une taxe, verse des dividendes ou limite la détention par adresse lors du transfert, le verrouillage peut être taxé, produire des dividendes anormaux ou échouer. Ajoutez le contrat de verrouillage à la liste blanche ou à la liste d’exclusion avant de verrouiller.

### Q : Que faire si j’ai oublié la date de déverrouillage ?

**R :** Connectez le portefeuille utilisé pour le verrouillage et ouvrez [Mes verrouillages](https://www.gtokentool.com/lockrecords?chainId=56) : chaque entrée affiche la date de déverrouillage et son statut actuel.

## Se connecter à GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Le prix des actifs virtuels est très volatil ; négocier des actifs virtuels comporte un risque important. **Investissez avec prudence.**
