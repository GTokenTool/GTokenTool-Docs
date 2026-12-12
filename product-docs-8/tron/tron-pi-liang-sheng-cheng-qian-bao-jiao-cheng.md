# Générer des portefeuilles Tron par lots

**[Ouvrir l'outil](https://tron.gtokentool.com/wallet)** <!-- tool-cta -->

L’outil de génération par lots de GTokenTool crée en une fois plusieurs adresses et clés privées Tron : indiquez la quantité, cliquez sur « Générer », les paires de clés sont créées localement dans le navigateur, et le tableau affiche adresses et clés privées, exportables en XLSX. Pratique pour préparer des portefeuilles secondaires avant un envoi par lots ou une collecte groupée.

Le nombre de portefeuilles par génération n’est pas limité ; plus la quantité est élevée, plus la génération prend du temps. Un nouveau portefeuille démarre avec **0 TRX et 0 énergie** : il faut d’abord y transférer des TRX pour pouvoir émettre des transactions.

## Prérequis

1. Coupez de préférence votre connexion réseau avant de générer les portefeuilles, pour limiter l’exposition des clés privées dans un environnement connecté.
2. Décidez du nombre à générer : pas de plafond par lot ; plus le nombre est élevé, plus la génération est longue. Si la page ralentit, procédez par lots.
3. Prévoyez un support de stockage hors ligne (clé USB, ordinateur déconnecté…), car le fichier exporté est en clair.
4. Gardez en tête que le fichier exporté équivaut au contrôle des portefeuilles : quiconque l’obtient peut disposer des actifs de ces adresses.

## Étapes

### 1. Ouvrir la page de génération par lots

Ouvrez la page : [https://tron.gtokentool.com/wallet](https://tron.gtokentool.com/wallet)

Aucun portefeuille à connecter : il suffit d’indiquer une quantité pour générer.

<figure><img src="../.gitbook/assets/en-tron2-wallet-page.png" alt="Générer des portefeuilles par lots"><figcaption><p>Génération de portefeuilles par lots</p></figcaption></figure>

### 2. Saisir la quantité

Dans « Nombre de portefeuilles à générer », indiquez la quantité voulue ; il n’y a pas de plafond par lot.

### 3. Cliquer sur Générer

Cliquez sur « Générer » : les paires de clés sont produites dans la page à partir de nombres aléatoires locaux, par le même chemin secp256k1 que TronWeb, sans aucun envoi vers un serveur. Pendant l’opération, « Génération… x / total » et une barre de progression s’affichent ; pour de gros volumes, vous pouvez cliquer sur « Arrêter » à tout moment, les portefeuilles déjà générés sont conservés. À la fin, le tableau liste l’adresse et la clé privée de chaque portefeuille.

<figure><img src="../.gitbook/assets/en-tron2-wallet-result.png" alt="Résultat de la génération"><figcaption><p>Résultat de la génération (les clés privées sont masquées sur la capture)</p></figcaption></figure>

### 4. Exporter ou copier

* **Télécharger** : cliquez sur « Télécharger » pour exporter l’ensemble du résultat en XLSX, avec deux colonnes, adresse et clé privée.
* **Copier une adresse** : cliquez sur la cellule d’adresse d’une ligne pour ne copier que cette adresse.

### 5. Conserver hors ligne

Le contenu exporté est en clair : traitez-le comme des espèces. Conservez-le sur un appareil hors ligne, ne l’envoyez jamais par messagerie ni sur un cloud, et n’importez dans l’outil que les portefeuilles dont vous avez besoin immédiatement.

{% hint style="warning" %}
Le serveur ne conserve aucune information sur ces portefeuilles. Un fichier exporté perdu ou divulgué ne peut être ni récupéré ni annulé : sauvegardez-le impérativement avant toute utilisation.
{% endhint %}

## Résultat et points importants

* Les adresses et les clés privées sont générées dans votre navigateur ; la plateforme ne reçoit jamais les clés privées.
* Le fichier XLSX exporté est en clair et contient deux colonnes, adresse et clé privée ; le fichier équivaut aux actifs de ces adresses.
* Un nouveau portefeuille démarre à 0 TRX et 0 énergie : transférez d’abord des TRX pour pouvoir envoyer des transactions ou payer les frais de service.
* Aucun plafond par lot ; plus la quantité est élevée, plus la génération est lente et gourmande en mémoire. Si la page ralentit, procédez par lots.
* La progression s’affiche pendant la génération et vous pouvez l’arrêter à tout moment ; les portefeuilles déjà générés sont conservés et restent exportables.
* Coupez de préférence le réseau pendant la génération et sauvegardez le résultat hors ligne dès qu’elle est terminée.

## Questions fréquentes

### Q : Les portefeuilles générés m’appartiennent-ils vraiment ?

**R :** Oui. Les paires de clés sont créées dans votre navigateur et ne sont jamais transmises ; quiconque obtient le fichier exporté contrôle les actifs de ces adresses.

### Q : Peut-on récupérer un fichier exporté perdu ?

**R :** Non. Le serveur ne conserve aucune information sur ces portefeuilles : un fichier perdu équivaut à un portefeuille perdu.

### Q : Les nouveaux portefeuilles ont-ils un solde ?

**R :** Non. Un portefeuille fraîchement généré affiche 0 TRX et 0 énergie : il faut d’abord y transférer des TRX pour lancer un virement.

### Q : Combien de portefeuilles peut-on générer en une fois ?

**R :** Le nombre n’est pas plafonné. Plus la quantité est élevée, plus la génération est lente et gourmande en mémoire ; si la page ralentit, procédez par lots.

### Q : Les clés privées sont-elles envoyées à un serveur ?

**R :** Non. Les paires de clés sont générées localement dans la page ; le serveur de la plateforme n’intervient pas et ne conserve pas les clés privées.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
