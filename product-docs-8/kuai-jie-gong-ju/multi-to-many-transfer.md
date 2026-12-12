---
description: "Un portefeuille émetteur par adresse de réception, signature locale et envoi transaction par transaction : l’outil de transfert EVM plusieurs vers plusieurs."
---

# Transfert plusieurs vers plusieurs

**[Ouvrir l'outil](https://www.gtokentool.com/fr/sendertoken/many-to?chainId=56-many?chainId=56)** <!-- tool-cta -->

Le transfert plusieurs vers plusieurs ne consiste pas à envoyer des tokens depuis un seul portefeuille vers toute une liste, mais à apparier les lignes : « le premier portefeuille émetteur envoie à la première adresse, le deuxième à la deuxième », et ainsi de suite. Chaque paire est signée et envoyée par son propre portefeuille source, avec un montant identique pour tous ou un montant et un rythme propres à chaque paire. L’outil convient pour répartir les soldes de plusieurs portefeuilles selon une liste.

## Prérequis

1. La page de transfert plusieurs vers plusieurs : [https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56](https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56).
2. La clé privée des portefeuilles émetteurs, une par ligne. Chaque portefeuille doit contenir de quoi couvrir « montant envoyé + frais de service + gas ».
3. Les adresses de réception, une par ligne, en nombre identique aux clés privées : la première clé privée correspond à la première adresse.
4. Pour envoyer un token, préparez l’adresse du contrat ERC-20 / BEP-20 ; laissez l’adresse du token vide pour envoyer la monnaie principale de la chaîne en cours.
5. Cet outil ne demande pas de connecter un portefeuille de navigateur : la signature utilise les clés privées que vous saisissez.
6. Les frais de service sont facturés « par paire de portefeuilles » : sur BNB Chain, la page affiche 0,0005 BNB par paire. Après un changement de chaîne, la facturation suit la monnaie principale de la chaîne, selon la ligne de frais en bas de page.

## Étapes

### 1. Saisir les clés privées d’envoi et les adresses de réception

Ouvrez la page et vérifiez d’abord que le réseau en haut à droite est BNB Chain (vous pouvez aussi y accéder directement avec `?chainId=56`). Une adresse de token vide signifie un envoi en BNB ; avec une adresse de contrat, le token correspondant est envoyé.

À gauche, dans « Adresse d’envoi (clé privée) », saisissez une clé privée par ligne ; à droite, dans « Adresse de réception », une adresse par ligne. Les deux colonnes s’apparient ligne par ligne. Avec beaucoup de portefeuilles, cliquez sur « Importer un fichier d’appariement » : le CSV contient une paire « clé privée, adresse de réception » par ligne, le montant étant facultatif ; en cas de doute sur le format, cliquez sur « Télécharger le modèle ».

Les doublons sont supprimés automatiquement à la sortie du champ et le bas de page affiche « Portefeuilles émetteurs : N / Adresses de réception : N » : les deux nombres doivent être identiques pour passer à l’étape suivante.

<figure><img src="../.gitbook/assets/en-mm-step1-pairs.png" alt=""><figcaption><p>Après avoir saisi les clés privées et les adresses de réception ligne par ligne, cliquer sur « Suivant » (les clés privées sont masquées sur la capture)</p></figcaption></figure>

### 2. Choisir le mode de montant et l’intervalle d’envoi

Cliquez sur « Suivant » pour passer à la page de confirmation. Les quatre chiffres en haut donnent tout de suite une vue d’ensemble : actifs, nombre de paires, total des transferts et gas estimé.

* **Montant du transfert** : montant fixe, solde total, conserver un solde fixe, aléatoire dans une plage, personnalisé ligne par ligne. Avec « solde total », les frais de service et le gas sont d’abord déduits du token natif avant l’envoi ; avec « personnalisé ligne par ligne », saisissez les montants dans la colonne « Quantité » du tableau en dessous.
* **Intervalle d’envoi** : aucun, fixe ou aléatoire. Sans intervalle, jusqu’à 5 portefeuilles sources sont traités en parallèle par lot ; avec un intervalle, chaque envoi attend la confirmation du précédent.

Le tableau liste paire par paire « portefeuille émetteur / solde / adresse de réception / quantité ». Si le solde ne couvre pas le transfert, les frais de service et le gas, la quantité s’affiche en rouge avec la raison en dessous ; l’icône d’actualisation à côté de « Solde » permet de relire les soldes.

<figure><img src="../.gitbook/assets/en-mm-step2-confirm.png" alt=""><figcaption><p>Page de confirmation : mode de montant, intervalle d’envoi et tableau de vérification paire par paire</p></figcaption></figure>

### 3. Vérifier les frais de service et envoyer

Le bas de page indique les frais de service de la chaîne en cours, par exemple « Frais : 0,0005 BNB / par paire de portefeuilles » sur BNB Chain, soit 0,0015 BNB pour 3 paires. Après vérification, cliquez sur « Envoyer la transaction ».

Lors de l’envoi, la clé privée du portefeuille source signe en local puis diffuse directement la transaction : aucune confirmation à donner une par une dans un portefeuille de navigateur. Vous pouvez cliquer sur « Arrêter » en cours de route : seules les paires suivantes sont stoppées ; une paire en échec peut être relancée séparément et le résultat peut être exporté en CSV pour rapprochement.

<figure><img src="../.gitbook/assets/en-mm-fee.png" alt=""><figcaption><p>Les frais de service par paire sont indiqués en bas de page : vérifiez-les une dernière fois avant d’envoyer</p></figcaption></figure>

## Résultat et points importants

* Chaque paire transfère d’abord les actifs au destinataire, puis paie séparément les frais de service (si les frais de la chaîne sont à 0, seul le transfert a lieu) ; le portefeuille source supporte le gas des deux transactions.
* Si les frais de service n’ont pas été payés alors que les tokens sont déjà partis, le tableau de résultats signale séparément « frais de service non envoyés » : il suffit de compléter ce paiement, sans renvoyer toute la paire.
* Un même portefeuille émetteur ne peut pas apparaître deux fois : en parallèle, les nonces entreraient en collision. Pour envoyer depuis un portefeuille vers plusieurs adresses, utilisez l’envoi par lots classique.
* L’envoi d’ERC-20 ne nécessite pas d’approbation (approve) : le token est transféré directement du portefeuille source au destinataire.
* Les clés privées ne restent que dans la mémoire de l’onglet courant, pour la signature locale : elles ne sont ni envoyées ni enregistrées dans le brouillon du formulaire.
* Avec « solde total » sur le token natif, une marge est conservée pour les frais de service et le gas : le portefeuille n’est jamais vidé au point de ne plus pouvoir envoyer de transaction.

## Questions fréquentes

### Q : Quelle différence avec l’envoi par lots classique ?

**R :** L’envoi par lots classique fait partir un seul portefeuille vers de nombreuses adresses ; le transfert plusieurs vers plusieurs associe à chaque portefeuille émetteur sa propre adresse de réception, si bien que chaque transfert a une adresse source différente.

### Q : Les clés privées sont-elles envoyées ou conservées ?

**R :** Non. Elles restent uniquement dans la mémoire de l’onglet courant, pour la signature locale : elles ne sont jamais envoyées à un serveur ni enregistrées dans le brouillon du formulaire.

### Q : Faut-il approuver le token au préalable pour envoyer de l’USDT ?

**R :** Non. Le token est transféré directement du portefeuille source au destinataire, sans demande d’approbation ; il suffit que chaque portefeuille source conserve assez de monnaie principale de la chaîne pour les frais de service et le gas.

### Q : Un échec au milieu affecte-t-il les autres portefeuilles ?

**R :** Non. Les autres paires continuent d’être envoyées et le tableau de résultats distingue les réussites, les échecs et les paires non traitées ; le bouton de relance ne renvoie que les paires inachevées, sans doubler celles déjà réussies.

### Q : Comment sont calculés les frais de service ?

**R :** Par paire, sans remise au volume : 0,0005 BNB par paire de portefeuilles sur BNB Chain, le gas des deux transactions de chaque paire étant payé par le portefeuille source.

### Q : Quelles chaînes sont prises en charge ?

**R :** Toutes les chaînes EVM accessibles depuis le menu réseau en haut à droite : BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, X Layer, etc. Sur chaque chaîne, les frais de service sont libellés dans sa monnaie principale ; après un changement de chaîne, fiez-vous à la ligne de frais en bas de page.

## Se connecter à GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Le prix des actifs virtuels est très volatil ; négocier des actifs virtuels comporte un risque important. **Investissez avec prudence.**
