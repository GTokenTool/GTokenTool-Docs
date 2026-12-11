---
description: "Adresses vanity de contrats : balayez des salt CREATE2 pour obtenir une adresse de contrat avec le préfixe ou le suffixe voulu, à vérifier avant le déploiement."
---

# Outil d’adresse vanity pour contrat

Astuce : installez d’abord l’extension MetaMask. Guide : [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

## Prérequis

* L’adresse du portefeuille qui déploiera le contrat et les paramètres de la factory (voir ce qu’affiche la page).
* Un préfixe ou un suffixe d’adresse défini.
* Le balayage vanity est calculé en local et reste gratuit.

## Étapes

### 1. Ouvrez l’outil et connectez le portefeuille

Ouvrez [Adresses vanity de contrats](https://gtokentool.com/tool/vanity?chainId=56), connectez votre portefeuille et vérifiez le réseau.

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>L’outil d’adresses vanity de contrats une fois le portefeuille connecté</p></figcaption></figure>

### 2. Définissez le préfixe ou le suffixe et lancez le balayage

Indiquez le préfixe ou le suffixe souhaité, puis lancez le balayage. Le calcul se fait en local et reste gratuit.

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption><p>undefined</p></figcaption></figure>

### 3. Copiez le bytecode et déployez

Une fois une adresse satisfaisante trouvée, copiez le bytecode fourni par la page et utilisez-le dans votre outil de déploiement (le déploiement reste payant en gas).

## Résultat et points importants

* L’outil balaye les salt CREATE2 pour produire une adresse de contrat avec le préfixe ou le suffixe demandé ; cela ne change que l’adresse, pas la logique du contrat.
* Le calcul est local et ne donne lieu à aucuns frais de plateforme ; plus la condition est longue, plus le balayage dure.
* Une fois le résultat trouvé, reportez le salt ou l’adresse dans la page de création du contrat correspondant, puis déployez.
* Si la condition est trop longue pour aboutir, raccourcissez le préfixe ou le suffixe, ou changez de condition.

## Questions fréquentes

### Q : L’outil est-il payant ?

**R :** Non, il est gratuit et ne consomme que du calcul local.

### Q : Peut-on définir à la fois un préfixe et un suffixe ?

**R :** Cela dépend des champs proposés par la page ; plus la condition est longue, plus le balayage dure.

### Q : Comment utiliser le résultat ?

**R :** Reportez le salt ou l’adresse obtenue dans la page de création du contrat correspondant.

### Q : Le résultat est-il garanti ?

**R :** Plus la condition est longue, plus c’est difficile. Si le balayage n’aboutit pas, raccourcissez le préfixe ou le suffixe, ou changez de condition.
