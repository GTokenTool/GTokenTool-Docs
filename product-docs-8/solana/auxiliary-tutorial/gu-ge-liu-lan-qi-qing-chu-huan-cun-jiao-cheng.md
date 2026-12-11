---
description: "Supprimez les données d’un seul site dans Chrome pour résoudre les problèmes de cache de GTokenTool ou d’une extension de portefeuille."
---

# Vider le cache de Google Chrome

Si une page reste blanche, affiche une ancienne interface ou si la connexion du portefeuille échoue, commencez par effacer les données du site **sol.gtokentool.com** (ou du site concerné), puis forcez l’actualisation. Inutile de vider tout l’historique du navigateur.

## Prérequis

1. Utiliser Google Chrome (la procédure est similaire sur Edge).
2. Identifier le domaine à nettoyer (par exemple `sol.gtokentool.com`).
3. Sauvegarder au préalable tout formulaire non enregistré ; les données de l’extension de portefeuille ne sont en général pas concernées par la suppression des « données d’un site », mais vérifiez d’abord que le portefeuille est sauvegardé.

## Étapes

### 1. Ouvrir Paramètres → Confidentialité et sécurité

Menu Chrome → **Paramètres** → **Confidentialité et sécurité**.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-27-55.png" alt="" width="238"><figcaption></figcaption></figure>

### 2. Accéder aux paramètres des sites / cookies

Ouvrez **Paramètres des sites** (ou « Cookies et données des sites »).

<figure><img src="../../.gitbook/assets/en-solaux-chrome-settings-sidebar.png" alt="" width="218"><figcaption></figcaption></figure>

### 3. Consulter les autorisations et données par site

Ouvrez la liste « Afficher les autorisations et les données stockées sur votre appareil pour les sites ».

<figure><img src="../../.gitbook/assets/en-solaux-chrome-privacy-and-security.png" alt=""><figcaption></figcaption></figure>

### 4. Rechercher puis supprimer le site concerné

Recherchez `gtokentool` ou le domaine exact → ouvrez le site → **Supprimer les données** / effacer.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-site-settings.png" alt=""><figcaption></figcaption></figure>

### 5. Revenir au site et forcer l’actualisation

Rouvrez GTokenTool, forcez l’actualisation avec `Ctrl+Shift+R` (macOS : `Cmd+Shift+R`), puis reconnectez le portefeuille et réessayez.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-all-sites-gtokentool.png" alt=""><figcaption></figcaption></figure>

## Résultat et points importants

* Vous pouvez aussi passer par l’icône de cadenas dans la barre d’adresse → paramètres du site → effacer les données ; le chemin varie légèrement selon la version de Chrome.
* Si le problème vient de l’extension de portefeuille, ouvrez `chrome://extensions` pour vérifier que Phantom est activée et qu’il s’agit bien de l’extension officielle ; au besoin, réinitialisez seulement l’autorisation de ce site, sans « réinitialiser le portefeuille » à la légère.

## Questions fréquentes

### Q: Vider le cache fait-il perdre la phrase de récupération ?

**A:** Effacer les cookies et le stockage local d’un site ne supprime généralement pas le portefeuille contenu dans l’extension Phantom ; la phrase de récupération reste celle de votre sauvegarde hors ligne. Si vous avez utilisé la synchronisation du navigateur, évaluez séparément le risque lié à cette synchronisation.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
