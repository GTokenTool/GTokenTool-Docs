---
description: "Saisissez l’adresse de contrat d’un token existant : ses paramètres sont lus automatiquement, vous les ajustez, puis vous créez un nouveau token indépendant en un clic."
---

# Cloner un token Solana

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/Token/cloneToken)** <!-- tool-cta -->

L’outil de clonage de GTokenTool lit les paramètres d’un token Solana existant (nom, symbole, précision, offre totale, description, logo, etc.) et les préremplit dans le formulaire de création. Vous pouvez les modifier, puis créer un nouveau token en un clic : sans code, et sans risquer les erreurs d’une saisie manuelle champ par champ.

Le résultat est un token entièrement nouveau et indépendant : son adresse de contrat diffère de celle du token d’origine et les deux n’ont aucun lien on-chain. L’outil convient aux équipes et développeurs qui veulent publier rapidement un token du même type, ou faire un prototype ou un test.

## Tutoriel vidéo

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## Prérequis

1. Un ordinateur ou un téléphone.
2. Un portefeuille Solana ([installer Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Les frais de service de la plateforme sont de 0.05 SOL. En ajoutant le loyer des comptes, les frais de réseau et divers frais annexes, prévoyez plus de 0.05 SOL sur le portefeuille, soit environ 0.15 SOL ; le montant exact est celui affiché sur la page avant l’envoi.
4. L’adresse de contrat du token à cloner (une adresse de token Solana valide).
5. Une connexion stable. En cas d’échec, changez de réseau ou activez le mode global d’un VPN.

## Étapes

### 1. Connecter le portefeuille

Ouvrez la page de clonage : [https://sol.gtokentool.com/zh-CN/Token/cloneToken](https://sol.gtokentool.com/zh-CN/Token/cloneToken)

La langue se change en haut à droite. Sélectionnez le nœud **Main**, puis cliquez sur la connexion et confirmez dans le portefeuille. Les captures ci-dessous utilisent le testnet ; pour une opération réelle, choisissez Main.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-19.png" alt=""><figcaption><p>Connecter le portefeuille et choisir le réseau</p></figcaption></figure>

### 2. Saisir l’adresse de contrat du token à cloner

Collez l’adresse de contrat du token à cloner dans le champ.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-56.png" alt=""><figcaption><p>Saisir l’adresse du token</p></figcaption></figure>

Si vous ne connaissez pas encore l’adresse du contrat, cherchez-la sur une plateforme de cours ou dans l’explorateur. Voici où la trouver sur quelques plateformes courantes :

AVE ([https://ave.ai](https://ave.ai)) :

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>Page AVE</p></figcaption></figure>

Dexscreener ([https://dexscreener.com](https://dexscreener.com)) :

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>Page Dexscreener</p></figcaption></figure>

GMGN ([https://gmgn.ai](https://gmgn.ai)) :

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>Page GMGN</p></figcaption></figure>

PUMP ([https://pump.fun](https://pump.fun)) :

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>Page PUMP</p></figcaption></figure>

### 3. Vérifier les informations lues

Dès l’adresse saisie, l’outil lit les informations du token d’origine et les préremplit : nom complet, symbole, précision, offre totale, description et logo. Vérifiez le résultat et assurez-vous qu’il s’agit bien du token à cloner.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Consulter les informations du token</p></figcaption></figure>

### 4. Modifier les informations et les autorités

Ajustez les champs selon vos besoins, par exemple en changeant le nom complet ou en important un nouveau logo (1000×1000 pixels conseillés, formats png, jpg et gif ; si l’import échoue, changez de réseau). Laissez tels quels les champs que vous ne souhaitez pas modifier.

Choisissez ensuite, dans la configuration des autorités, si vous renoncez aux autorités de mise à jour, de gel et de mint. Leur signification est la même que pour une création classique : voir « Options avancées » dans [Créer un token Solana en un clic](token-creation.md).

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Modifier les informations du token</p></figcaption></figure>

### 5. Envoyer pour finaliser le clonage

Après vérification, envoyez le formulaire. Quand le portefeuille affiche la transaction, cliquez sur « `Confirm` ». À la fin, une fenêtre affiche l’adresse du nouveau token.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>Confirmation dans le portefeuille</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>Affichage de l’adresse du contrat du token</p></figcaption></figure>

## Résultat et points importants

* Si la fenêtre affiche l’adresse du nouveau token et que vous le retrouvez dans « Gérer les tokens », le clonage est terminé.
* L’adresse de contrat du nouveau token diffère de celle du token d’origine : c’est un token totalement indépendant.
* Renoncer à une autorité est irréversible : vérifiez la configuration avant d’envoyer le formulaire.

## Questions fréquentes

### Q : Le nouveau token aura-t-il la même adresse de contrat (CA) ?

**R :** Non. Sur Solana, chaque token reçoit une adresse de contrat (Mint Address) unique, dérivée d’une paire de clés spécifique. Même avec des métadonnées identiques, le token cloné obtient une adresse entièrement nouvelle : c’est un projet indépendant, sans lien d’actifs on-chain avec l’original.

### Q : Combien coûte le clonage d’un token ?

**R :** La tarification est identique à une création classique : 0.05 SOL de frais de service. S’y ajoutent les frais de réseau Solana et le loyer des comptes, donc prévoyez plus de 0.05 SOL sur le portefeuille ; le montant exact est celui affiché sur la page avant l’envoi.

### Q : Peut-on cloner un token Token-2022 ?

**R :** Oui. L’outil copie principalement les métadonnées du token SPL, et les tokens Token-2022 sont également pris en charge.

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
