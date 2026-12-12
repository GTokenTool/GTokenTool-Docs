---
description: "Générez en une fois plusieurs portefeuilles EVM inédits (adresse + clé privée) directement dans votre navigateur, à copier ou à télécharger en CSV."
---

# Générer des portefeuilles par lots

**[Ouvrir l'outil](https://www.gtokentool.com/fr/wallet/generate?chainId=56)** <!-- tool-cta -->

La génération par lots vous livre d’un coup une série d’adresses neuves, chacune avec sa propre clé privée et son adresse. Vous pouvez tout copier en une fois, ou télécharger un tableau à exploiter plus tard. Tout se passe dans votre navigateur : aucun portefeuille à connecter, aucune transaction on-chain, aucun frais. En contrepartie, les clés privées ne sont générées que sur cet appareil et la page ne propose aucune option de chiffrement : exportez-les et sauvegardez-les immédiatement.

## Prérequis

1. La page de l’outil portefeuille : [https://www.gtokentool.com/wallet/generate?chainId=56](https://www.gtokentool.com/wallet/generate?chainId=56).
2. Décidez du nombre à générer : seuls les entiers supérieurs ou égaux à 1 sont acceptés, sans plafond. Un nombre trop élevé allonge beaucoup le tableau : mieux vaut procéder par lots.
3. Prévoyez un emplacement de sauvegarde hors ligne : un dossier local ou un gestionnaire de mots de passe. N’envoyez jamais de clé privée par messagerie.
4. Ce sont des portefeuilles chauds flambant neufs : n’y placez que les fonds nécessaires sur le moment. La génération est gratuite ; seul l’envoi de tokens vers ces adresses coûte du gas.

## Étapes

### 1. Indiquez le nombre de portefeuilles

Ouvrez la page et renseignez le nombre dans le champ « Nombre à générer » de la carte « Génération de portefeuilles par lots ». Seuls les entiers sont acceptés, avec un minimum de 1. Un champ vide ou la valeur 0 déclenche un message en rouge et le bouton « Générer » reste bloqué.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-form.png" alt=""><figcaption><p>Saisie du nombre : avant la génération, « Tout copier » et « Télécharger le tableau des clés » sont grisés</p></figcaption></figure>

### 2. Lancez la génération et récupérez adresses et clés

Cliquez sur « Générer » : le navigateur crée le nombre demandé de portefeuilles en local. Chaque ligne affiche l’adresse et la clé privée, avec « Copier la clé privée » sur la droite. Les clés ne passent par aucun serveur : la vitesse dépend uniquement de cet appareil.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-result.png" alt=""><figcaption><p>Résultat : un portefeuille par ligne, l’adresse en haut et la clé privée en bas (clés masquées sur la capture)</p></figcaption></figure>

### 3. Exportez et sauvegardez

Exportez aussitôt après la génération, de deux manières :

* **Tout copier** : copie tous les portefeuilles dans le presse-papiers, ligne par ligne, au format « clé privée,adresse ».
* **Télécharger le tableau des clés** : télécharge `wallets-N.csv`, dont l’en-tête est « clé privée,adresse » ; un double-clic dans Excel ou WPS affiche deux colonnes.

Une notification confirme la copie ou le téléchargement. Le résultat n’existe que dans la page en cours : un rafraîchissement ou une fermeture vide la liste. Exportez avant de passer à autre chose.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-toast.png" alt=""><figcaption><p>Notification affichée après « Tout copier »</p></figcaption></figure>

Un rappel de sécurité figure aussi en bas de page : les clés privées sont générées localement et ne sont jamais envoyées, mais les stocker sur cet appareil revient à les stocker sur cet appareil.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-security.png" alt=""><figcaption><p>Rappel de sécurité en bas de page</p></figcaption></figure>

## Résultat et points importants

* Les clés privées sont produites au moment de la génération et la plateforme ne les conserve pas. Un rafraîchissement ou une fermeture efface la liste sans retour possible : l’export doit être immédiat.
* Aucun mot de passe ni chiffrement : le texte copié et le CSV téléchargé sont en clair. Ne les placez pas dans un dossier synchronisé et ne les envoyez pas par messagerie.
* Pas de connexion de portefeuille, pas de frais, aucune transaction on-chain. Seul l’envoi de tokens vers ces adresses nécessite du gas.
* Ce sont des portefeuilles EVM ordinaires : une même clé privée fonctionne sur toutes les chaînes EVM (BNB Chain, Ethereum, Base, Arbitrum, etc.) et s’importe directement dans MetaMask.
* Le nombre est libre, mais générer trop d’un coup allonge le tableau. Mieux vaut avancer par lots.
* Si ces adresses doivent recevoir des tokens ou servir à un bot, faites d’abord un petit test pour vérifier l’import de la clé et la sauvegarde avant de passer à des montants plus élevés.

## Questions fréquentes

### Q : La génération de portefeuilles est-elle payante ?

**R :** Non. Elle se déroule dans le navigateur, sans transaction on-chain ni frais de service.

### Q : Les clés privées sont-elles envoyées à un serveur ?

**R :** Non. Elles sont générées et affichées uniquement sur votre machine, et le fichier d’export est enregistré directement sur votre appareil par le navigateur.

### Q : Les portefeuilles sont-ils conservés après un rafraîchissement ?

**R :** Non. Le résultat ne vit que dans la page en cours : un rafraîchissement ou une fermeture de l’onglet le supprime. Utilisez donc « Tout copier » ou « Télécharger le tableau des clés » sans attendre.

### Q : Ces portefeuilles peuvent-ils être importés dans MetaMask ?

**R :** Oui. Ce sont des portefeuilles EVM ordinaires : il suffit d’importer la clé privée, sans aucune différence avec un portefeuille créé à la main.

### Q : Quelles chaînes sont prises en charge ?

**R :** Une même clé privée fonctionne sur toutes les chaînes EVM : BNB Chain, Ethereum, Base, Arbitrum, Polygon, etc. Inutile de générer un portefeuille par chaîne.

### Q : Combien de portefeuilles peut-on générer d’un coup ?

**R :** Le champ n’impose qu’un minimum de 1, sans limite haute. En pratique, plus le tableau est long, plus la vérification est pénible : visez quelques dizaines à quelques centaines par lot, exportez, puis relancez.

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
