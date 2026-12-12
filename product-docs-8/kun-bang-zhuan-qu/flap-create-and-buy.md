---
description: "Créer un token sur Flap et réaliser le premier achat depuis plusieurs portefeuilles dans le même bloc : achat groupé sur le marché interne uniquement ou lancement direct sur le marché externe, token standard ou avec taxe, vault et adresse vanity."
---

# Flap : créer un token et acheter en groupe

**[Ouvrir l'outil](https://www.gtokentool.com/fr/flap)** <!-- tool-cta -->

Le **marché interne Papillon de GTokenTool** regroupe en un seul lot la « création d’un token Flap » et l’« achat sur le marché interne depuis plusieurs portefeuilles », en visant le même bloc pour la création et les achats. La page propose deux modes de lancement :

* **Achat groupé sur le marché interne uniquement** : création et achats internes dans le même bloc, sans passage au marché externe ;
* **Créer et lancer directement sur le marché externe** : une fois le marché interne rempli, le premier achat se poursuit sur PancakeSwap (au moins 3 portefeuilles nécessaires).

Tout le processus **ne demande pas de connecter un portefeuille de navigateur** : le paiement et la création passent par les portefeuilles importés ou générés dans la page, et les clés privées ne servent qu’à signer en local.

## Tutoriel vidéo

{% embed url="https://youtu.be/_ojrVjQIZ9g" %}

## Prérequis

1. Un ordinateur ou un téléphone.
2. Un portefeuille BSC ([tutoriel d’installation du portefeuille MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Plusieurs adresses de portefeuilles **entièrement neufs** : le premier crée le token et paie ; comptez au minimum 1 portefeuille pour l’achat groupé interne, et au moins 3 pour un lancement direct sur le marché externe (1 pour la création, 1 pour le marché interne, 1 pour le marché externe).
4. Assez de BNB sur le premier portefeuille : frais de service + frais de création + gas ; les autres portefeuilles doivent conserver environ 0,001 BNB de gas chacun.
5. Le montant d’achat de chaque portefeuille.

{% hint style="info" %}
Les noms de tokens, adresses et soldes des captures de cette page sont donnés à titre d’exemple : remplacez-les par vos propres tokens et portefeuilles lors de l’opération.
{% endhint %}

## Étapes

### 1. Ouvrir le marché interne Papillon et choisir le mode de lancement

Rendez-vous sur `https://www.gtokentool.com/flap` et vérifiez que le réseau affiché en haut à droite est **BNB Chain**.

Dans « Mode de lancement », choisissez :

* **Achat groupé sur le marché interne uniquement** : création + achats internes seulement, sans passage au marché externe ;
* **Créer et lancer directement sur le marché externe** : une fois le marché interne rempli, le premier achat se poursuit sur PancakeSwap ; au moins 3 portefeuilles sont nécessaires (1 pour la création, 1 pour le marché interne, 1 pour le marché externe).

<figure><img src="../.gitbook/assets/en-bz-flap-page-top.png" alt=""><figcaption><p>Marché interne Papillon : vérifier d’abord le réseau, puis choisir le mode de lancement</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-launch-mode.png" alt=""><figcaption><p>Mode de lancement : achat groupé interne uniquement / création et lancement direct externe</p></figcaption></figure>

### 2. Préparer les portefeuilles

Dans « Portefeuilles par lots », cliquez sur « Générer un portefeuille » ou « Importer un portefeuille » :

* **Générer un portefeuille** : indiquez le nombre et cliquez sur « Générer » ; les portefeuilles sont chiffrés et conservés dans le navigateur local. Exportez immédiatement les clés privées pour les sauvegarder.
* **Importer un portefeuille** : collez une clé privée par ligne.

Le premier portefeuille crée le token et paie l’ensemble des frais de service ; prévoyez environ 0,001 BNB de gas par portefeuille. Cliquez ensuite sur « Suivant ».

<figure><img src="../.gitbook/assets/en-bz-flap-wallets-step.png" alt=""><figcaption><p>01 Préparer les portefeuilles : générer ou importer, le premier assure la création et le paiement</p></figcaption></figure>

### 3. Renseigner les informations du token

Dans « Informations du token », renseignez :

* **URL du logo / du média** : envoyez une image ou collez un lien ; formats JPG / PNG / GIF / SVG, de préférence moins de 1M.
* **Nom du token / symbole du token / description**.
* **Token de base** : BNB (token natif) par défaut ; vous pouvez aussi choisir un token courant ou un token d’action listé sur la page, ou coller directement l’adresse d’un contrat de token.
* **Site officiel / X / Telegram** : facultatif.

Une fois les champs remplis, « Suivant » devient cliquable ; s’il manque une image ou un nom, l’assistant indique en haut ce qui fait défaut.

<figure><img src="../.gitbook/assets/en-bz-flap-token-details.png" alt=""><figcaption><p>02 Renseigner le token : logo, nom, symbole, description, token de base et liens sociaux</p></figcaption></figure>

### 4. Configurer la taxe (facultatif)

Si vous n’avez pas besoin de taxe de trading, passez cette étape. Pour un token avec taxe, cochez « Activer la taxe » et renseignez :

* **Taux à l’achat / taux à la vente** : de 1 % à 10 % ;
* **Période de protection anti « farm, retrait, vente »** : de 0 à 365 jours, 0 pour la désactiver ;
* **Répartition de la taxe** : part portefeuille, burn, dividendes et liquidité ; le **total doit être égal à 100 %** ;
* **Portefeuille de réception** : obligatoire si la part portefeuille est différente de 0 ;
* **Détention minimale pour les dividendes** : 10000 tokens par défaut ;
* **Devise des dividendes** : devise de la levée, token lui-même ou token personnalisé.

La page affiche en temps réel le « total actuel x % » ; vous ne pouvez continuer qu’à 100 %.

<figure><img src="../.gitbook/assets/en-bz-flap-tax-allocation.png" alt=""><figcaption><p>La somme des quatre parts de taxe doit faire 100 %</p></figcaption></figure>

### 5. Activer le vault (facultatif)

Pour configurer la taxe selon les règles d’un vault, cochez « Activer le vault » sous « Afficher plus de paramètres ». Le vault exige d’abord d’activer la taxe et d’utiliser BNB comme token de base.

Ordre des opérations : choisir la factory de vault (ou coller une adresse) → cliquer sur « Lire les paramètres du vault » → renseigner les champs demandés par le vault → passer à l’étape suivante. Sans vault, laissez la case décochée.

<figure><img src="../.gitbook/assets/en-bz-flap-vault.png" alt=""><figcaption><p>Le vault (Vault) est une option : il faut d’abord activer la taxe et utiliser BNB comme token de base</p></figcaption></figure>

### 6. Configurer les achats

À l’étape « Configurer les achats », la page répartit les portefeuilles entre marché interne et marché externe (uniquement le marché interne avec le mode « achat groupé interne uniquement ») :

* Chaque portefeuille participant doit avoir un **montant d’achat supérieur à 0** ;
* Pour un montant identique, utilisez « Montant d’achat uniforme » + « Appliquer à tous » ;
* Pour acheter tout le solde disponible, cliquez sur « Tout au maximum selon le solde » ;
* Les tokens standards ont un **plafond de détention par portefeuille (environ 2 % de l’offre totale)** : si vous voulez remplir le marché interne d’un coup, la page indique combien de portefeuilles manquent et peut en générer automatiquement ;
* Les tokens avec taxe n’ont pas de plafond par portefeuille : la dernière transaction remplit le marché interne.

Le premier portefeuille crée le token et paie l’ensemble des frais de service ; il peut aussi participer aux achats. Les autres portefeuilles sont répartis entre achats internes et externes.

<figure><img src="../.gitbook/assets/en-bz-flap-buy-settings.png" alt=""><figcaption><p>03 Configurer les achats : saisir chaque montant ligne par ligne, la page totalise les frais</p></figcaption></figure>

### 7. Vérifier et créer

À l’étape « Vérifier et créer », cliquez d’abord sur **Vérifier la configuration** :

* La vérification génère l’adresse vanity de cette création (suffixe 7777 pour un token avec taxe, 8888 pour un token standard, minée automatiquement par l’outil) ;
* Chaque transaction du lot est simulée : **une vérification réussie n’envoie aucune transaction et ne prélève aucun frais** ;
* Une fois la vérification passée, « Confirmer la création » devient cliquable.

Après avoir cliqué sur **Confirmer la création**, la page signe en local et envoie : frais de service, création du token et achats de chaque portefeuille partent dans le même bundle. En cas de succès, la page affiche « x transactions envoyées » et l’adresse du contrat du token créé.

<figure><img src="../.gitbook/assets/en-bz-flap-review-create.png" alt=""><figcaption><p>04 Vérifier et créer : vérifier d’abord la configuration, puis confirmer la création</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-check-passed.png" alt=""><figcaption><p>Vérification réussie : aucune transaction envoyée, aucun frais prélevé</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-created.png" alt=""><figcaption><p>Création réussie : l’adresse du token et les étapes terminées s’affichent</p></figcaption></figure>

## Résultat et points importants

* « Achat groupé interne uniquement » se limite à la création + les achats internes ; « Créer et lancer directement sur le marché externe » poursuit avec un premier achat sur PancakeSwap et demande au moins 3 portefeuilles.
* Un token standard est plafonné à environ 2 % de l’offre par portefeuille : remplir le marché interne nécessite plusieurs portefeuilles ; les tokens avec taxe n’ont pas cette limite.
* Le suffixe vanity est généré automatiquement par l’outil : 7777 pour un token avec taxe, 8888 pour un token standard ; la vérification de configuration ne fait que calculer et simuler, sans envoyer de transaction ni prélever de frais.
* Les frais de service sont de 0,03 BNB par adresse jusqu’à 10, 0,005 BNB par adresse au-delà, payés par le premier portefeuille ; le gas et les montants d’achat de chaque portefeuille sont facturés en plus.
* Les clés privées ne servent qu’à signer en local : utilisez des portefeuilles neufs et remplacez-les rapidement une fois la création terminée.

## Questions fréquentes

### Q : Comment choisir entre les deux modes de lancement ?

**R :** Pour créer et acheter uniquement sur le marché interne, choisissez « achat groupé interne uniquement » ; pour que le token dispose immédiatement d’un premier achat externe sur PancakeSwap une fois le marché interne rempli, choisissez « créer et lancer directement sur le marché externe » et préparez au moins 3 portefeuilles.

### Q : Pourquoi le message « il manque des portefeuilles » apparaît-il pour un token standard ?

**R :** Un token standard est plafonné à environ 2 % de l’offre par portefeuille. Remplir le marché interne d’un coup demande assez de portefeuilles pour répartir : la page indique combien il en manque et peut les générer automatiquement. Les tokens avec taxe n’ont pas cette limite par portefeuille.

### Q : Combien coûte cette fonctionnalité ?

**R :** Les frais sont progressifs : **0,03 BNB par adresse** jusqu’à 10 adresses, puis **0,005 BNB par adresse** au-delà, payés en une fois par le premier portefeuille. Les frais de création, les montants d’achat et le gas de chaque portefeuille sont facturés en plus.

### Q : « Vérifier la configuration » coûte-t-il quelque chose ?

**R :** Non. La vérification se limite au calcul de l’adresse vanity et à la simulation du lot : elle n’envoie aucune transaction et ne prélève aucun frais. Ce n’est qu’après une vérification réussie, en cliquant sur « Confirmer la création », que les transactions sont réellement envoyées.

### Q : Qu’est-ce qu’une adresse vanity ?

**R :** Flap impose un suffixe fixe à l’adresse du token créé : 7777 pour un token avec taxe, 8888 pour un token standard. L’outil mine automatiquement le salt nécessaire lors de la « vérification de la configuration » : aucune action manuelle n’est requise.

### Q : Faut-il activer le vault ?

**R :** Non. Le vault est une fonctionnalité avancée qui configure la taxe selon les règles du vault choisi ; elle exige d’activer la taxe et d’utiliser BNB comme token de base. Pour une émission classique, laissez la case décochée.

### Q : Les clés privées sont-elles en sécurité ?

**R :** Les clés privées ne sont signées que localement dans le navigateur et ne sont jamais envoyées à un serveur. Utilisez un portefeuille neuf dédié et remplacez-le rapidement une fois la création terminée.

## Se connecter à GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Le prix des actifs virtuels est très volatil ; négocier des actifs virtuels comporte un risque important. **Investissez avec prudence.**
