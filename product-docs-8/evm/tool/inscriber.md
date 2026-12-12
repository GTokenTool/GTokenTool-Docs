---
description: "Inscrivez du texte ou des données hexadécimales dans le calldata d’une transaction, depuis un portefeuille ou en lot sur plusieurs."
---

# Inscriptions EVM

**[Ouvrir l'outil](https://www.gtokentool.com/fr/tool/inscriber?chainId=56)** <!-- tool-cta -->

Une inscription n’appelle aucun contrat de mint : elle place un texte UTF-8 ou des données hexadécimales tels quels dans le calldata de la transaction, envoyée à votre propre portefeuille avec 0 monnaie native. Une transaction réussie signifie seulement que les données sont on-chain ; la validité de l’inscription est déterminée par l’indexeur du protocole concerné.

## Prérequis

1. Ouvrez l’outil d’inscription : [https://www.gtokentool.com/tool/inscriber?chainId=56](https://www.gtokentool.com/tool/inscriber?chainId=56), et sélectionnez dans la barre du haut le réseau où écrire les données.
2. Préparez le contenu à écrire : texte simple, JSON de type BSC-20, ou directement un calldata hexadécimal. La limite est de 64 KB par inscription, et plus le contenu est long, plus le gas grimpe.
3. Pour une inscription depuis un portefeuille unique, il suffit de le connecter ; pour un envoi en lot, importez ou générez d’abord des portefeuilles dans le coffre-fort local. Les frais se limitent au gas on-chain, sans frais de service de la plateforme.

## Étapes

### 1. Choisissez un modèle ou saisissez le contenu

Dans le coin supérieur droit de la carte « Données d’inscription », basculez entre `Mode texte` et `Hexadécimal`. Le champ `Modèle d’inscription` propose « Texte générique · Raw », « Modèle BSC-20 Mint » et « JSON personnalisé » ; `Insérer le modèle` remplit la zone de contenu, à ajuster ensuite. Le nombre d’octets s’affiche en direct sous le champ, par exemple `59 octets · limite de 64 KB par inscription`.

<figure><img src="../../.gitbook/assets/en-tool-ins-data.png" alt=""><figcaption><p>Insertion d’un modèle ou saisie manuelle, avec le nombre d’octets affiché en dessous</p></figcaption></figure>

La page encode en UTF-8 sans rien réécrire : l’ordre du JSON n’est pas modifié et aucun caractère n’est ajouté. Ce que vous voyez est exactement ce qui part on-chain.

### 2. Vérifiez l’aperçu de la transaction

L’« Aperçu de la transaction », à droite, rassemble tout ce qui compte avant la signature : portefeuille émetteur, adresse de réception (votre propre portefeuille), montant joint `0 BNB`, solde du portefeuille, gas estimé et consommation de gas, ainsi que le calldata final et le hash du contenu.

<figure><img src="../../.gitbook/assets/en-tool-ins-preview.png" alt=""><figcaption><p>Vérification du calldata final et du gas estimé avant la signature</p></figcaption></figure>

Le bouton `Copier` en haut à droite du calldata permet d’en garder une copie d’archive ; le hash du contenu doit correspondre aux données que vous vérifiez par ailleurs.

### 3. Dépliez les réglages avancés si besoin

Dans « Réglages avancés », vous pouvez renseigner `Gas Price (Gwei)` (vide pour automatique), `Gas Limit` (vide pour estimation automatique), `Nombre d’exécutions` (1 à 50 par portefeuille) et les délais minimum et maximum (en secondes). En mode lot, `Portefeuilles en parallèle` est également réglable (de 1 à 5, la valeur 1 par défaut lançant les opérations en séquence).

<figure><img src="../../.gitbook/assets/en-tool-ins-advanced.png" alt=""><figcaption><p>Réglages avancés : gas, nombre d’exécutions, délais et parallélisme</p></figcaption></figure>

### 4. Vérifiez puis inscrivez

Cliquez sur `Vérifier et inscrire` : une fenêtre « Confirmer la transaction d’inscription » s’ouvre et récapitule les portefeuilles, la chaîne, l’adresse de réception, le montant joint, la taille des données et l’intégralité du contenu à écrire. Après vérification, cliquez sur `Signer et envoyer` et confirmez dans le portefeuille.

<figure><img src="../../.gitbook/assets/en-tool-ins-confirm.png" alt=""><figcaption><p>La fenêtre de confirmation récapitule les portefeuilles, la chaîne, la taille des données et le contenu complet</p></figcaption></figure>

## Résultat et points importants

* Une fois la transaction confirmée, les données sont dans son calldata ; l’« Historique d’exécution local » conserve le hash et le statut, et `Copier l’historique` permet de l’exporter pour vérification.
* Une inscription réussie ne signifie pas un Mint réussi. La première apparition d’un ticker, l’offre totale et les soldes des détenteurs sont calculés par l’indexeur du protocole concerné ; la page ne prétend pas connaître cet état.
* Pour un même portefeuille, l’outil lit d’abord le nonce en attente, puis diffuse les transactions à la suite (nonce + 1) avant d’attendre les reçus. Si un autre onglet du même navigateur est déjà en train d’inscrire, la page bloque la seconde exécution.
* En mode lot, chaque portefeuille du coffre-fort chiffré local signe l’une après l’autre, sans envoi de clé privée ; cochez « Continuer avec les autres portefeuilles après un échec » pour ignorer un portefeuille en échec et poursuivre.
* Le contenu on-chain n’est plus modifiable : comparez le calldata et son hash avant de valider.

## Questions fréquentes

### Q : Pourquoi l’adresse de réception est-elle mon propre portefeuille ?

**R :** Ce type d’inscription n’a pas de contrat de mint : les données sont elles-mêmes le contenu de la transaction. Une transaction vers soi-même ne transfère rien, elle écrit seulement le calldata on-chain.

### Q : Faut-il renseigner une adresse de contrat ?

**R :** Non. L’outil construit une transaction EVM ordinaire : il suffit du contenu, du portefeuille et du réseau.

### Q : Faut-il confirmer chaque portefeuille un par un en mode lot ?

**R :** Non. Le mode lot signe localement avec les portefeuilles du coffre-fort et envoie les transactions l’une après l’autre (ou selon le parallélisme choisi) ; les clés privées restent locales et ne sont jamais envoyées.

### Q : Quelle est la taille maximale d’une inscription ?

**R :** 64 KB par inscription. Plus le contenu est volumineux, plus le calldata et le gas augmentent ; un dépassement est signalé directement sous le champ de saisie.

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
