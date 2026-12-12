---
description: "Renoncez aux autorités de mint, de gel et de mise à jour des métadonnées d’un token Solana. L’opération est irréversible."
---

# Gestion des autorités Solana (mint, freeze, renonciation)

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/Token/management/actions/permission)** <!-- tool-cta -->

Ce guide explique comment renoncer, via GTokenTool, aux trois autorités d’un token Solana : mint, gel et mise à jour des métadonnées. Après renonciation, ces paramètres sont figés et l’équipe du projet ne peut plus les modifier : c’est une étape que beaucoup de projets franchissent avant l’ouverture des échanges ou pour gagner la confiance de leur communauté.

* **Renoncer à l’autorité de mint** : l’offre totale est verrouillée, plus aucune émission supplémentaire n’est possible.
* **Renoncer à l’autorité de gel** : plus aucun token détenu par un portefeuille ne peut être gelé.
* **Renoncer à l’autorité de mise à jour** : les informations du token (nom, icône, etc.) sont verrouillées et ne peuvent plus être modifiées.

{% hint style="success" %}
Un token émis sur GTokenTool avec un logo importé possède ces trois autorités ; un token émis sur une autre plateforme peut n’en avoir que deux, voire une seule. Quelle que soit la plateforme de création, GTokenTool permet d’y renoncer.
{% endhint %}

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## Prérequis

1. Un portefeuille Solana qui détient l’autorité concernée du token. Seul le portefeuille qui la détient actuellement peut signer la renonciation.
2. Assez de SOL dans le portefeuille pour payer les frais (la page indique 0.05 SOL de frais de service).
3. L’adresse du token concerné.

## Étapes

### 1. Ouvrir la page « Renoncer aux autorités » et connecter le portefeuille

Ouvrez la page de gestion des autorités : [https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)

Connectez le portefeuille, puis sélectionnez le nœud **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltokb-auth-connect.png" alt=""><figcaption><p>Connecter le portefeuille et choisir le mainnet</p></figcaption></figure>

### 2. Saisir l’adresse du token et charger les données

Saisissez l’adresse dans « Adresse du token » et lancez le chargement. La page affiche les informations du token (nom, standard, offre totale) ; la zone « Contrôle des autorités » liste les trois options : renoncer à l’autorité de gel, renoncer à l’autorité de mint et renoncer à l’autorité de mise à jour.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-loaded.png" alt=""><figcaption><p>Saisir les informations du token et charger</p></figcaption></figure>

### 3. Déterminer si vous détenez l’autorité

Si une autorité apparaît sous forme d’interrupteur actionnable, le portefeuille connecté la détient et vous pouvez y renoncer.

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>Rendu d’une autorité non abandonnée</p></figcaption></figure>

Si une autorité affiche « Déjà abandonnée », le portefeuille connecté ne la détient pas et aucune action n’est possible. Vous ne pouvez agir que sur les autorités que vous détenez.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-revoked.png" alt=""><figcaption><p>Rendu d’une autorité déjà abandonnée</p></figcaption></figure>

### 4. Choisir l’autorité à abandonner et confirmer

Activez l’interrupteur de l’autorité à abandonner, puis cliquez sur le bouton de confirmation (actuellement « Confirmer et signer ») : le portefeuille affiche la transaction. Après confirmation dans le portefeuille, la page signale que l’opération a réussi.

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>Confirmation dans le portefeuille</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>Message de réussite</p></figcaption></figure>

{% hint style="warning" %}
Au moins un interrupteur doit être activé pour que le bouton de confirmation soit cliquable.
{% endhint %}

## Résultat et points importants

* Une fois la page confirmée, rechargez le token : l’autorité concernée affiche « Déjà abandonnée ».
* L’abandon d’une autorité est définitif et ne peut pas être annulé. Vérifiez votre sélection avant de confirmer.
* L’abandon des autorités n’empêche pas le token d’être échangé ni transféré normalement.

## Questions fréquentes

### Q : Peut-on récupérer une autorité après y avoir renoncé ?

**R :** Non. Une fois abandonnée, l’opération est définitive et irréversible.

### Q : Pourquoi renoncer aux autorités ?

**R :** Cela renforce la transparence du projet et la confiance de la communauté.

### Q : À quelles autorités renoncer en priorité ?

**R :** Généralement aux autorités Mint (émission supplémentaire) et Freeze (gel), qui garantissent la sécurité de l’offre et des comptes des détenteurs.

### Q : L’abandon des autorités affecte-t-il les échanges du token ?

**R :** Non, les échanges et transferts normaux du token ne sont pas affectés.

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
