---
description: "Générez localement dans le navigateur des adresses et clés privées TON V4R2 par lots, puis exportez-les vers Excel."
---

# Créer des portefeuilles par lots sur TON

**[Ouvrir l'outil](https://ton.gtokentool.com/send?tab=2)** <!-- tool-cta -->

L’outil de création de portefeuilles par lots génère plusieurs adresses et clés privées TON en une seule fois : saisissez la quantité, cliquez sur « Générer les portefeuilles » ; les paires de clés sont créées localement dans le navigateur, la progression s’affiche en temps réel, vous pouvez arrêter à tout moment et exporter l’ensemble vers Excel. Idéal pour préparer des comptes secondaires avant un envoi par lots ou une collecte groupée.

Il n’y a pas de limite de 500 portefeuilles ; une nouvelle génération remplace le tableau courant sans s’additionner. Un nouveau portefeuille démarre avec 0 TON : il faut d’abord y transférer du TON pour pouvoir émettre des transactions.

## Prérequis

1. Il est conseillé de couper la connexion réseau avant de générer les portefeuilles, pour limiter l’exposition des clés privées dans un environnement connecté.
2. Déterminez la quantité à générer ; il n’y a pas de plafond fixe, mieux vaut commencer par un petit lot : pour plusieurs milliers, faites plusieurs passes et exportez à chaque fois.
3. Prévoyez un emplacement de stockage hors ligne (clé USB, ordinateur hors ligne…) : le fichier Excel exporté est en clair.
4. Comprenez que le fichier exporté équivaut au contrôle des portefeuilles : quiconque l’obtient peut utiliser les actifs de ces adresses.

## Étapes

### 1. Ouvrir la page de création par lots

Ouvrez la page : [https://ton.gtokentool.com/send?tab=2](https://ton.gtokentool.com/send?tab=2)

Aucune connexion de portefeuille n’est nécessaire : saisissez une quantité et lancez la génération.

<figure><img src="../.gitbook/assets/ton-batch-wallets-open-2026-12.png" alt="Générateur de portefeuilles"><figcaption><p>Entrée du générateur de portefeuilles</p></figcaption></figure>

### 2. Saisir la quantité

Dans « Saisir la quantité », indiquez le nombre de portefeuilles à générer. Pas de limite de 500 ; plus la quantité est élevée, plus la génération prend du temps.

<figure><img src="../.gitbook/assets/ton-batch-wallets-count-2026-12.png" alt="Saisie de la quantité"><figcaption><p>Saisissez la quantité dans le champ (cadre rouge)</p></figcaption></figure>

### 3. Lancer la génération

Après avoir cliqué sur « Générer les portefeuilles », la page affiche « Génération x / total » et une barre de progression ; le tableau se met à jour tous les 25 portefeuilles. Vous pouvez cliquer sur « Arrêter » à tout moment : les portefeuilles déjà générés sont conservés.

<figure><img src="../.gitbook/assets/ton-batch-wallets-progress-2026-12.png" alt="Progression de la génération"><figcaption><p>Cadre rouge : progression et bouton « Arrêter » ; en dessous, les portefeuilles déjà générés</p></figcaption></figure>

Une fois la génération terminée, le tableau liste l’adresse et la clé privée (phrase de récupération) de chaque portefeuille ; il reste à exporter vers Excel.

### 4. Exporter vers Excel et conserver hors ligne

Cliquez sur « Exporter vers Excel » pour exporter l’ensemble des portefeuilles générés. Le fichier contient les adresses et les clés privées : ce sont des données sensibles en clair, conservez-le hors ligne, jamais dans un cloud, une conversation ou un dépôt public.

Si vous préparez un nouveau lot, exportez d’abord le lot courant ; le nouveau lot remplace le tableau, sans s’additionner.

<figure><img src="../.gitbook/assets/ton-batch-wallets-export-2026-12.png" alt="Export vers Excel"><figcaption><p>Cadre rouge : cliquez sur « Exporter vers Excel » une fois la génération terminée</p></figcaption></figure>

## Résultat et points importants

* Des adresses et des clés privées apparaissent dans le tableau et le fichier Excel s’exporte : la génération est terminée.
* Il n’y a pas de limite fixe ; une nouvelle génération remplace le tableau sans s’additionner. Pour de gros volumes, procédez par passes successives en exportant chaque fois.
* Les clés privées sont générées et conservées uniquement en local, rien n’est envoyé par la page ; générez tout de même hors ligne et stockez le fichier exporté sur un appareil déconnecté.
* Un nouveau portefeuille ne contient ni TON ni compte on-chain : transférez d’abord du TON pour envoyer des transactions ou collecter des actifs.

## Questions fréquentes

### Q : Les portefeuilles générés m’appartiennent-ils vraiment ?

**R :** Oui. Les clés privées sont générées localement dans le navigateur ; celui qui détient la clé privée contrôle le portefeuille, et la plateforme ne conserve pas vos clés.

### Q : Peut-on récupérer un fichier exporté perdu ?

**R :** Non. Le fichier exporté est le seul moyen de restaurer ces portefeuilles ; une fois perdu, il est irrécupérable. Sauvegardez-le hors ligne.

### Q : Combien de portefeuilles peut-on générer en une fois ?

**R :** Il n’y a pas de limite de 500 ; le nombre réel dépend du navigateur et de la machine. Commencez par un petit lot : pour plusieurs milliers, faites plusieurs passes et exportez chaque fichier Excel.

### Q : Un nouveau portefeuille a-t-il un solde ?

**R :** Non. Il démarre à 0 TON : il faut d’abord y transférer du TON depuis un autre portefeuille pour envoyer des transactions.

### Q : Les clés privées sont-elles envoyées à un serveur ?

**R :** Non. La génération se fait localement dans le navigateur et les clés privées ne sont pas transmises ; le fichier exporté est toutefois en clair, conservez-le avec soin.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoignez le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [Abonnez-vous à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre purement indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et investir ou trader ces actifs comporte un risque majeur. **Investissez avec prudence.**
