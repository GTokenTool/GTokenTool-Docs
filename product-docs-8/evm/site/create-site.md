---
description: "Créez un site officiel : renseignez le projet, choisissez un modèle, le texte se génère automatiquement, puis publiez après contrôle qualité."
---

# Créer un site officiel

**[Ouvrir l'outil](https://www.gtokentool.com/fr/site/new?chainId=56)** <!-- tool-cta -->

Sur la page [Créer un site officiel](https://www.gtokentool.com/site/new?chainId=56), remplissez le projet à gauche et suivez l’aperçu en direct à droite. Une adresse de contrat renseignée fait lire automatiquement le nom, le symbole et les décimales du token ; le texte est d’abord généré automatiquement, puis, une fois à votre goût et tous les contrôles au vert, vous publiez et obtenez un site autonome sur `{préfixe}.gtokensite.com`.

La publication est actuellement gratuite ; un domaine personnalisé doit être acheté et configuré de votre côté.

## Prérequis

1. Un portefeuille de navigateur : MetaMask ou n’importe quel portefeuille EVM. Le site appartient à l’adresse du portefeuille, et l’enregistrement du brouillon, la publication et la suppression demandent une signature ; un portefeuille en lecture seule ne peut pas signer.
2. Les informations du projet : un nom (6 caractères maximum) et une accroche d’une phrase ; si vous laissez l’accroche vide, un texte est généré à partir des données on-chain.
3. L’adresse du contrat (facultatif) : renseignée, elle fait lire le nom, le symbole et les décimales du token ; sans elle, le site peut être créé, mais les données du token ne s’affichent pas.
4. Un préfixe de domaine : lettres, chiffres et traits d’union uniquement, premier arrivé premier servi ; l’adresse d’accès par défaut est `{préfixe}.gtokensite.com`. Un domaine personnalisé doit être acheté, puis complété par un enregistrement CNAME dans le DNS : hôte `www`, valeur `sites.gtokentool.com`.
5. Un modèle et un thème : 3 modèles (Coral Chain, Cartoon Token, Field Journal), chacun en 3 thèmes ; le logo est facultatif, et à défaut un carré avec l’initiale du projet sert de visuel.

## Étapes

### 1. Connectez le portefeuille

Ouvrez la page de publication et connectez le portefeuille. Une fois l’adresse affichée en haut à droite, le « Portefeuille propriétaire » reprend cette adresse, qui signera ensuite tous les enregistrements et publications.

<figure><img src="../../.gitbook/assets/site-form-2026-12.png" alt=""><figcaption><p>Informations à gauche, aperçu en direct à droite</p></figcaption></figure>

### 2. Renseignez les informations du projet

Renseignez successivement le nom du projet, l’adresse du contrat (facultatif), le réseau, le type de projet et l’accroche, puis le préfixe de domaine — ou cliquez sur « Reprendre le nom du projet » — et téléversez un logo si nécessaire.

### 3. Choisissez le modèle et le thème

Dans « Modèle », cliquez sur un modèle, puis choisissez les couleurs dans « Thème ». La liste de contrôle à droite vérifie au même moment le modèle, le texte, le nom du projet, la conformité et le SEO.

<figure><img src="../../.gitbook/assets/site-templates-2026-12.png" alt=""><figcaption><p>3 modèles et 3 thèmes, changeables d’un clic</p></figcaption></figure>

### 4. Ajustez le texte, le SEO et les contacts

Les blocs « Texte », « SEO » et « Contacts » sont générés automatiquement par défaut et modifiables en les ouvrant ; les contacts peuvent rester vides et s’affichent dans le pied de page du site. Le contrôle de conformité bloque les formulations à risque, comme les promesses de rendement.

### 5. Renseignez le domaine et publiez

Dans « Publication », confirmez le préfixe du sous-domaine ; pour utiliser votre propre domaine, saisissez-le et ajoutez l’enregistrement CNAME chez votre registrar comme indiqué.

Cliquez sur « Publier le site » (ou d’abord sur « Enregistrer le brouillon ») et signez dans le portefeuille. La publication n’est conseillée que lorsque tous les contrôles sont au vert ; l’adresse sera ensuite `{préfixe}.gtokensite.com`.

<figure><img src="../../.gitbook/assets/site-publish-2026-12.png" alt=""><figcaption><p>Sous-domaine, domaine personnalisé et bouton de publication</p></figcaption></figure>

## Résultat et points importants

* L’adresse par défaut est `{préfixe}.gtokensite.com` ; un domaine personnalisé attend que la résolution DNS prenne effet, en général 10 minutes, jusqu’à environ 1 heure pour un domaine fraîchement enregistré.
* Après modification du brouillon, une nouvelle publication met à jour le site en ligne depuis le même projet, sans recréer de site.
* Le site appartient au portefeuille : avec un autre portefeuille, vous ne voyez pas les sites des autres ; la suppression demande également une signature.
* La publication elle-même est gratuite ; le domaine personnalisé et son renouvellement restent à votre charge.
* N’écrivez pas de promesses de rendement ni de garantie en capital dans le texte : le contrôle de conformité les bloque.

## Questions fréquentes

### Q : Faut-il savoir coder une page web ?

**R :** Non. Choisissez un modèle, renseignez le projet, la page se génère automatiquement et le texte reste modifiable.

### Q : D’où viennent les contenus de la page ?

**R :** Le nom, le symbole, l’offre totale et l’adresse du contrat sont lus on-chain : la page ne peut donc pas diverger du contrat.

### Q : Les moteurs de recherche indexent-ils le site ?

**R :** Oui. La page produit du HTML réel avec ses propres métadonnées, et un contrôle SEO est exécuté avant publication.

### Q : Peut-on modifier le site après publication ?

**R :** Oui. Modifiez le brouillon et republiez : le site en ligne est mis à jour depuis le même projet.

### Q : Comment configurer un domaine personnalisé ?

**R :** Achetez le domaine, puis ajoutez un CNAME dans le DNS : hôte `www`, valeur `sites.gtokentool.com`. Le site ne s’ouvrira sur ce domaine qu’une fois la résolution effective.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion proposé sur cette plateforme. Le cours des actifs virtuels est très volatil et investir ou négocier des actifs virtuels comporte des risques considérables. **Investissez avec prudence.**
