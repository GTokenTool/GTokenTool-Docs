---
description: "Envoyez d’abord le logo sur Four.meme ou un autre hébergement public, récupérez le lien static, puis collez-le dans l’Espace Four de GTokenTool."
---

# FOURMEME : ajouter un logo

**[Ouvrir l'outil](https://www.gtokentool.com/fr/bundle)** <!-- tool-cta -->

L’Espace Four de GTokenTool ne stocke pas les images. Le logo doit d’abord être envoyé sur Four.meme (ou un autre hébergement d’images accessible publiquement), pour obtenir un lien du type `https://static.four.meme/...`, à coller ensuite dans le champ Logo URL de l’Espace Four.

## Prérequis

1. Une image de logo : JPG / PNG / GIF / SVG, de préférence moins de 1 MB.
2. Un navigateur capable d’ouvrir la page de création de Four.meme.
3. Un portefeuille BSC ([tutoriel d’installation de MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
4. L’Espace Four de GTokenTool : [https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle).

## Étapes

### 1. Envoyer l’image sur Four.meme et copier le lien static

Ouvrez la page de création de Four.meme et envoyez votre logo, puis appuyez sur F12 pour ouvrir les outils de développement du navigateur, passez à l’onglet Network (Réseau), filtrez sur `static.four.meme` et copiez l’adresse de l’image renvoyée après l’envoi.

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>Après l’envoi de l’image sur Four.meme, retrouver le lien static.four.meme dans l’onglet Network</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>Copier le lien de l’image</p></figcaption></figure>

La page de Four.meme peut évoluer ; l’essentiel est d’obtenir un lien d’image qui s’ouvre directement dans une fenêtre de navigation privée.

### 2. Coller le lien dans l’Espace Four et poursuivre la création

Ouvrez l’[Espace Four](https://www.gtokentool.com/bundle) et, dans « Informations du token → URL du logo », collez le lien dans le champ « Coller le lien de l’image ».

Une fois l’aperçu affiché correctement à gauche, renseignez le nom, le symbole et la description du token, puis suivez le [guide FOUR : créer un token et acheter en groupe](four-create-and-buy.md) pour terminer la création.

<figure><img src="../.gitbook/assets/en-bz-bundle-logo-url.png" alt=""><figcaption><p>Coller le lien d’image static.four.meme dans le champ Logo URL de l’Espace Four</p></figcaption></figure>

## Résultat et points importants

* L’image est hébergée sur Four.meme ou sur l’hébergeur que vous avez choisi, pas par GTokenTool ; GTokenTool ne fait que reprendre le lien dans les paramètres de création.
* Le lien doit être une adresse `https://` accessible publiquement ; les liens `blob:`, les chemins de fichiers locaux ou les liens nécessitant une connexion ne fonctionnent pas.
* Les liens `static.four.meme` sont les plus fiables ; avec un autre hébergeur, vérifiez d’abord que l’image s’ouvre directement en navigation privée.
* L’image ne doit pas dépasser 1 MB ; formats acceptés : JPG / PNG / GIF / SVG.
* Vérifiez une dernière fois l’aperçu avant l’envoi ; la modification du logo après création peut être limitée par les règles de Four.meme.

## Questions fréquentes

### Q : Où envoyer le logo ?

**R :** Sur la page de création de Four.meme, en suivant l’étape 1 de cette page pour obtenir un lien `static.four.meme` ; vous pouvez aussi utiliser un autre hébergement public, tant que le lien de l’image s’ouvre directement.

### Q : Quel format de lien faut-il ?

**R :** `https://static.four.meme/...` est recommandé ; tout autre lien d’image en `https://` convient également, à condition qu’il soit accessible publiquement.

### Q : L’aperçu ne s’affiche pas après avoir collé le lien ?

**R :** Vérifiez d’abord que le lien s’ouvre directement en navigation privée et qu’il ne s’agit pas d’un `blob:` ou d’un chemin local ; s’il ne s’ouvre pas, renvoyez l’image et copiez à nouveau le lien.

### Q : Quelle taille d’image choisir ?

**R :** Moins de 1 MB de préférence ; une image carrée rend le mieux. Formats acceptés : JPG / PNG / GIF / SVG.

### Q : Peut-on changer le logo après la création ?

**R :** Cela dépend des règles de Four.meme et de la possibilité, pour le contrat du token, de mettre à jour ses métadonnées. Vérifiez l’aperçu avant l’envoi pour éviter toute modification après création.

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
