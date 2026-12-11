---
---

# Glossaire

{% hint style="success" %}
**Remarque :** les exemples de cette documentation se réfèrent à BNB Chain, mais s’appliquent à toutes les chaînes compatibles EVM, notamment Base, le mainnet Ethereum, X Layer, Polygon et les autres L2.

La logique sous-jacente et les modes d’interaction sont identiques d’une chaîne à l’autre : remplacez simplement la configuration réseau et le token natif par ceux de votre chaîne pour appliquer les notions et principes décrits ici.
{% endhint %}

### Concepts de base

| Terme                          | Description                                  |
| --------------------------- | ----------------------------------- |
| Transaction (Tx)                      | Opération qui modifie l’état de la chaîne (transfert, appel de contrat).                 |
| **Hash de transaction (Tx Hash)**           | **Identifiant unique d’une transaction, utilisé pour suivre son statut.**                 |
| Nonce                       | Compteur des transactions déjà envoyées par un compte ; une transaction non confirmée peut être remplacée par une autre au même nonce et au gas plus élevé. |
| Gas / Gas Price / Gas Limit | Coût d’exécution / prix unitaire / plafond ; unité courante : Gwei.                |
| Unités BNB                      | 1 BNB = 10^9 Gwei = 10^18 Wei.      |
| Nœud RPC                      | Point d’entrée pour interagir avec la chaîne (HTTP/WS).                   |
| Confirmations                         | Nombre de blocs ajoutés ensuite ; plus il est élevé, plus l’opération est sûre.                   |
| EOA / compte de contrat                  | Un compte externe est contrôlé par une clé privée ; un compte de contrat est contrôlé par du code.                |

### Tokens et standards

| Terme                 | Description                                                |
| ------------------ | ------------------------------------------------- |
| **BEP-20**         | **Standard de token fongible sur BSC (équivalent d’ERC-20).**                       |
| **BEP-721 / 1155** | **Standards NFT et mixtes (équivalents d’ERC-721/1155).**                   |
| BEP-2 (chaîne Beacon)    | Standard de token de BNB Beacon Chain (non EVM), incompatible avec BEP-20 : une conversion par pont est nécessaire. |
| WBNB (Wrapped BNB)  | BNB natif encapsulé en token BEP-20 pour faciliter les interactions avec les contrats.                     |
| Decimals (décimales)      | Précision du token, souvent 18.                                       |
| Mint / Burn        | Émission supplémentaire / destruction de tokens.                                        |
| BEP-95 (burn de frais)      | La couche réseau détruit en temps réel une partie des frais de gas, ce qui rend BNB déflationniste (sans lien avec le contrat du token).          |
| Tokenomics         | Conception économique du token : taxes, répartition, déverrouillages, etc.                                  |

### Transactions et approbations

| Terme                         | Description                          |
| -------------------------- | --------------------------- |
| Approve / Allowance (approbation / quota) | Autorise un contrat à dépenser vos tokens ; révocable à tout moment (Revoke). |
| Permit (EIP-2612)           | Approbation par signature, qui évite une transaction approve on-chain.        |
| Slippage               | Amplitude de variation de prix tolérée.                 |
| Remplacement de transaction (Speed Up/Cancel)      | Remplacer une transaction non confirmée par une autre au gas plus élevé et au même nonce.   |
| Revert                 | Exécution en échec, mais le gas est tout de même consommé.               |
| Batch/Multicall (appel groupé)      | Exécuter plusieurs opérations en une seule fois.                  |

### DEX et liquidité (AMM)

| Terme                    | Description                             |
| --------------------- | ------------------------------ |
| AMM                   | Modèle de market making automatisé (produit constant, par exemple), sans carnet d’ordres.         |
| Pool de liquidité (LP Pool)         | Deux actifs déposés dans un ratio défini pour alimenter les échanges.               |
| Token LP                 | Représente votre part du pool et votre droit aux frais.               |
| Routeur / Factory | Point d’entrée des swaps et contrat de création des paires.                  |
| Multi-hop         | Passer par plusieurs pools pour obtenir un meilleur prix.                   |
| Impact sur le prix (Price Impact)    | Effet immédiat de la taille de votre ordre sur le prix du pool ; plus il est élevé, plus l’exécution s’écarte du prix attendu. |
| Perte impermanente (IL)              | Perte potentielle du market making par rapport à une simple détention.                   |

### Sécurité : à lire absolument

| Terme                           | Description                                            |
| ---------------------------- | --------------------------------------------- |
| **Phrase de récupération / clé privée**                   | **Preuve racine de vos actifs : ne jamais faire de capture d’écran, ni la coller, ni la téléverser.**                        |
| **Risque d’approbation illimitée**                   | **Une approbation maximale peut être exploitée : privilégiez des quotas limités et révoquez régulièrement.**              |
| Limites de transaction / de détention (MaxTx / MaxWallet) | Certains tokens plafonnent le montant par transaction et la détention par adresse ; au-delà, la transaction échoue ou la vente devient impossible. Vérifiez les valeurs actuelles et les plafonds avant d’acheter. |
| Rug Pull                     | Retrait de la liquidité ou émission supplémentaire suivie d’une vente massive, qui fait s’effondrer le cours.                                |
| Liste noire / taxes / interrupteur de trading                  | Modifiables par l’administrateur : vérifiez les permissions du contrat.                                |
| Proxy évolutif (Proxy)                 | Permet de changer le contrat de logique ; à associer à une multi-signature et à un timelock.                              |
| Fausse adresse de contrat                        | Ne vous fiez qu’aux sources faisant autorité et aux annonces officielles.                                  |
| MEV / sandwich                      | Être pris en tenaille avant et après votre ordre à cause d’un slippage trop élevé.                                   |
| Airdrop / Dusting     | Des tokens inconnus arrivent en petite quantité pour vous inciter à interagir ou à approuver : ne touchez pas aux tokens d’origine inconnue et ne les approuvez pas.             |

{% hint style="info" %}
**Checklist minimale :**

* Le contrat est-il vérifié ?
* Les permissions permettent-elles de modifier les taxes, la liste noire, la mise en pause ou l’émission supplémentaire ?
* La liquidité (LP) est-elle verrouillée ?
* Une multi-signature et un timelock sont-ils en place ?
{% endhint %}

### Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
