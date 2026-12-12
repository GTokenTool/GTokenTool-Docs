---
description: "Créez des adresses en lot avec un portefeuille de financement, puis achetez le token séquentiellement ; l’option « revendre vers le portefeuille principal » est activée par défaut."
---

# Achat depuis de nouvelles adresses sur Pump (↑Makers)

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/pump/pumpMakerBuyers)** <!-- tool-cta -->

« Achat depuis de nouvelles adresses » crée en lot de nouvelles adresses Solana, puis un même portefeuille de financement approvisionne chacune d’elles et achète le token. Les achats s’exécutent portefeuille par portefeuille, en séquence. Avec « Revendre vers le portefeuille principal après l’achat » activée par défaut, les tokens achetés reviennent automatiquement au portefeuille principal : l’opération augmente l’activité de trading et le nombre d’achats depuis des adresses distinctes, mais pas le nombre d’adresses détentrices. Les frais affichés en bas de page sont de **0.001 SOL** ; le guide de la même page indique par ailleurs **0.001 SOL de frais de service par nouveau portefeuille**.

## Prérequis

1. Un ordinateur ou un téléphone, avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. La clé privée du portefeuille de financement (à saisir uniquement dans « 02 Portefeuille » de la page officielle ; ne la transmettez à personne et ne la collez pas dans un chat).
3. L’adresse de contrat du token à acheter.
4. Le portefeuille de financement doit couvrir : le tampon d’approvisionnement de chaque nouvelle adresse, les montants d’achat, le pourboire, les frais de service et les frais de réseau ; avec la collecte activée, il faut aussi le loyer des ATA.
5. **Frais** : le bas du formulaire indique « Frais 0.001 SOL » ; le guide indique « 0.001 SOL de frais de service par nouveau portefeuille ». Paliers de pourboire (bribe) : **par défaut 0.0001** / **rapide 0.0003** / **ultra-rapide 0.0008** SOL, également personnalisables.

## Étapes

### 1. Ouvrir la page d’achat depuis de nouvelles adresses

Ouvrez : [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

Le titre de la page est « Achat depuis de nouvelles adresses ». Vérifiez **Solana Mainnet** dans la barre supérieure ; sans connexion, **Connect** est visible. Par défaut, « Revendre vers le portefeuille principal après l’achat » est activée.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1Ccixdw5hMX4orVoRS6E/pump-makers-01-full.png" alt="Page Achat depuis de nouvelles adresses, non connectée (collecte activée)"><figcaption><p>Page avant connexion : token à acheter, portefeuille de financement, paramètres d’achat et d’exécution ; « Revendre vers le portefeuille principal après l’achat » est activée par défaut</p></figcaption></figure>

### 2. Choisir le token et le DEX

Dans « 01 Token à acheter », renseignez le token en suivant l’indication « Sélectionnez ou saisissez l’adresse du token ». Le DEX sélectionné par défaut est **Pump** (cette liste n’est pas modifiée dans ce tutoriel).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/Xg3KnKFY9ZJkZZjoIzR3/pump-makers-02-token-dex.png" alt="Formulaire vide du token et du DEX"><figcaption><p>Sélectionner ou saisir l’adresse du token à acheter ; le DEX affiche Pump</p></figcaption></figure>

### 3. Saisir la clé privée du portefeuille de financement

Dans « 02 Portefeuille », saisissez la clé privée du portefeuille de financement dans le champ « Clé privée », selon l’indication « Saisissez la clé privée ». Vous pouvez cliquer sur « Actualiser le solde » pour vérifier l’adresse, le solde SOL et le solde de TOKEN (l’état vide affiche --).

{% hint style="warning" %}
Ne saisissez votre clé privée que sur la page officielle, ne la transmettez à personne et ne la collez pas dans un chat. Après la saisie, actualisez d’abord le solde avant de continuer.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/RW0jSBOJIGEu82kclPK5/pump-makers-03-payer-empty.png" alt="Champ de clé privée du portefeuille de financement vide"><figcaption><p>Saisir le portefeuille de financement dans « Clé privée » ; tant qu’il est vide, l’adresse et les soldes affichent --</p></figcaption></figure>

### 4. Configurer les paramètres d’achat et le pourboire

Dans « 03 Paramètres d’achat », définissez :

* Nombre d’adresses d’achat : préréglages **4 / 40 / 100 / 500 / 1000** ou nombre personnalisé.
* « Montant d’achat · aléatoire » : désactivé, saisissez un « Montant d’achat » unique (exemple par défaut du site : 0.00001 SOL).
* « Revendre vers le portefeuille principal après l’achat » : **activée** dans ce tutoriel. L’explication indique que les tokens achetés reviennent automatiquement au portefeuille principal, ce qui augmente l’activité de trading et le nombre d’achats depuis des adresses distinctes, sans augmenter le nombre d’adresses détentrices. Pour conserver les tokens sur les nouvelles adresses et augmenter ce nombre, voir le guide Achat depuis de nouvelles adresses sur Pump (↑Holders) (même outil, option désactivée).
* Pourboire (bribe) : **par défaut 0.0001** / **rapide 0.0003** / **ultra-rapide 0.0008**, ou une valeur personnalisée.

### 5. Vérifier les frais et démarrer

Dans « 04 Paramètres d’exécution », le bouton non cliqué est « Démarrer ». L’explication sous le bouton indique (texte d’origine) : le premier clic génère de nouveaux portefeuilles et télécharge un tableau, le second confirme et lance les transactions. La ligne de frais affiche **0.001 SOL**. Cette page n’a pas de bouton « Générer des portefeuilles » distinct : l’équivalent, c’est le bouton « Démarrer » non cliqué.

Le guide de la même page ajoute : 0.001 SOL de frais de service par nouveau portefeuille ; le contrôle de solde préalable correspond à « quantité × (tampon d’approvisionnement de 0.009 ou 0.006 + montant d’achat + pourboire + frais de service + 0.000005) », plus le loyer des ATA si la collecte est activée.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/XrN2pcl9Ea4glDyIeKJi/pump-makers-04-params.png" alt="Paramètres d’achat, bouton Démarrer et frais"><figcaption><p>Définir le nombre d’adresses, le montant, l’option de collecte et le pourboire ; vérifier l’explication à côté de « Démarrer » et les frais de 0.001 SOL</p></figcaption></figure>

## Résultat et points importants

* Les achats s’exécutent **séquentiellement**, portefeuille par portefeuille, et non groupés dans un même bloc.
* Avec la collecte activée par défaut, les tokens reviennent au portefeuille de financement et le nombre d’adresses détentrices n’augmente pas avec cet outil.
* Le premier clic sur « Démarrer » génère les portefeuilles et télécharge un tableau ; le second confirme et lance les transactions. Conservez soigneusement le fichier téléchargé ; ce tutoriel ne montre ni clé générée ni résultat envoyé.
* La FAQ de la page indique qu’aucun fichier de clés privées n’est exporté, tandis que l’explication près du bouton indique qu’un tableau est téléchargé au premier clic. Conservez vous-même les fichiers téléchargés localement.

## Questions fréquentes

### Q : Quelle différence entre activer et désactiver « Revendre vers le portefeuille principal après l’achat » ?

**R :** Activée (valeur par défaut de cette page) : les tokens reviennent automatiquement au portefeuille principal, ce qui augmente surtout l’activité et le nombre d’achats depuis des adresses distinctes. Désactivée : les tokens restent sur les nouvelles adresses, ce qui augmente le nombre d’adresses détentrices, et le système réserve un peu de SOL. Les étapes avec l’option désactivée figurent dans le guide Holders.

### Q : Quel est le montant des frais de service ?

**R :** Le bas du formulaire indique 0.001 SOL de frais ; le guide parle de 0.001 SOL de frais de service par nouveau portefeuille. Vérifiez que le solde du portefeuille de financement passe le contrôle préalable de la page.

### Q : Pourquoi n’y a-t-il pas de bouton « Générer des portefeuilles » ?

**R :** La version en ligne ne comporte pas de contrôle « Générer des portefeuilles » distinct. L’explication près du bouton « Démarrer » indique : le premier clic génère de nouveaux portefeuilles et télécharge un tableau, le second confirme et lance les transactions.

### Q : Les clés privées des nouveaux portefeuilles sont-elles exportées ?

**R :** La FAQ de la page indique que non : les nouveaux portefeuilles sont générés à la volée dans la page et le journal n’affiche que les adresses et les hash, sans export de fichier de clés privées. L’explication près du bouton indique toutefois qu’un tableau est téléchargé au premier clic. Conservez vous-même tout fichier téléchargé.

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
