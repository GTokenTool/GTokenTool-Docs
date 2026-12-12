---
description: "Enchaînez de petits ordres d’achat sur un token pump.fun avec des portefeuilles importés, en réglant vous-même les montants, l’ordre et les intervalles."
---

# Micro wash trading sur Pump

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/pump/pumpMicroTrade)** <!-- tool-cta -->

Le « micro wash trading » passe en boucle de petits ordres d’achat sur le token choisi, depuis vos portefeuilles importés. Vous définissez la fourchette de montant par achat, l’intervalle d’exécution, l’ordre des portefeuilles et, si besoin, un nombre de cycles maximum. L’apparition en page d’accueil de Pump dépend des règles de la plateforme : l’outil ne garantit aucune visibilité. Gardez la page ouverte pendant toute la durée d’exécution.

## Tutoriel vidéo

{% embed url="https://youtu.be/0AH0olcxezI" %}

## Prérequis

1. Un portefeuille Solana ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)), sur le réseau **Solana Mainnet**.
2. L’adresse d’un token encore échangeable sur la plateforme choisie (la plateforme par défaut de la page est **Pump** ; la liste propose aussi Raydium, PumpSwap, BonkFun, etc.).
3. Les portefeuilles importés dédiés à l’opération, chacun avec son montant d’achat, de quoi payer les frais de réseau et les frais de service facturés à chaque ordre.
4. **Frais (selon l’affichage actuel de la page)** : **0.001 SOL par ordre**, prélevés avec l’achat correspondant et payés par le portefeuille qui l’exécute.

## Étapes

### 1. Ouvrir la page de micro wash trading

Ouvrez : [https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)

Le titre de la page est « Micro wash trading ». Cliquez sur **Connect** pour connecter le portefeuille.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-01-full.png" alt="Page Micro wash trading, non connectée"><figcaption><p>Page avant connexion : token, liste des portefeuilles, réglages et journal d’exécution vide</p></figcaption></figure>

### 2. Choisir le token et la plateforme de trading

Dans « 01 Token », renseignez le token en suivant l’indication « Sélectionnez ou saisissez l’adresse du token » et vérifiez la plateforme de trading (sur la capture : **Pump**). La liste propose notamment Raydium, Pump, PumpSwap, BonkFun, BoopFun, Moonit, Meteora et Orca. Si le token a quitté la bonding curve, la page peut ne pas continuer : sélectionnez la plateforme où il est réellement coté.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-02-token.png" alt="Champ du token vide et plateforme"><figcaption><p>Saisir l’adresse du token et vérifier la plateforme de trading (ici Pump)</p></figcaption></figure>

### 3. Importer les portefeuilles

Dans « 02 Liste des portefeuilles », cliquez sur « Importer des portefeuilles ». L’état vide indique qu’aucun portefeuille n’est importé et invite à cliquer sur « Importer des portefeuilles ». Les colonnes du tableau sont : #, adresse, solde SOL, nombre d’exécutions, action. Le total affiche le nombre d’adresses, le solde SOL et le solde GTOKENTOOL.

{% hint style="warning" %}
Ne collez jamais de clé privée dans un chat. Après l’import, actualisez pour vérifier les soldes ; un portefeuille dont le solde est inférieur au montant d’un ordre plus les frais réservés peut être ignoré.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-03-wallets-empty.png" alt="Liste des portefeuilles vide"><figcaption><p>Importez les portefeuilles dédiés ; la liste est vide tant qu’aucun n’est importé</p></figcaption></figure>

### 4. Configurer les paramètres

Dans « 03 Réglages » (en laissant la tâche arrêtée) :

* **Montant par achat** : une fourchette est possible (exemple par défaut de la page : environ 0.01 à 0.02) ; deux valeurs identiques donnent un montant fixe. L’option « Aléatoire » peut être activée.
* **Intervalle d’exécution (secondes)**
* **Ordre des portefeuilles** : « Séquentiel » ou « Aléatoire »
* **Frais de mineur (gas)** : « Par défaut » ou « Rapide », etc.
* **Nombre de cycles** : désactivé, l’outil tourne jusqu’à l’arrêt manuel ; activé, il s’arrête seul après le nombre de cycles défini.

Sans connexion, le bouton affiche **Connect** ; une fois connecté et les portefeuilles cochés, lancez avec le bouton de la page. Les frais affichent **0.001 SOL par ordre**. Pour modifier les paramètres, arrêtez d’abord l’exécution, puis relancez.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-04-settings.png" alt="Réglages et frais"><figcaption><p>Régler le montant par achat, l’intervalle, l’ordre des portefeuilles, le gas et le nombre de cycles ; frais de 0.001 SOL par ordre</p></figcaption></figure>

### 5. Consulter le journal d’exécution

Le « Journal d’exécution » affiche 0 tant que rien ne tourne. Le tableau vide indique que chaque exécution y apparaîtra avec le portefeuille, l’heure et le hash de la transaction. Ce tutoriel ne montre qu’un journal vide et ne capture aucun hash réel.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-05-log-empty.png" alt="Journal d’exécution vide"><figcaption><p>Le journal est vide avant le démarrage ; ensuite, chaque ordre y affiche l’heure, le portefeuille et le hash</p></figcaption></figure>

## Résultat et points importants

* Chaque ordre est une transaction on-chain réelle ; fermer ou actualiser la page interrompt la boucle.
* La page signale que seuls les ordres d’environ 0.01 SOL minimum ont une chance d’apparaître en page d’accueil de Pump, sans aucune garantie.
* L’échec d’un ordre ne concerne généralement que cet ordre : la boucle reprend après l’intervalle. Les portefeuilles au solde insuffisant peuvent être ignorés.
* Vous financez vous-même ces portefeuilles, mais l’analyse on-chain peut encore les regrouper.

## Questions fréquentes

### Q : Le micro wash trading garantit-il une place sur la page d’accueil de Pump ?

**R :** Non. Le classement de la page d’accueil est contrôlé par Pump. Des achats répétés de petits montants augmentent seulement l’activité publique de trading, sans garantir un résultat.

### Q : Quel est le coût réel d’un ordre ?

**R :** 0.001 SOL de frais de service par ordre, plus les frais de réseau et les frais de priorité ; les SOL utilisés pour l’achat deviennent des tokens dans le portefeuille, la dépense réelle tient donc aux frais et au slippage.

### Q : Que se passe-t-il si un portefeuille n’a pas assez de solde ?

**R :** Le guide de la page indique qu’un portefeuille dont le solde est inférieur au montant de l’ordre plus les frais réservés est ignoré, puis l’outil passe au suivant sans interrompre le cycle.

### Q : Les clés privées sont-elles envoyées sur un serveur ?

**R :** Selon la page, les portefeuilles importés sont déchiffrés et signés localement dans le navigateur, seule la transaction signée part on-chain ; sauvegardez vos clés vous-même et ne les transmettez à personne.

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
