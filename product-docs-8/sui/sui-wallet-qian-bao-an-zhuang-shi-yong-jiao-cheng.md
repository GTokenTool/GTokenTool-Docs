---
description: "Installer et utiliser Sui Wallet (désormais Slush) : extension de navigateur et application mobile."
---

# Guide d’installation et d’utilisation de Sui Wallet

Sui Wallet est le portefeuille officiel de Sui, désormais renommé **Slush** ; il existe en extension de navigateur et en application mobile. Il gère le SUI et les différents tokens Sui, se connecte aux DApps et permet de basculer entre le mainnet, le testnet et le devnet.

Ce guide détaille l’installation de l’extension officielle et de la version mobile. Si vous préférez un autre portefeuille en extension, sachez que Suiet a cessé son service en novembre 2026 : nous ne le recommandons plus.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Utilisez Chrome ou un navigateur basé sur Chromium, ou un appareil Android avec Google Play.
2. Disposez d’un accès réseau au Chrome Web Store ou à Google Play.
3. Préparez une sauvegarde hors ligne de la phrase de récupération : le mot de passe déverrouille le portefeuille, la phrase de récupération permet de le restaurer ; conservez les deux soigneusement.

## Étapes

### 1. Installez l’extension officielle

Ouvrez le Chrome Web Store, recherchez `Sui Wallet` ou `Slush`, choisissez la version officielle et cliquez sur « Ajouter à Chrome » :

[https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil](https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil)

Une fois l’installation terminée, ouvrez le portefeuille depuis la barre d’extensions en haut à droite du navigateur :

<figure><img src="../.gitbook/assets/en-sui4-slush-welcome.png" alt="Page d’accueil du portefeuille Slush"><figcaption><p>Page d’accueil de Slush (anciennement Sui Wallet)</p></figcaption></figure>

### 2. Créez ou importez un compte

Après avoir cliqué sur `Get started`, vous pouvez vous connecter avec un numéro de téléphone ou un e-mail, ou cliquer sur `Skip` pour passer cette étape et choisir le mode de création du compte :

* **Social login** : connexion avec Google, Apple, Facebook ou Twitch
* **Passphrase** : créer ou importer une phrase de récupération de 12 mots (recommandé : le portefeuille reste sous votre contrôle)
* **Private key** : importer un compte existant avec une clé privée
* **Ledger** : connecter un portefeuille matériel

<figure><img src="../.gitbook/assets/en-sui4-slush-choose-account.png" alt="Choix du mode de création de compte"><figcaption><p>Choix du mode de création : connexion sociale, phrase de 12 mots, clé privée ou Ledger</p></figcaption></figure>

### 3. Sauvegardez la phrase de récupération et définissez un mot de passe

Choisissez `Passphrase → Create` : le portefeuille génère une phrase de récupération de 12 mots. Recopiez-la dans l’ordre sur un support hors ligne, sans capture d’écran ni envoi par messagerie ; après vérification, cochez `I saved my passphrase` et cliquez sur `Next`.

<figure><img src="../.gitbook/assets/sui-wallet-passphrase.png" alt="Enregistrement de la phrase de récupération de 12 mots"><figcaption><p>Enregistrement de la phrase de récupération de 12 mots (illustration, mots masqués)</p></figcaption></figure>

Définissez ensuite le mot de passe du portefeuille : il sert à déverrouiller le portefeuille et à confirmer les transactions, mais ne remplace pas la phrase de récupération pour restaurer un portefeuille.

### 4. Interface principale

Une fois le compte créé, vous arrivez sur la page d’accueil : le menu de gauche affiche `Home / Earn / Activity / Apps / Profile` et votre adresse apparaît en bas à gauche. Cliquez sur l’icône de copie pour copier l’adresse complète.

<figure><img src="../.gitbook/assets/sui-wallet-home.png" alt="Page d’accueil du portefeuille Slush"><figcaption><p>Interface principale (illustration sur le Devnet)</p></figcaption></figure>

### 5. Changez de réseau (développeurs)

Cliquez sur `Profile` → `Network` en bas à gauche pour basculer entre `Mainnet / Testnet / Devnet` :

<figure><img src="../.gitbook/assets/sui-wallet-network.png" alt="Changement de réseau"><figcaption><p>Profile → Network : basculez entre mainnet, testnet et devnet</p></figcaption></figure>

* Pour émettre des tokens et trader réellement, utilisez `Mainnet`.
* Le SUI de test du testnet et du devnet s’obtient via le faucet officiel de Sui : [https://faucet.sui.io/](https://faucet.sui.io/).

### 6. Utilisez la version mobile

Le portefeuille officiel s’appelle désormais **Slush** (anciennement Sui Wallet) :

* Sur Android, recherchez « Slush » sur Google Play ; sur iOS, recherchez « Slush » sur l’App Store.
* L’ancienne version de Sui Wallet ne sera plus prise en charge à partir du **17 février 2026** : utilisez la nouvelle version Slush.
* La création de compte sur mobile suit la même logique que l’extension : choisissez « Passphrase » pour créer ou importer un compte de 12 mots (la connexion sociale et l’import par clé privée sont aussi disponibles), enregistrez la phrase de récupération et définissez un mot de passe.
* Les développeurs basculent entre mainnet, testnet et devnet dans « Profile → Network » ; le SUI de test s’obtient via le faucet officiel de Sui : [https://faucet.sui.io/](https://faucet.sui.io/).

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-welcome.png" alt="Page d’accueil de Slush mobile"><figcaption><p>Slush mobile : page d’accueil</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-create.png" alt="Création de compte sur Slush mobile"><figcaption><p>Slush mobile : choix du mode de création de compte</p></figcaption></figure>

## Résultat et points importants

* Conservez soigneusement le mot de passe et la phrase de récupération : le premier déverrouille le portefeuille, la seconde le restaure ; en cas de perte, il n’existe aucune récupération possible.
* Une fois l’extension installée, revenez sur la page GTokenTool, cliquez sur « Connecter le wallet » et choisissez Sui Wallet (Slush).
* Le SUI du testnet n’a aucune valeur réelle ; l’émission de tokens et les transactions sur le mainnet nécessitent de vrais SUI.
* Le portefeuille officiel s’appelle désormais Slush : lors de l’installation, vous pouvez rechercher `Sui Wallet` ou `Slush`.
* Travaillez sur un appareil de confiance et évitez de créer un portefeuille en navigation privée ou sur un ordinateur public.

## Questions fréquentes

### Q : Quel est le lien entre Sui Wallet et Slush ?

**R :** C’est le même portefeuille officiel : Slush est la nouvelle marque. L’extension et la version mobile sont maintenues par la même équipe.

### Q : Le portefeuille Suiet est-il encore utilisable ?

**R :** Non. Suiet a cessé son service le 14 novembre 2026 et son extension Chrome a été retirée. Utilisez Sui Wallet (Slush) ou un autre portefeuille compatible Sui.

### Q : Le SUI obtenu via le faucet est-il utilisable ?

**R :** Uniquement sur le testnet et le devnet, et sans valeur réelle ; l’émission sur le mainnet nécessite de vrais SUI.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les dernières annonces](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre purement indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou opération promotionnelle présenté sur sa plateforme. Le prix des actifs virtuels est extrêmement volatil ; investir et négocier des actifs virtuels comporte des risques majeurs. **Investissez avec prudence.**
