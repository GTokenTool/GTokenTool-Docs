---
description: "Surveillez les ordres d’achat d’un token donné et vendez automatiquement selon vos règles."
---

# Bot de copy-sell Solana

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/market/followUpSell)** <!-- tool-cta -->

Le bot de copy-sell surveille les ordres d’achat des tokens Solana que vous avez choisis et exécute des ventes selon vos règles. Vous pouvez confier tous les tokens sélectionnés à un seul portefeuille, ou associer les portefeuilles aux tokens dans l’ordre. Une fois lancé, gardez la page ouverte.

## Prérequis

1. Un ordinateur ou un téléphone avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. L’adresse du token à surveiller. Sur cette page, la route de pool de liquidité des « Règles de vente » est RAYDIUM CLMM (prise en charge actuelle) et le token de base est l’USDC.
3. Un portefeuille pour exécuter les ventes, à importer dans « Portefeuille d’exécution ». La page indique « session locale · clés non gardées ». Ne transmettez votre clé privée à personne et ne l’exposez jamais dans une conversation ou une capture d’écran.
4. Dans le portefeuille d’exécution : assez de SOL (frais de réseau et frais de priorité), les tokens à vendre et un peu d’USDC.
5. Pour recevoir les résultats de vente sur Telegram, préparez d’abord l’ID du groupe en suivant [Configurer les alertes de copy-sell](set-up-follow-up-selling-broadcasts-tutorial.md).
6. La page affiche 5 % de frais de vente.

## Étapes

### 1. Ouvrir la page du bot de copy-sell et connecter le portefeuille

Ouvrez la page du bot de copy-sell : [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Cliquez sur **Connect** en haut à droite pour connecter le portefeuille et vérifiez que le réseau est **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="Page du bot de copy-sell, Connect et Solana Mainnet en haut à droite"><figcaption><p>Ouvrez la page du bot de copy-sell, connectez le portefeuille et vérifiez le réseau Solana Mainnet</p></figcaption></figure>

### 2. Choisir le mode de suivi et ajouter des tokens

Dans « Tokens suivis », choisissez le mode. La page sélectionne par défaut « suivi plusieurs vers plusieurs » : chaque portefeuille correspond à un token, le 1er portefeuille au 1er token, et ainsi de suite. Avec « suivi un vers plusieurs », un seul portefeuille suffit pour surveiller tous les tokens sélectionnés.

Tant qu’il n’y a aucun token, la liste affiche « Aucun token pour l’instant. Ajoutez une adresse de token pour créer votre premier suivi. »

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="Tokens suivis : suivi un vers plusieurs et plusieurs vers plusieurs, liste vide"><figcaption><p>Choisissez « suivi un vers plusieurs » ou « suivi plusieurs vers plusieurs », puis ajoutez des tokens</p></figcaption></figure>

Cliquez sur « + Ajouter un token » et, dans la fenêtre « Ajouter un suivi de token », saisissez les adresses selon « Saisissez l’adresse du token, une par ligne ». Le bas de la fenêtre affiche le nombre d’adresses après dédoublonnage. Vous pouvez cliquer sur « Vider » pour recommencer, ou sur « Confirmer » pour ajouter.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Fenêtre Ajouter un suivi de token"><figcaption><p>Saisissez l’adresse du token, une par ligne, puis confirmez pour ajouter</p></figcaption></figure>

### 3. Définir les règles de vente

Dans « Règles de vente », la route de pool de liquidité est actuellement RAYDIUM CLMM, marquée « prise en charge actuelle » ; le token de base est l’USDC.

« Filtrer par taille d’ordre d’achat » et « Liquider puis poursuivre le copy-sell » s’activent selon vos besoins. Une fois « Filtrer par taille d’ordre d’achat » activé, vous pouvez renseigner « Montant USDC minimum » et « Quantité de tokens minimum » ; laissez vide pour ne pas limiter. Une fois « Liquider puis poursuivre le copy-sell » activé, vous pouvez renseigner un « Seuil USDC » : au seuil atteint, la position est d’abord vendue en totalité, puis le bot continue de suivre les ordres d’achat suivants. Sans filtre, chaque ordre d’achat détecté est suivi.

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="Règles de vente : RAYDIUM CLMM, token de base USDC"><figcaption><p>Règles de vente : route de pool de liquidité RAYDIUM CLMM, token de base USDC</p></figcaption></figure>

### 4. Configurer les notifications Telegram (facultatif)

« Notifications et infrastructure » est facultatif : le suivi fonctionne même sans rien remplir. Sur la page de copy-sell, « Notification Telegram » est activée par défaut. Saisissez l’ID de votre groupe Telegram dans « ID du groupe » ; le texte indicatif est « Saisissez l’ID de votre groupe Telegram ». Pour obtenir l’ID du groupe et inviter le bot d’alerte, voir [Configurer les alertes de copy-sell](set-up-follow-up-selling-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Notification Telegram et ID du groupe"><figcaption><p>La page de copy-sell active la notification Telegram par défaut ; renseignez l’ID du groupe dans « ID du groupe »</p></figcaption></figure>

### 5. Importer le portefeuille d’exécution

Dans « Portefeuille d’exécution », cliquez sur « Importer un portefeuille ». Vous disposez aussi de « Actualiser les portefeuilles », « Tout supprimer », ainsi que « Transférer » et « Collecter ». Les colonnes du tableau sont : #, adresse, solde SOL, solde USDC, actions. L’état vide indique : aucun portefeuille importé, cliquez sur « Importer un portefeuille » pour en ajouter. La page précise : « Importez selon vos besoins, les portefeuilles en double sont acceptés. »

Cliquez sur « Actualiser les portefeuilles » avant chaque utilisation pour voir les soldes à jour. Ne collez jamais de clé privée dans un tutoriel ou une conversation.

En mode un vers plusieurs, un portefeuille surveille tous les tokens sélectionnés. En mode plusieurs vers plusieurs, le 1er portefeuille correspond au 1er token ; la FAQ de la page exige que le nombre de portefeuilles cochés soit identique au nombre de tokens sélectionnés, et la notice précise qu’il ne peut pas le dépasser.

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="Portefeuille d’exécution, état vide"><figcaption><p>Importez le portefeuille d’exécution. La liste reste vide tant que rien n’est importé</p></figcaption></figure>

### 6. Vérifier les contrôles avant démarrage, puis lancer

Dans « Démarrer le suivi », consultez les « Contrôles avant démarrage ». Tant que tout n’est pas prêt, les messages s’affichent séparément : « sélectionnez au moins un » token, « importez un portefeuille » pour la correspondance des portefeuilles, et côté règles de vente « chaque ordre d’achat détecté ». Une fois les contrôles validés, cliquez sur « Démarrer les tokens non suivis ». Pour arrêter, cliquez sur « Arrêter la sélection ».

Tant que les tokens et les portefeuilles ne sont pas prêts, « Démarrer les tokens non suivis » reste indisponible.

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="Contrôles avant démarrage, Démarrer les tokens non suivis, Arrêter la sélection"><figcaption><p>Après avoir vérifié les contrôles avant démarrage, cliquez sur « Démarrer les tokens non suivis »</p></figcaption></figure>

### 7. Garder la page ouverte et consulter le journal d’exécution

Une fois le suivi lancé, gardez la page ouverte. Sans événement, le journal d’exécution affiche : « Aucun événement. Une fois le suivi lancé, les ordres d’achat détectés, les ventes et les liens de transaction s’afficheront ici. » Utilisez « Vider le journal » pour effacer l’historique. Sous le journal figurent « frais de vente · 5 % » et « session locale · clés non gardées ».

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="Journal d’exécution vide, frais de vente 5 % en bas"><figcaption><p>Journal d’exécution. En bas : frais de vente 5 %, session locale et clés non gardées</p></figcaption></figure>

Si les alertes Telegram sont configurées, le groupe reçoit aussi les messages de vente. La capture ci-dessous sert uniquement à illustrer le format du message, pas le résultat de cette procédure.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Exemple de message de vente Telegram"><figcaption><p>Exemple de format d’alerte Telegram (pas le résultat de cette procédure)</p></figcaption></figure>

## Résultat et points importants

* Chaque vente est une vraie transaction on-chain. Avant de lancer, vérifiez le mode de suivi, les règles de vente, les seuils et la correspondance des portefeuilles.
* Pendant l’exécution, la page doit rester ouverte, sinon le suivi peut s’interrompre.
* Les frais de vente sont de 5 %.
* La correspondance des portefeuilles diffère entre le mode un vers plusieurs et le mode plusieurs vers plusieurs : confirmez le mode actif avant d’importer ou de cocher des portefeuilles.

## Questions fréquentes

### Q: Comment le bot de copy-sell facture-t-il ?

**A:** La page affiche 5 % de frais de service (frais de vente 5 %).

### Q: Quels portefeuilles le bot utilise-t-il ?

**A:** En mode un vers plusieurs, un portefeuille surveille tous les tokens sélectionnés ; en mode plusieurs vers plusieurs, le 1er portefeuille correspond au 1er token et le nombre de portefeuilles cochés doit être identique au nombre de tokens sélectionnés.

### Q: Le bot vend-il automatiquement ?

**A:** Oui. Dès que les règles de vente actuelles se déclenchent, le bot exécute la vente. Chaque vente étant une vraie transaction on-chain, vérifiez les conditions de déclenchement, les seuils et la correspondance des portefeuilles avant de lancer.

### Q: Quels pools sont pris en charge ?

**A:** Dans les « Règles de vente » actuelles, la route de pool de liquidité est RAYDIUM CLMM (prise en charge actuelle) et le token de base est l’USDC.

### Q: Comment configurer les alertes Telegram ?

**A:** Voir [Configurer les alertes de copy-sell](set-up-follow-up-selling-broadcasts-tutorial.md). Sur cette page, activez « Notification Telegram » et saisissez l’ID du groupe.

### Q: La plateforme conserve-t-elle ma clé privée ?

**A:** La page indique « session locale · clés non gardées ». Ne manipulez que dans « Importer un portefeuille » sur la page officielle et ne transmettez votre clé privée à personne.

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
