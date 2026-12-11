---
description: "Sans connecter de portefeuille, saisissez une adresse de token pour consulter les autorités, les métadonnées, la concentration des positions et les pools de liquidité."
---

# Analyse de sécurité d’un contrat Solana

L’outil d’analyse de sécurité lit les autorités, la concentration des positions, les pools de liquidité et les informations de base d’un token Solana, puis signale les points à risque. Il constitue une première vérification avant un achat ou un partenariat ; les conclusions importantes doivent toujours être recoupées on-chain ou auprès des sources officielles du projet.

La fonction est gratuite et ne demande pas de connecter un portefeuille. Les résultats sont fournis à titre indicatif et ne constituent pas un conseil en investissement.

## Prérequis

1. L’adresse de contrat du token à analyser. Obtenez-la via les canaux officiels du projet et vérifiez qu’elle n’a pas été mal recopiée avant de lire les résultats.
2. Aucune connexion de portefeuille et aucun frais ne sont nécessaires.

## Étapes

### 1. Ouvrir la page d’analyse de sécurité et choisir le bon réseau

Dans les outils Solana de GTokenTool, ouvrez « Analyse de sécurité du contrat » (« Risques du contrat » dans le menu de gestion des tokens à droite). Vérifiez que le réseau en haut à droite est bien **Solana Mainnet** (mainnet). La fonction est utilisable sans connecter de portefeuille.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-page.png" alt=""><figcaption><p>Choisir le bon réseau</p></figcaption></figure>

### 2. Saisir l’adresse du token et cliquer sur « Analyser »

Collez l’adresse de contrat du token à vérifier dans le champ « Adresse du token », puis cliquez sur « Analyser ».

<figure><img src="../../.gitbook/assets/en-soltokb-audit-analyze.png" alt=""><figcaption><p>Saisir le token et lancer l’analyse</p></figcaption></figure>

### 3. Consulter les informations de base et l’analyse des risques

Une fois l’analyse terminée, la page affiche successivement :

**Informations de base** : nom du token, symbole, adresse du contrat, offre totale, ainsi que la blockchain, la précision, le mode de token (par exemple SPL Token 2022), l’adresse du créateur et la description. Vérifiez d’abord que le nom, le symbole, l’offre, la précision et le type de programme correspondent aux informations officielles. Une icône identique ne prouve pas qu’il s’agit du même token.

**Analyse des risques** : en haut à droite, le nombre d’éléments « sûrs » et « à risque » est résumé ; en dessous, chaque point est détaillé et étiqueté « sûr » ou « à risque » :

* **Contrat open source** : le programme du token est déployé on-chain et ne peut plus être modifié après l’émission.
* **Autorité de mint** : tant que l’autorité est active, le créateur peut émettre de nouveaux tokens à tout moment.
* **Autorité de gel** : tant que l’autorité est active, le créateur peut geler n’importe quel compte de détenteur.
* **Métadonnées modifiables** : tant qu’elles restent modifiables, le nom, le symbole ou l’icône peuvent être changés par la suite.
* **Part des 10 premiers détenteurs** : proportion cumulée des 10 premières adresses de détenteurs. Une part élevée traduit une forte concentration : une grosse vente peut faire chuter le cours.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-risk.png" alt=""><figcaption><p>Informations de base et analyse des risques</p></figcaption></figure>

### 4. Consulter les pools de liquidité et la répartition des positions

Continuez vers le bas :

**Pools de liquidité** : liste les pools de liquidité du token et leurs montants. En l’absence de pool, la mention « Aucune donnée » s’affiche.

**Répartition des positions** : affiche le nombre d’adresses de détenteurs, la part des 10 premiers et, pour chacune de ces 10 adresses, son rang, son adresse, sa part et sa quantité de tokens.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-holders.png" alt=""><figcaption><p>Pools de liquidité et répartition des positions</p></figcaption></figure>

## Comment lire les résultats

* Tant que les autorités de mint, de gel et de métadonnées restent actives, les détenteurs peuvent encore modifier l’offre, geler des comptes ou changer les métadonnées. La page le rappelle : un token dont l’émission ou les frais peuvent être modifiés présente un risque élevé. Si les frais de vente passent à 99 %, le token devient impossible à vendre (un « honeypot »), et l’émission supplémentaire peut produire le même effet.
* Plus la part des 10 premiers détenteurs est élevée, plus les positions sont concentrées et plus une vente massive pèse sur le cours.
* Cet outil ne fournit qu’une première vérification : les résultats sont indicatifs et ne constituent pas un conseil en investissement. Recoupez les conclusions importantes avec l’explorateur de blocs ou les sources officielles du projet.

## Questions fréquentes

### Q : Faut-il connecter un portefeuille pour utiliser l’analyse de sécurité ?

**R :** Non. Il suffit de saisir l’adresse du token.

### Q : L’analyse de sécurité est-elle payante ?

**R :** Non, elle est gratuite ; la page indique des frais de service « gratuits ».

### Q : Un résultat « sûr » suffit-il pour acheter sereinement ?

**R :** Non. L’analyse ne sert qu’à une première vérification des risques et ne constitue pas un conseil en investissement : les conclusions importantes doivent être recoupées on-chain ou auprès des sources officielles.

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
