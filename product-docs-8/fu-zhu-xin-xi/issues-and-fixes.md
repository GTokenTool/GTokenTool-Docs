---
---

# Erreurs courantes et dépannage

Les problèmes les plus fréquents sont classés par situation, avec pour chacun des étapes de diagnostic rapides et une solution applicable. En cas d’urgence, commencez par vérifier cette page ; si le problème persiste, demandez de l’aide sur le [groupe Telegram officiel](https://t.me/gtokentool) de la communauté.

{% hint style="warning" %}
Avant toute opération « Reset » ou « Remove », assurez-vous de disposer d’une sauvegarde correcte de votre phrase de récupération et de votre clé privée. Une mauvaise manipulation peut rendre les actifs irrécupérables.
{% endhint %}

### 1. Problème de connexion du portefeuille

**Symptôme :** l’application n’arrive pas à connecter le portefeuille ou la fenêtre d’autorisation ne s’affiche pas.

**Étapes de diagnostic :** 1. Vérifiez que le portefeuille est déverrouillé et qu’il s’exécute dans le bon navigateur (ou la bonne application mobile). 2. Contrôlez que vous êtes sur le bon réseau (sélecteur de réseau en haut de MetaMask). 3. Fermez puis rouvrez l’extension de navigateur ou l’application mobile ; si le problème persiste, changez de RPC (utilisez un nœud public de secours). 4. Avec une extension de navigateur, videz le cache de la page ou essayez en navigation privée, dans un autre navigateur. 5. Vérifiez qu’aucun bloqueur de publicités ni module de confidentialité ne bloque la fenêtre (désactivez-les et réessayez).

### 2. Transaction en échec / revert (retour arrière du contrat)

**Symptôme :** la transaction est incluse dans un bloc mais son statut est « failed » (reverted), avec un message revert ou une erreur interne.

**Étapes de diagnostic :** 1. Consultez sur l’explorateur de blocs la raison exacte de l’échec (le message revert est parfois renvoyé). 2. Vérifiez les paramètres saisis : adresse de destination, montant, nom de la méthode du contrat. 3. Pour un transfert ERC20 : assurez-vous que l’émetteur a bien approuvé (approve) un quota suffisant au contrat. 4. S’il s’agit d’un appel de contrat, vérifiez sa logique (liste blanche, détention minimale, interrupteur de pause, etc.) et contactez le développeur ou consultez la documentation publique du contrat. 5. En cas d’échec de création ou de déploiement d’un token, vérifiez les paramètres d’initialisation et le constructor du contrat.

**Pistes de solution :**

* Reproduisez d’abord le problème sur le testnet (fortement recommandé).
* S’il s’agit d’un problème d’allowance, appelez d’abord approve, puis effectuez le transfert ou le swap.
* Si la logique du contrat est en cause, le développeur doit corriger le contrat, ou vous devez opérer comme il l’exige.

### 3. Gas insuffisant / échec d’estimation du gas

**Symptôme :** la transaction est refusée (insufficient funds), l’estimation du gas échoue, ou la transaction reste indéfiniment en pending.

**Étapes de diagnostic :** 1. Vérifiez que le compte contient assez de token natif (le token de gas de la chaîne : ETH, BNB, OKB ou XPL, par exemple) et non seulement des tokens. 2. Sur les chaînes qui acceptent le paiement par un tiers ou en stablecoin, vérifiez si un minimum de token natif reste nécessaire pour les frais. 3. Si la transaction reste en pending trop longtemps, utilisez « Speed up » (remplacement avec un prix plus élevé) ou « Cancel » (envoi d’une transaction vide, au même nonce et au gas plus élevé, pour la remplacer) dans le portefeuille. 4. Si le portefeuille n’arrive pas à estimer le gas, changez de RPC (basculez temporairement vers Infura, Alchemy ou un nœud public) et renvoyez la transaction. 5. Si les échecs d’estimation se répètent, le nœud RPC est peut-être en cause ou le contrat effectue trop de calculs, ce qui fait expirer l’estimation : utilisez un nœud payant ou appelez le contrat par étapes pour réduire la complexité d’un seul appel.

### 4. Transaction bloquée en pending

**Symptôme :** la transaction reste en pending, sans échouer ni se confirmer.

**Étapes de diagnostic :** 1. Sur l’explorateur de blocs, comparez le gas price de la transaction au gas price moyen de la chaîne : il est peut-être trop bas. 2. S’il est trop bas, utilisez la fonction Speed Up du portefeuille pour la remplacer par un gas price plus élevé, ou « remplacer la transaction » dans un portefeuille avancé (même nonce, frais plus élevés). 3. Pour l’annuler, envoyez une transaction d’annulation au même nonce et au gas price plus élevé, sans effet réel (attention au risque, et assurez-vous d’avoir sauvegardé la phrase de récupération auparavant). 4. Si le nœud RPC est en cause (nœud désynchronisé), changez de nœud avant de relancer la vérification.

### 5. Transfert de token sans solde affiché / contrat non vérifié

**Symptôme :** la transaction est indiquée comme réussie, mais le portefeuille n’affiche pas le solde du token, ou le contrat n’est pas vérifié sur l’explorateur.

**Étapes de diagnostic :** 1. Vérifiez le solde sur le bon réseau (il arrive que le token soit envoyé sur une autre chaîne). 2. S’il s’agit d’un nouveau token, ajoutez-le manuellement dans le portefeuille (« Ajouter un token », avec l’adresse du contrat et le standard de token de la chaîne). 3. Contrat non vérifié : recherchez l’adresse du contrat sur l’explorateur (Etherscan / BaseScan / BscScan / PlasmaScan) ; s’il n’est pas vérifié, contactez l’émetteur ou soumettez le code source à la vérification en suivant les indications de l’explorateur. 4. Si l’adresse du contrat commence par 0x…, que la transaction est réussie et que les logs contiennent un événement Transfer, le transfert a bien eu lieu on-chain : seules les métadonnées du token manquent dans le portefeuille.

**Pistes de solution :**

* Ajoutez manuellement le contrat du token et ses décimales (decimals).
* Il est recommandé aux porteurs de projet de publier et de vérifier le code source du contrat on-chain pour renforcer la confiance des utilisateurs.

### 6. Approbation (approve) et risque de vol

**Symptôme :** une approbation accordée à un contrat ne peut plus être retirée, ou vous craignez un vol.

**Étapes de diagnostic et conseils :** 1. Utilisez Revoke.cash ou Etherscan Token Approvals pour consulter et révoquer les approbations importantes ou inutilisées. 2. N’accordez pas d’approbation unlimited (illimitée) à un contrat que vous ne connaissez pas : privilégiez un quota minimal ou une approbation ponctuelle. 3. Contrôlez régulièrement la liste de vos approbations et révoquez celles à haut risque le cas échéant.

### 7. Le portefeuille affiche « réseau incompatible » ou des paramètres de chaîne erronés

**Symptôme :** MetaMask signale « connecté au mauvais réseau » ou la transaction échoue avec un chain ID non conforme.

**Étapes de diagnostic :** 1. Vérifiez que l’URL RPC et le Chain ID des paramètres réseau du portefeuille correspondent bien à la chaîne visée. 2. Avec un RPC personnalisé, assurez-vous que l’URL RPC, le Chain ID et le symbole saisis concordent. 3. Sur une nouvelle chaîne (Plasma, X Layer…), vérifiez impérativement si un token de gas supplémentaire (OKB, XPL, etc.) est nécessaire.

### 8. Portefeuille matériel (Ledger/Trezor) : problèmes courants

**Symptôme :** la signature reste en attente / l’appareil ne détecte pas la demande de signature.

**Étapes de diagnostic :** 1. Vérifiez que le micrologiciel du portefeuille matériel et l’application de gestion (Ledger Live) sont à jour. 2. Pour connecter le portefeuille matériel, utilisez le logiciel passerelle officiel (Ledger Live ou l’extension de navigateur correspondante). 3. Si la signature est refusée, vérifiez que l’appareil affiche correctement les détails de la transaction (montant, adresse de destination, chaîne). 4. Certains appels de contrat complexes demandent une confirmation manuelle de données supplémentaires sur l’appareil : lisez-les attentivement avant de valider.

### 9. Commandes de secours rapides (utilisateurs avancés)

* Changer de RPC : ajoutez ou basculez vers un nœud stable (Infura/Alchemy/QuickNode) dans les paramètres réseau du portefeuille.
* Réinitialiser le compte MetaMask (efface uniquement l’historique local des transactions, sans supprimer les actifs) : « Settings → Advanced → Reset Account ». Vérifiez impérativement que votre phrase de récupération est sauvegardée avant de réinitialiser.
* Consulter le nonce et remplacer une transaction : repérez le dernier nonce sur l’explorateur de blocs et envoyez une nouvelle transaction au même nonce pour écraser l’ancienne.

**À retenir :** avec GTokenTool, 90 % des problèmes viennent de la **configuration du portefeuille** ou du **réseau**.

{% hint style="success" %}
1. Rechargez la page et changez de réseau.
2. Videz le cache du portefeuille (MetaMask : Settings > Advanced > Reset).
3. Vérifiez le statut du hash de transaction dans l’explorateur.
{% endhint %}

### Erreurs courantes et solutions en un coup d’œil

|                Message d’erreur                |            Cause            |                                Solution                                 |
| :--------------------------------------------: | :-------------------------: | :---------------------------------------------------------------------: |
|                **Out of Gas**                  |    Gas Limit trop basse     |   Augmentez manuellement la Gas Limit au-delà de 500k. GTokenTool applique une valeur sûre par défaut.   |
|            **Nonce Too Low/High**              |      Conflit de nonce       |    Le portefeuille attend la confirmation de la précédente : attendez, ou définissez manuellement le nonce suivant (visible dans l’explorateur).    |
|             **Insufficient Funds**             |     Solde insuffisant       |  Vérifiez le token de gas (BNB/ETH/OKB) et gardez 0.1 unité de marge.   |
|          **Replacement Transaction**           |    Signature en double      |      Annulez la transaction précédente, ou accélérez-la (augmentez la Priority Fee).       |
|     **RPC Error / Network Not Found**          |        RPC hors service     |              Basculez vers une autre ressource RPC de la liste.             |
|               **User Rejected**                |     Signature refusée       |               Vérifiez la fenêtre de confirmation et reconnectez le portefeuille.              |
|         **Contract Deployment Failed**         | Problème dans le code du contrat |        Vérifiez les paramètres (offre totale > 0, aucun caractère spécial). Validez sur le testnet.       |
|               **Low Gas Price**                |  Priority Fee trop faible   |        Augmentez la Priority Fee à 1 Gwei ou plus.       |
|            **Execution Reverted**              |   Logique du contrat en erreur   |           Ouvrez le détail de la transaction ; cas fréquent : le pool de liquidité (LP) n’existe pas.          |
|              **MetaMask Stuck**                |   Bug d’estimation du gas   |         Activez « Advanced Gas » et saisissez les valeurs manuellement.         |

**Toujours bloqué ?** Rejoignez le [groupe Telegram officiel](https://t.me/gtokentool) et envoyez une capture d’écran.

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
