---
description: "Collez l’adresse d’un contrat et son ABI pour lire ou écrire n’importe quelle méthode, en une fois ou en boucle."
---

# Appeler un contrat : lire et écrire avec l’ABI

**[Ouvrir l'outil](https://www.gtokentool.com/fr/tool/call?chainId=56)** <!-- tool-cta -->

Collez l’adresse du contrat et son ABI : la page liste automatiquement toutes les méthodes en lecture et en écriture. Pour une méthode de lecture, saisissez les paramètres et lisez directement, sans signature. Pour une méthode d’écriture, vous pouvez définir un nombre d’exécutions et un intervalle : 1 pour un appel unique, N pour répéter N fois dans l’ordre.

## Prérequis

1. Ouvrez l’outil d’appels de contrat : [https://www.gtokentool.com/tool/call?chainId=56](https://www.gtokentool.com/tool/call?chainId=56), et sélectionnez dans la barre du haut le réseau du contrat.
2. L’adresse du contrat et l’**ABI au format JSON** : l’onglet Contract de l’explorateur de blocs permet de la copier en entier, sans retoucher le format.
3. Les méthodes en lecture ne demandent pas de portefeuille. Les méthodes en écriture exigent soit un portefeuille connecté (confirmation à chaque transaction), soit une clé privée locale (sans confirmation unitaire), plus assez de monnaie native pour le gas.

## Étapes

### 1. Saisissez l’adresse et l’ABI, puis lancez l’analyse

Dans la carte « Contrat et ABI », saisissez l’adresse, collez l’ABI et cliquez sur `Analyser l’ABI`. En cas de succès, la page affiche `X méthodes en lecture · Y méthodes en écriture`. Les contrats analysés sont enregistrés dans la liste « Contrats enregistrés » du navigateur pour être réutilisés ensuite.

<figure><img src="../../.gitbook/assets/en-tool-call-abi.png" alt=""><figcaption><p>L’analyse de l’ABI affiche le nombre de méthodes en lecture et en écriture</p></figcaption></figure>

### 2. Choisissez la méthode à appeler

La carte « Choisir une méthode » répartit les méthodes en deux groupes, lecture et écriture ; chaque bouton porte la signature complète, par exemple `balanceOf(address)` ou `transfer(address,uint256)`.

<figure><img src="../../.gitbook/assets/en-tool-call-methods.png" alt=""><figcaption><p>Les méthodes de lecture et d’écriture sont listées en deux groupes</p></figcaption></figure>

### 3. Saisissez les paramètres et lisez

Une fois une méthode de lecture sélectionnée, renseignez les paramètres en suivant les champs (les tableaux se séparent par des virgules) et cliquez sur `Lire`. Le résultat apparaît dans la carte « Résultat d’exécution » : `1 appel : 1 réussi · 0 échec`, suivi du numéro d’appel, du statut et de la valeur de retour.

<figure><img src="../../.gitbook/assets/en-tool-call-read.png" alt=""><figcaption><p>Lecture de balanceOf : la valeur brute uint256 renvoyée</p></figcaption></figure>

La valeur de retour est la valeur brute on-chain, sans conversion selon les décimales : pour un solde ERC-20, divisez-la vous-même par `10^decimals`. Dans l’exemple ci-dessus, il faut diviser par 10^18 pour obtenir la quantité de tokens.

### 4. Méthodes d’écriture : nombre d’appels et intervalle

Une fois une méthode d’écriture sélectionnée, une carte « Mode d’appel » apparaît : `Nombre d’appels` à 1 pour un appel unique, 50 au maximum ; `Intervalle entre les appels (ms)` à 0 pour enchaîner immédiatement, 60000 ms au maximum. Deux modes de signature au choix : `Portefeuille connecté (confirmation à chaque transaction)` ou `Clé privée locale (sans confirmation unitaire)`.

<figure><img src="../../.gitbook/assets/en-tool-call-loop.png" alt=""><figcaption><p>Les méthodes d’écriture permettent de régler le nombre d’appels, l’intervalle et le mode de signature</p></figcaption></figure>

Avant d’écrire, vous pouvez lancer un `Appel statique (sans gas)` pour récupérer la valeur de retour ou le motif exact de l’échec ; une fois rassuré, cliquez sur `Envoyer la transaction` ou `Répéter la transaction N fois`. Un clic sur `Arrêter` en cours de boucle n’affecte que les tours suivants : les transactions déjà envoyées ne peuvent pas être annulées.

## Résultat et points importants

* Chaque tour attend le reçu du précédent avant d’envoyer le suivant, dans l’ordre on-chain. Un échec arrête la boucle par défaut ; cochez « Continuer après un échec » pour aller jusqu’au bout.
* Le nombre d’appels est plafonné à 50 et l’intervalle à 60000 ms ; une valeur hors limites est bloquée au clic.
* La clé privée ne sert à signer que dans la mémoire de la page : elle n’est ni envoyée ni stockée localement, et disparaît au rafraîchissement. Pour une boucle, n’utilisez qu’un portefeuille temporaire dédié à l’opération.
* Sur une méthode `payable`, `Monnaie native par appel` est envoyée à chaque transaction : le nombre d’appels multiplié par le montant est débité du solde.
* Les méthodes de lecture restent en appel unique, sans réglage de nombre ni d’intervalle, et ne consomment pas de gas.

## Questions fréquentes

### Q : Peut-on appeler un contrat non open source ou non vérifié ?

**R :** Oui. L’outil ne s’appuie que sur l’ABI et n’exige aucune vérification. En revanche, si l’ABI ne correspond pas aux méthodes réelles du contrat, l’appel échoue.

### Q : Pourquoi le résultat est-il une longue suite de chiffres ?

**R :** C’est la valeur brute `uint256`. Les soldes de tokens, les volumes totaux et autres quantités doivent être convertis selon les décimales du token (souvent 18) pour devenir lisibles.

### Q : Les 50 appels sont-ils envoyés simultanément ?

**R :** Non. Chaque tour attend le reçu du précédent, dans l’ordre des nonce ; l’intervalle règle le temps d’attente entre deux tours.

### Q : La clé privée saisie est-elle envoyée quelque part ?

**R :** Non. Elle ne sert qu’à signer localement dans le navigateur, sans envoi ni écriture sur disque, et disparaît au rafraîchissement ou à la fermeture de la page. N’utilisez pas un portefeuille contenant des fonds importants.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion proposé sur cette plateforme. Le cours des actifs virtuels est très volatil et investir ou négocier des actifs virtuels comporte des risques considérables. **Investissez avec prudence.**
