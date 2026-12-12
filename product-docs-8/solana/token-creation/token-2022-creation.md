---
description: "Créez sans coder un token Token-2022 avec frais de transfert, en personnalisant le taux, le plafond de frais et l’adresse de retrait."
---

# Créer un token SPL Token-2022 avec frais de transfert

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/Token/createToken)** <!-- tool-cta -->

Token-2022 est la nouvelle génération de standard de token sur Solana. Contrairement à un token SPL classique, il permet de définir au niveau du contrat des « frais de transfert » : à chaque transfert, une part calculée selon le taux que vous avez fixé est prélevée automatiquement, puis récupérée par l’adresse de retrait. Ces frais peuvent servir aux dividendes du projet, à des rachats ou à du marketing. GTokenTool transforme cette configuration en formulaire, sans aucune ligne de code.

Si vous avez seulement besoin d’un token sans frais, consultez [Créer un token Solana en un clic](token-creation.md) ; pour récupérer les frais, voir [Retirer les frais SPL Token-2022](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).

## Tutoriel vidéo

{% embed url="https://youtu.be/ID_SgrHiBt4?si=LS8sMWPd410f9K1-" %}

## Prérequis

1. Un ordinateur ou un téléphone.
2. Un portefeuille Solana ([installer Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Les frais de service de la plateforme sont de 0.05 SOL. En ajoutant le loyer des comptes, les frais de réseau et divers frais annexes, prévoyez plus de 0.05 SOL sur le portefeuille, soit environ 0.07 SOL ; le montant exact est celui affiché sur la page avant l’envoi.
4. Un logiciel de contournement (VPN ou accélérateur) pour garder une connexion stable.

## Étapes

### 1. Connecter Phantom

Ouvrez la page de création : [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Cliquez sur « Connecter le portefeuille », confirmez la connexion dans le portefeuille, puis sélectionnez le nœud **Main** (mainnet). Les captures ci-dessous utilisent le testnet ; pour une création réelle, choisissez Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-picker.png" alt=""><figcaption><p>Sélectionner le portefeuille et se connecter au mainnet</p></figcaption></figure>

### 2. Choisir le mode de token, saisir les informations et les frais

Dans « Mode de token », sélectionnez « Token avec frais », puis renseignez les informations de base :

<figure><img src="../../.gitbook/assets/en-soltokb-fee-details.png" alt=""><figcaption><p>Saisir les informations du token</p></figcaption></figure>

**Nom du token** : le nom du token (par exemple GTOKENTOOL). Lettres latines, caractères chinois ou mélange des deux, 32 caractères maximum.

**Symbole du token** : l’abréviation du token (par exemple GTOKEN). Lettres latines, caractères chinois ou mélange des deux, 10 caractères maximum.

**Précision du token** : le nombre de décimales du token, 9 par défaut. La précision détermine le plafond de l’offre totale.

**Offre totale** : le nombre total de tokens émis. Jusqu’à 10 milliards avec une précision de 9, jusqu’à 100 milliards avec une précision de 8, et ainsi de suite.

<figure><img src="../../.gitbook/assets/image (500).png" alt=""><figcaption><p>Référence des paramètres</p></figcaption></figure>

**Description (facultatif)** : la présentation du token.

**Logo** : l’image du token, affichée dans les portefeuilles et ailleurs. Taille maximale : 2 Mo.

Renseignez ensuite les paramètres de frais :

<figure><img src="../../.gitbook/assets/en-soltokb-fee-rate.png" alt=""><figcaption><p>Réglage du taux de transfert</p></figcaption></figure>

**Taux de transfert** : la part de frais prélevée à chaque transaction ou transfert, exprimée en pourcentage.

**Frais maximum** : le plafond de frais prélevés sur un transfert ou une transaction. Si le champ reste vide, la valeur par défaut correspond à l’offre totale.

**Adresse de propriété** : l’adresse qui contrôle toutes les autorités du token. Par défaut, l’adresse du portefeuille connecté.

**Adresse du portefeuille de retrait** : l’adresse autorisée à récupérer les frais générés par le token. Par défaut, l’adresse du portefeuille connecté.

### 3. Ajouter les liens du projet (facultatif)

Pour afficher les liens sociaux du projet, activez l’interrupteur « `Ajouter des liens` » et remplissez uniquement les champs utiles.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Ajouter des liens</p></figcaption></figure>

**Site officiel** : l’URL du site du projet.

**Telegram** : le lien Telegram.

**Twitter** : le lien Twitter (X).

**Discord** : le lien Discord.

### 4. Paramètres avancés (facultatif)

{% hint style="warning" %}
Si vous ne maîtrisez pas les fonctions avancées ci-dessous, ne les modifiez pas et gardez les valeurs par défaut.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltokb-fee-advanced.png" alt=""><figcaption><p>Paramètres avancés</p></figcaption></figure>

**Délégation d’autorité** : confie les autorités du token à une autre adresse, qui pourra alors brûler ou transférer n’importe quelle quantité de tokens.

**Taux d’intérêt % (0.00 - 100)** : attribue un taux d’intérêt au token, à la manière d’une obligation ou d’un actif réel, pour verser des intérêts aux détenteurs. Nécessite de définir d’abord des frais de transaction.

**Non transférable (token soulbound)** : désactivé par défaut. Une fois activé, le token ne peut pas être transféré à une autre adresse ; usage typique : les projets de badges ou de preuves de réussite.

### 5. Options avancées : contrat vanity et autorités (facultatif)

**Contrat vanity** : pour personnaliser l’apparence de l’adresse du contrat, générez une adresse avec la fonction contrat vanity, puis créez le token avec cette adresse.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Génération d’un contrat vanity</p></figcaption></figure>

**Autorités** : choisissez si vous renoncez, dès la création, aux autorités suivantes :

* **Renoncer à l’autorité de mise à jour** : une fois renoncé, les métadonnées du token (nom, symbole, logo, etc.) ne pourront plus être modifiées.
* **Renoncer à l’autorité de gel** : une fois renoncé, les tokens détenus dans les portefeuilles ne pourront plus être gelés.
* **Renoncer à l’autorité de mint** : une fois renoncé, aucun nouveau token ne pourra être créé et l’offre totale sera figée. Renoncer au mint rassure généralement les investisseurs.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Autorités</p></figcaption></figure>

### 6. Cliquer sur « Confirmer » pour créer le token

Après vérification, cliquez sur le bouton « `Confirmer` ». Le portefeuille affiche la transaction : cliquez sur « `Confirm` » dans le portefeuille pour payer les frais et finaliser la création.

<figure><img src="../../.gitbook/assets/image (373).png" alt=""><figcaption><p>Confirmation dans le portefeuille</p></figcaption></figure>

### 7. Consulter le token

Une fois la création réussie, une fenêtre affiche l’adresse du token et le hash de la transaction : copiez-les et conservez-les.

<figure><img src="../../.gitbook/assets/image (375).png" alt=""><figcaption><p>Affichage de l’adresse du contrat et du hash</p></figcaption></figure>

Vous pouvez aussi rechercher cette adresse sur l’explorateur de blocs Solana [https://solscan.io](https://solscan.io) pour consulter les informations du token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-02-03.png" alt=""><figcaption><p>Informations du token dans l’explorateur de blocs</p></figcaption></figure>

## Résultat et points importants

* Si la fenêtre affiche l’adresse du token et que le token apparaît sur Solscan, la création est terminée.
* Les frais générés par les transferts n’arrivent pas automatiquement : le portefeuille de retrait doit les récupérer. La méthode est décrite dans [Retirer les frais SPL Token-2022](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).
* Renoncer aux autorités de mise à jour, de gel ou de mint est définitif : réfléchissez avant de créer le token.
* En cas de doute, rejoignez le groupe Telegram officiel : [https://t.me/gtokentool](https://t.me/gtokentool)

## Questions fréquentes

### Q : Faut-il publier le code source du contrat pour créer un token sur Solana ?

**R :** Non. Sur Solana, un token est un compte créé par un contrat officiel déjà déployé : tous les tokens SPL utilisent le même contrat.

### Q : Pourquoi le portefeuille affiche-t-il un token inconnu ou aucun logo après la création ?

**R :** Les informations de Phantom arrivent parfois avec du retard et il faut un certain temps avant que le logo et le nom s’affichent. En attendant, recherchez l’adresse du token dans l’explorateur Solana.

### Q : L’import du logo est-il payant ?

**R :** Non. La plateforme stocke les images sur IPFS : l’import est gratuit.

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
