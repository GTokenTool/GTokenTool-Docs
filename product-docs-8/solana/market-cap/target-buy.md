---
description: "Achetez un token directement sur des adresses de portefeuille indiquées : les tokens ne passent pas d’abord par le portefeuille de financement."
---

# Achat ciblé

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/airdropSection/buyToDesignatedAddress)** <!-- tool-cta -->

L’achat ciblé achète le token directement sur les adresses de portefeuille que vous indiquez, une par ligne ; les tokens ne passent pas d’abord par le portefeuille de financement. Le paiement se fait en SOL, USDC ou USDT et vous choisissez la plateforme de trading. Chaque achat coûte 0.001 SOL de frais de service, inscrits dans la transaction d’achat correspondante. Après une tentative sur chaque adresse de la liste, l’exécution s’arrête automatiquement.

## Prérequis

1. Un ordinateur ou un téléphone avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. L’adresse du token à acheter et les adresses de portefeuille destinataires (une par ligne).
3. Un portefeuille de financement. Sur cette page, il s’importe par « clé privée » dans « Portefeuille de financement » ; il n’existe pas de bouton « import local ». Ne transmettez votre clé privée à personne et ne l’exposez jamais dans une conversation ou une capture d’écran. Cet article ne montre aucun champ de clé privée rempli.
4. Dans le portefeuille de financement : assez du token de paiement (le SOL par défaut à l’ouverture de la page, ou USDC / USDT) et assez de SOL pour les 0.001 SOL de frais de service, les frais de réseau et le rent de création du compte de token lorsque l’adresse destinataire n’en a pas encore.
5. L’ancienne adresse `https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress` redirige vers l’entrée actuelle.

## Étapes

### 1. Ouvrir la page d’achat ciblé et vérifier le réseau

Ouvrez la page d’achat ciblé : [https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress](https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress)

Cliquez sur **Connect** en haut à droite pour connecter le portefeuille, puis vérifiez que le réseau est **Solana Mainnet** et la langue, le chinois. Les captures de cet article montrent l’état vide, portefeuille non connecté.

<figure><img src="../../.gitbook/assets/en-solal-tb-enter.png" alt="Page d’achat ciblé, Connect et Solana Mainnet en haut à droite"><figcaption><p>Ouvrez la page d’achat ciblé, connectez le portefeuille et vérifiez le réseau Solana Mainnet</p></figcaption></figure>

### 2. Renseigner « Token à acheter », choisir le token de paiement et le DEX

Dans « 01 Token à acheter », saisissez l’adresse du token dans le champ « Token à acheter » ; le texte indicatif est « Saisissez l’adresse du token ».

Tokens de paiement disponibles : SOL natif (par défaut à l’ouverture de la page), stablecoin USDC, stablecoin USDT.

À l’ouverture de la page, « Choix du DEX » est sur Raydium CLMM. Le menu compte 10 entrées, dans cet ordre : Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, site officiel Pump, PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca. L’aide intégrée peut écrire Pump.fun ou Boop.fun ; les étapes se réfèrent aux libellés du menu. Après avoir sélectionné un DEX, « Route de transaction actuelle » affiche le chemin du token de paiement vers le « token cible », avec le badge de la plateforme correspondante.

L’aide intégrée précise que le slippage est fixé à 10 % (1000 bps). Cette page ne propose aucun champ de slippage modifiable.

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-top.png" alt="Token de paiement et choix du DEX, première partie du menu"><figcaption><p>Token de paiement : SOL par défaut ; choix du DEX : Raydium CLMM par défaut. La première partie du menu comprend Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk et le site officiel Pump</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-bottom.png" alt="Seconde partie du menu Choix du DEX"><figcaption><p>La seconde partie du menu comprend PumpFun Swap, BoopFun, Moonit, Meteora (Believe) et Orca</p></figcaption></figure>

### 3. Importer le portefeuille de financement

Dans « 02 Portefeuille de financement », le champ s’appelle « clé privée » ; l’état vide affiche le badge « non importé » et le texte indicatif « Saisissez une clé privée au format Base58 ». Le bouton « Lire le portefeuille », à droite, reste indisponible tant que rien n’est importé. Une fois l’import réussi, vous pouvez consulter l’adresse du portefeuille, le solde SOL et le solde TOKEN.

Ne saisissez votre clé privée que sur la page officielle et ne la transmettez à personne. Les captures de cet article restent à l’état non importé et ne montrent aucune clé privée.

Tous les frais sont payés par le portefeuille de financement : les 0.001 SOL de frais de service par achat, les frais de réseau et le rent lorsque l’adresse destinataire n’a pas encore de compte de token.

<figure><img src="../../.gitbook/assets/en-solal-tb-funding-wallet.png" alt="Portefeuille de financement : clé privée, non importé, lire le portefeuille"><figcaption><p>Le portefeuille de financement s’importe par « clé privée ». Tant que rien n’est importé, « non importé » s’affiche et « Lire le portefeuille » reste indisponible</p></figcaption></figure>

### 4. Saisir les adresses de portefeuille qui doivent recevoir le token

Dans « 03 Paramètres d’achat », renseignez les adresses destinataires dans « Adresses de portefeuille à créditer » ; le texte indicatif est « Une adresse de portefeuille par ligne ». En dessous s’affiche « une adresse de portefeuille par ligne · nombre d’adresses après dédoublonnage », avec 0 à l’état vide.

<figure><img src="../../.gitbook/assets/en-solal-tb-receivers.png" alt="Adresses de portefeuille à créditer, état vide"><figcaption><p>Saisissez une adresse destinataire par ligne ; le nombre d’adresses après dédoublonnage s’affiche en dessous</p></figcaption></figure>

### 5. Définir le montant d’achat

Par défaut, « Montant d’achat · aléatoire » est désactivé et le champ unique « Montant d’achat » est à 0.00001 SOL (valeur fixe). Modifiez ce montant selon vos besoins réels, sauf si vous voulez vraiment acheter aussi peu.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-default.png" alt="Montant d’achat fixe par défaut : 0.00001 SOL"><figcaption><p>Par défaut, « Montant d’achat · aléatoire » est désactivé et « Montant d’achat » vaut 0.00001 SOL</p></figcaption></figure>

Pour un montant aléatoire, activez « Montant d’achat · aléatoire » et renseignez « minimum » et « maximum ». L’aide intégrée précise que le montant aléatoire n’est tiré qu’une fois : toutes les adresses de ce cycle utilisent la même valeur ; pour une quantité précise, utilisez un montant fixe.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-random.png" alt="Minimum et maximum après activation de Montant d’achat · aléatoire"><figcaption><p>Après avoir activé « Montant d’achat · aléatoire », renseignez le minimum et le maximum</p></figcaption></figure>

### 6. Cliquer sur « Démarrer » et consulter le journal d’exécution

Dans « 04 Paramètres d’exécution », le bouton est « Démarrer » au repos et « Frais 0.001 SOL » s’affiche à droite. Les colonnes du « Journal d’exécution » sont : #, heure, adresse du portefeuille, HASH. L’état vide indique : « Chaque exécution apparaîtra ici avec le portefeuille, l’heure et le hash de transaction. »

Après avoir cliqué sur « Démarrer », les adresses sont achetées l’une après l’autre, dans l’ordre. L’exécution s’arrête automatiquement après la dernière adresse ; l’aide intégrée précise qu’il est aussi possible d’arrêter en cours de route. Une ligne en échec est enregistrée dans le journal, puis le traitement passe à l’adresse suivante. Gardez la page ouverte jusqu’à la fin de la tâche. Cet article ne contient aucune capture de résultat.

<figure><img src="../../.gitbook/assets/en-solal-tb-execution.png" alt="Paramètres d’exécution : Démarrer, frais 0.001 SOL, journal vide"><figcaption><p>Cliquez sur « Démarrer ». Frais : 0.001 SOL ; à l’état vide, le journal d’exécution affiche un texte d’explication</p></figcaption></figure>

## Résultat et points importants

* Les tokens sont achetés directement sur les adresses destinataires que vous listez ; ils ne transitent pas par le portefeuille de financement.
* Chaque achat coûte 0.001 SOL de frais de service, inscrits dans la transaction d’achat ; s’y ajoutent les frais de réseau Solana. Lorsque l’adresse destinataire n’a pas encore de compte de token, le rent de création du compte est également payé par le portefeuille de financement.
* Le slippage est fixé à 10 % (1000 bps) et ne peut pas être modifié sur cette page.
* Ne transmettez la clé privée du portefeuille de financement à personne et ne l’exposez jamais dans une capture d’écran.
* Gardez la page ouverte pendant toute la tâche. Chaque transaction est une vraie transaction on-chain.

## Questions fréquentes

### Q: Comment l’achat ciblé est-il facturé ?

**A:** Chaque achat coûte 0.001 SOL de frais de service, inscrits dans la transaction d’achat. S’y ajoutent les frais de réseau Solana ; lorsque l’adresse destinataire n’a pas encore de compte de token, le rent de création du compte est payé par le portefeuille de financement.

### Q: Quels tokens de paiement et quels DEX sont pris en charge ?

**A:** Le token de paiement est le SOL, l’USDC ou l’USDT, avec le SOL par défaut à l’ouverture de la page. Les libellés du menu de choix du DEX sont : Raydium AMM, Raydium CPMM, Raydium CLMM (par défaut), Bonk, site officiel Pump, PumpFun Swap, BoopFun, Moonit, Meteora (Believe) et Orca. Le slippage est fixé à 10 %.

### Q: Y a-t-il un bouton « import local » sur la page ?

**A:** Non. Dans la zone du portefeuille de financement, on voit « clé privée », le badge « non importé », le texte indicatif « Saisissez une clé privée au format Base58 » et « Lire le portefeuille », indisponible tant que rien n’est importé.

### Q: Avec un montant aléatoire, chaque adresse reçoit-elle un montant différent ?

**A:** Non. La fourchette n’est tirée qu’une fois, avant le premier achat, et toutes les adresses de ce cycle utilisent cette valeur. Pour une quantité précise, utilisez un montant fixe.

### Q: Que se passe-t-il si une adresse échoue ?

**A:** Cette ligne est marquée en échec dans le journal, puis le traitement passe à l’adresse suivante. Le cycle se termine après la dernière adresse, ou lorsque vous l’arrêtez en cours de route.

### Q: La clé privée du portefeuille de financement est-elle envoyée sur un serveur ?

**A:** Ne la saisissez que sur la page officielle. Ne transmettez votre clé privée à personne. Cet article ne montre aucun champ de clé privée rempli.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
