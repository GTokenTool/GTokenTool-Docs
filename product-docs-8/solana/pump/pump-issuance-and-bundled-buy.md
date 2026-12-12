---
description: "Créez un token sur Pump.fun et regroupez le premier achat du portefeuille créateur et les achats des portefeuilles importés dans un même Jito Bundle."
---

# Lancement d’un token PUMP et achat groupé (bundled buy)

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/pump/bundle)** <!-- tool-cta -->

Une fois « Pump : lancement et achat » ouvert, vous pouvez renseigner les informations du token et importer un logo, puis réaliser dans un même Jito Bundle : la création du token pump.fun, le premier achat du portefeuille créateur et, en option, les achats de plusieurs portefeuilles importés. Le bundle s’exécute de façon atomique : tout réussit ou tout échoue. Sans portefeuille connecté, le bouton d’action en bas de page affiche **Connect** ; une fois connecté apparaissent « Créer maintenant » et les paliers de pourboire (bribe).

## Tutoriel vidéo

{% embed url="https://youtu.be/RXyiSEgt90o" %}

## Prérequis

1. Un portefeuille Solana ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)). Vérifiez que le réseau dans la barre supérieure est bien **Solana Mainnet**.
2. Assez de SOL dans le portefeuille créateur pour : le premier achat (« Quantité d’achat » du portefeuille créateur), les frais de service de la plateforme, le pourboire Jito (défini après connexion), les frais de réseau et, en option, « Générer le contrat du token à l’avance » (0.08 SOL).
3. Le nom, le symbole, la description et le logo du token (256×256 conseillé, png / jpg / jpeg / gif).
4. Si vous activez « Importer des comptes secondaires pour acheter en priorité », préparez aussi les portefeuilles à importer et le montant d’achat de chacun ; ne collez jamais de clé privée dans un chat ou une documentation.
5. **Frais (selon l’affichage actuel de la page)** : la zone d’émission indique **0.02 SOL** par adresse, les frais de service étant payés par le portefeuille créateur. Le guide de la même page mentionne aussi : VIP à 0.001 ; passage à un forfait unique de 0.1 SOL si « Lancer et acheter après migration » est activé. Le guide indique une « limite d’adresses par opération » de 16 adresses importées pour Pump et 12 pour Letsbonk, alors que la zone d’émission du formulaire affiche « 12 adresses maximum » : en cas d’écart, l’affichage réel de la page au moment de votre opération fait foi.

## Étapes

### 1. Ouvrir la page Pump : lancement et achat

Ouvrez : [https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

Le titre de la page est « Pump : lancement et achat ». Cliquez sur **Connect** en haut à droite pour connecter le portefeuille et vérifiez que le réseau est **Solana Mainnet**. Le sélecteur de langue affiche « Chinois ».

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-01-full-unconnected.png" alt="Page Pump : lancement et achat, non connectée"><figcaption><p>Page avant connexion : informations du token, icône, options, paramètres d’achat des autres portefeuilles, contrat du token et zone d’émission ; le bouton d’émission affiche Connect</p></figcaption></figure>

### 2. Renseigner les informations du token et choisir la devise de levée

Dans « Informations du token », renseignez :

* **Nom complet du token**
* **Symbole du token**
* **Quantité d’achat (SOL)** : il s’agit du montant du premier achat du portefeuille créateur lors de la transaction de lancement. La page précise que tous les tokens émis sur pump sont ajoutés à la liquidité, que vous pouvez acheter une petite partie en priorité, et que le portefeuille créateur doit disposer du solde correspondant.
* **Description**
* **Devise de levée** : SOL ou USDC

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-02-token-fields.png" alt="Champs d’information du token"><figcaption><p>Renseigner le nom complet, le symbole, la quantité d’achat et choisir la devise de levée SOL ou USDC</p></figcaption></figure>

### 3. Importer l’icône du token

Dans « Icône du token », glissez-déposez ou cliquez pour importer le logo. Taille conseillée : 256×256 pixels ; formats png, jpg, jpeg et gif. Si l’import échoue, essayez de changer de réseau.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-03-logo-upload.png" alt="Zone d’import de l’icône, état vide"><figcaption><p>Zone d’import de l’icône : glisser-déposer ou cliquer, 256×256 recommandé</p></figcaption></figure>

### 4. Activer les options selon vos besoins

Dans « Options », les interrupteurs suivants sont disponibles (désactivés par défaut) :

* **Ajouter des liens (facultatif)**
* **Mode chaos**
* **Récompenses pour les détenteurs**
* **Lancer et acheter après migration**

Pour une première utilisation, laissez les trois dernières désactivées et familiarisez-vous avec les frais et les exigences de premier achat avant de les activer. Une fois « Ajouter des liens » activé, vous pouvez renseigner le site officiel, Telegram, Twitter et les autres champs.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-04-options.png" alt="Options, tous les interrupteurs désactivés"><figcaption><p>Options : ajouter des liens, mode chaos, récompenses pour les détenteurs, lancer et acheter après migration</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-07-contacts-empty.png" alt="Champs vides après ouverture de « Ajouter des liens »"><figcaption><p>Après activation d’« Ajouter des liens » : site officiel, Telegram et Twitter (facultatifs)</p></figcaption></figure>

### 5. (Facultatif) Importer des comptes secondaires pour acheter en priorité

Dans « Paramètres d’achat des autres portefeuilles », activez « Importer des comptes secondaires pour acheter en priorité », puis ajoutez les portefeuilles et leur montant d’achat en suivant les indications de la page. Les frais de service sont payés par le portefeuille créateur.

{% hint style="warning" %}
Les clés privées importées servent uniquement à signer localement dans le navigateur. Ne transmettez jamais une clé privée à quiconque et ne l’exposez pas dans une capture de tutoriel ou un chat. Le montant d’achat de chaque portefeuille importé ne doit pas vider son solde : gardez de la marge pour les frais de réseau.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-05-import-wallets-off.png" alt="Interrupteur d’import de comptes secondaires désactivé"><figcaption><p>Zone de paramètres quand « Importer des comptes secondaires pour acheter en priorité » est désactivée ; activez-la si besoin et importez en suivant la page</p></figcaption></figure>

### 6. Vérifier les frais et l’option de contrat, puis créer après connexion

Dans « Contrat du token », l’option « Générer le contrat du token à l’avance (0.08 SOL) » est disponible. La zone d’émission indique : 12 adresses maximum, tous les frais de service étant payés par le portefeuille créateur, à raison de 0.02 SOL par adresse.

Sans connexion, le bouton d’émission affiche **Connect**. Une fois le portefeuille connecté, choisissez le palier de pourboire (bribe) selon la section « Comment faire » (exemples du guide : 0.0001 / 0.0003 / 0.0008 ou une valeur personnalisée), vérifiez toute la configuration, cliquez sur « Créer maintenant » et confirmez la signature dans le portefeuille. La fenêtre de résultat affiche l’adresse du contrat et d’autres informations (ce tutoriel ne montre pas de capture de résultat signé).

La limite d’adresses du guide de la même page peut différer du « 12 adresses maximum » du formulaire : fiez-vous au texte réellement affiché avant l’envoi.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-06-tip-and-fee.png" alt="Frais de la zone d’émission et guide de la page"><figcaption><p>Frais indiqués dans la zone d’émission et limites d’adresses et frais de service du guide « Comment acheter en groupé (bundled buy) sur pump.fun » de la même page</p></figcaption></figure>

## Résultat et points importants

* La création et les achats sont envoyés dans un seul Jito Bundle : tout réussit ou tout échoue. Le guide précise que, si le bundle n’est pas inclus on-chain, la création, les achats, les frais de service et le pourboire ne sont pas facturés.
* Conservez l’adresse du contrat affichée dans le résultat : vous pouvez la vérifier sur Solscan ou Pump.fun.
* Des métadonnées abandonnées ou figées (nom, symbole, etc.) sont très difficiles à modifier après la création : relisez-les avant l’envoi.
* « Mode chaos », « Récompenses pour les détenteurs » et « Lancer et acheter après migration » modifient les frais et les exigences de premier achat : lisez les explications de la page avant de les activer.

## Questions fréquentes

### Q : Les autres portefeuilles achètent-ils en même temps ?

**R :** Oui. La création du token, le premier achat du portefeuille créateur, les frais de service et le pourboire sont envoyés dans le même bundle ; les ordres d’achat des portefeuilles importés suivent dans un groupe juste après. La page indique que le bundle est soumis simultanément à plusieurs Jito block engines.

### Q : Combien d’adresses peut-on inclure dans un lancement ?

**R :** La zone d’émission du formulaire indique « 12 adresses maximum ». Le guide de la même page parle de 16 adresses importées maximum pour Pump et de 12 pour Letsbonk. Fiez-vous à l’affichage de la page au moment de l’opération et ne dépassez pas la limite que vous voyez.

### Q : Comment les frais de service sont-ils calculés et qui les paie ?

**R :** La zone d’émission affiche 0.02 SOL par adresse, payés par le portefeuille créateur. La FAQ de la même page mentionne aussi VIP à 0.001 ; l’option « Lancer et acheter après migration » passe à un forfait unique de 0.1 SOL ; la génération anticipée du contrat coûte 0.08 SOL en plus.

### Q : À quoi correspond la « Quantité d’achat » à la création ?

**R :** C’est le montant du premier achat du portefeuille créateur. Son solde doit couvrir ce premier achat, les frais de service, le pourboire Jito et les frais de réseau.

### Q : Un bundle échoué entraîne-t-il des frais ?

**R :** Selon le guide de la page, le bundle est atomique : s’il n’est pas inclus on-chain, la création, les achats, les frais de service et le pourboire ne sont pas facturés.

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
