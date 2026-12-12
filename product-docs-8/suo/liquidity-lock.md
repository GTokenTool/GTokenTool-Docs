---
description: "Verrouiller les jetons LP d’un pool DEX, afficher publiquement votre engagement de liquidité et les récupérer à l’échéance."
---

# Verrouiller la liquidité (LP Lock)

**[Ouvrir l'outil](https://www.gtokentool.com/fr/lplock?chainId=56)** <!-- tool-cta -->

Verrouiller la liquidité revient à verrouiller les jetons LP du DEX (les jetons de liquidité). Une fois les jetons LP bloqués, personne ne peut retirer le pool avant le déverrouillage : l’équipe peut ainsi afficher publiquement son engagement de liquidité auprès de la communauté.

Ce sont les jetons LP eux-mêmes qui sont verrouillés, pas les deux actifs du pool ; pendant le verrouillage, les utilisateurs peuvent continuer à acheter et à vendre normalement, seule la liquidité ne peut pas être retirée.



## Prérequis

1. Un portefeuille EVM ([tutoriel d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), avec le token natif nécessaire pour payer le gas.
2. Un pool de liquidité déjà créé et les jetons LP correspondants.
3. Une date de déverrouillage future.

{% hint style="warning" %}
Si le token applique une taxe de transfert, des dividendes (y compris des dividendes LP) ou un plafond de détention par adresse, ajoutez d’abord l’adresse du contrat de verrouillage du réseau concerné à la liste blanche ou à la liste d’exclusion. Sinon, le transfert de verrouillage peut être taxé, les dividendes peuvent être anormaux, ou le verrouillage peut échouer à cause du plafond de détention par adresse.
{% endhint %}

## Étapes

### 1. Connecter le portefeuille et choisir le réseau

Ouvrez [https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56), connectez le portefeuille et choisissez le réseau.

Si vous arrivez par l’entrée Liquidité de la console du token, l’adresse des jetons LP du pool en cours est préremplie : vous pouvez passer directement à l’étape 3.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Choisir Injected lors de la connexion du portefeuille</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-lplock-form.png" alt=""><figcaption><p>Choisir la paire et résoudre l’adresse des jetons LP</p></figcaption></figure>

### 2. Résoudre l’adresse des jetons LP

* **Route DEX** : choisissez le DEX utilisé lors de la création de la liquidité, par exemple PancakeSwap V2.
* **Adresse du token / adresse des tokens de la paire** : saisissez les deux tokens de la paire. Vous pouvez choisir directement un token de base courant ou coller n’importe quelle adresse de token.
* Cliquez sur `Résoudre l’adresse LP` : la page déduit l’adresse des jetons LP depuis la factory du DEX sélectionné et affiche le nom et la précision.

Vous pouvez aussi passer en mode manuel et saisir directement l’adresse du contrat des jetons LP.

### 3. Renseigner les paramètres de verrouillage

* **Quantité verrouillée (jetons LP)** : la quantité de jetons LP à verrouiller, sans dépasser le solde du portefeuille.
* **Date de déverrouillage** : obligatoirement dans le futur.
* **Nom du verrou** : inscrit dans le contrat, facultatif, par exemple « Liquidité verrouillée 2 ans ».

<figure><img src="../.gitbook/assets/en-lock2-lp-form-2026-12.png" alt=""><figcaption><p>Choisir la paire, résoudre l’adresse LP et renseigner les paramètres de verrouillage</p></figcaption></figure>

### 4. Envoyer

Le premier verrouillage nécessite d’approuver les jetons LP auprès du contrat de verrouillage ; si l’approbation existante est suffisante, cette étape est ignorée.

Cliquez sur `Confirmer le verrouillage de la liquidité` et effectuez l’approbation puis la transaction de verrouillage dans le portefeuille. En cas de succès, le verrou LP apparaît dans [Mes verrouillages](https://www.gtokentool.com/lockrecords?chainId=56).

<figure><img src="../.gitbook/assets/en-lock2-lp-submit-2026-12.png" alt=""><figcaption><p>Après vérification, cliquer sur « Envoyer », puis approuver et verrouiller dans le portefeuille</p></figcaption></figure>

## Résultat et points importants

* Dans [Mes verrouillages](https://www.gtokentool.com/lockrecords?chainId=56), les verrous de tokens et les verrous LP sont listés ensemble : vous pouvez consulter la quantité verrouillée, la quantité déverrouillée, la date de déverrouillage et le statut.
* À l’échéance, cliquez sur `Déverrouiller` pour récupérer les jetons LP.
* Avant l’échéance, vous pouvez `Prolonger le verrou` ou `Ajouter des tokens` ; le contrat ne permet pas de réduire la quantité verrouillée.
* Le verrouillage n’affecte pas les échanges : les utilisateurs peuvent toujours acheter et vendre, seule la liquidité verrouillée ne peut pas être retirée avant le déverrouillage.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Après la création, le verrou est visible dans « Mes verrouillages »</p></figcaption></figure>

## Questions fréquentes

### Q : Verrouille-t-on des tokens ou du BNB ?

**R :** Des jetons LP. Ils représentent votre part du pool : les verrouiller revient à verrouiller la proportion de liquidité correspondante.

### Q : Le verrouillage de la liquidité gêne-t-il les échanges des utilisateurs ?

**R :** Non. Les utilisateurs peuvent toujours acheter et vendre ; l’équipe ne peut simplement pas retirer la part de liquidité verrouillée avant le déverrouillage.

### Q : Peut-on déverrouiller avant l’échéance ?

**R :** Non. La date de déverrouillage est inscrite dans le contrat : aucun retrait anticipé n’est possible.

### Q : Peut-on modifier la durée du verrouillage ?

**R :** Elle peut être prolongée, jamais raccourcie. Dans « Mes verrouillages », cliquez sur « Prolonger le verrou ».

### Q : Pourquoi l’adresse LP ne se résout-elle pas ?

**R :** Vérifiez d’abord que le DEX est correct, que les deux adresses de tokens sont bonnes et que la liquidité de cette paire a bien été créée sur ce DEX. En cas d’échec, vous pouvez aussi saisir manuellement l’adresse des jetons LP.

### Q : Que faire si j’ai oublié la date de déverrouillage ?

**R :** Connectez le portefeuille utilisé pour le verrouillage et ouvrez [Mes verrouillages](https://www.gtokentool.com/lockrecords?chainId=56) : chaque entrée affiche la date de déverrouillage et son statut actuel.

## Se connecter à GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Le prix des actifs virtuels est très volatil ; négocier des actifs virtuels comporte un risque important. **Investissez avec prudence.**
