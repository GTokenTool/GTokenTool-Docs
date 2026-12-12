---
description: "Surveillez les ordres d’achat d’un token selon vos règles et déclenchez une alerte Telegram ou un gel automatique."
---

# Auto-freeze Solana

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/market/autoFreeze)** <!-- tool-cta -->

L’auto-freeze surveille les tokens Solana que vous choisissez et traite les comptes de détention qui remplissent vos conditions ; il peut aussi envoyer d’abord une alerte Telegram et vous laisser confirmer. Vous pouvez confier toute la file de tokens à un seul portefeuille, ou associer les portefeuilles aux tokens dans l’ordre. Une fois lancé, gardez la page ouverte.

## Prérequis

1. Un ordinateur ou un téléphone avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. L’adresse du token à surveiller.
3. Un portefeuille pour exécuter le gel, à importer dans « Portefeuille d’exécution du gel ». Ne transmettez votre clé privée à personne et ne l’exposez jamais dans une conversation ou une capture d’écran.
4. Dans le portefeuille de suivi : assez de SOL et de tokens, plus un peu d’USDC. La rubrique « Description » précise que seuls les pools de liquidité USDC de Raydium CLMM peuvent actuellement être ajoutés et suivis.
5. Pour recevoir les alertes Telegram, préparez d’abord l’ID du groupe en suivant [Configurer les alertes d’auto-freeze](set-up-auto-freeze-broadcasts-tutorial.md). Sur cette page, « Notification Telegram » est désactivée par défaut et doit être activée manuellement.
6. La page affiche 5 % de frais ; les frais de réseau et de priorité Solana sont facturés en plus.

## Étapes

### 1. Ouvrir la page d’auto-freeze et connecter le portefeuille

Ouvrez la page d’auto-freeze : [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Cliquez sur **Connect** en haut à droite pour connecter le portefeuille et vérifiez que le réseau est **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/autofreeze-enter.png" alt="Page d’auto-freeze, Connect et Solana Mainnet en haut à droite"><figcaption><p>Ouvrez la page d’auto-freeze, connectez le portefeuille et vérifiez le réseau Solana Mainnet</p></figcaption></figure>

### 2. Choisir le mode de suivi

Dans « Paramètres de suivi », choisissez le mode. La page sélectionne par défaut « suivi un vers plusieurs » et précise qu’un seul portefeuille suffit pour surveiller tous les tokens sélectionnés. Avec « suivi plusieurs vers plusieurs », chaque portefeuille correspond à un token : le 1er portefeuille au 1er token, et ainsi de suite. Choisissez « un vers plusieurs » si tous les tokens partagent un même portefeuille de signature ; choisissez « plusieurs vers plusieurs » si chaque token exige son propre portefeuille.

<figure><img src="../../.gitbook/assets/b2-autofreeze-monitor-settings.png" alt="Paramètres de suivi : un vers plusieurs, gel automatique, mise en suivi automatique, paramètres avancés"><figcaption><p>« suivi un vers plusieurs » par défaut. Le gel automatique et la mise en suivi automatique sont désactivés par défaut</p></figcaption></figure>

### 3. Activer si besoin « gel automatique » et « mise en suivi automatique »

« Gel automatique » est désactivé par défaut ; la description indique : gel semi-automatique via un bot TG par défaut.

« Mise en suivi automatique » est désactivée par défaut ; la description indique : à utiliser avec le market making automatisé. Une fois activée, les informations du token sont synchronisées et le suivi est mis en place automatiquement, sans exécution manuelle ; il est conseillé de vider la liste de tokens avant utilisation. Si vous n’utilisez pas le market making automatisé associé, laissez cette option désactivée.

Le gel automatique et les alertes Telegram sont deux interrupteurs indépendants : vous pouvez n’en activer qu’un, ou les deux.

### 4. Déplier si besoin « Paramètres avancés » (facultatif)

« Paramètres avancés » est marqué comme facultatif et replié par défaut. Une fois déplié, vous pouvez régler les notifications, les conditions de déclenchement et la liste blanche.

**Notification Telegram :** désactivée par défaut sur cette page. Une fois activée, « ID du groupe » apparaît, avec le texte indicatif « Saisissez l’ID de votre groupe Telegram ». Pour obtenir l’ID du groupe et inviter le bot d’alerte, voir [Configurer les alertes d’auto-freeze](set-up-auto-freeze-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Notification Telegram et ID du groupe une fois activés"><figcaption><p>Sur cette page, la notification Telegram est désactivée par défaut ; activez-la puis renseignez « ID du groupe »</p></figcaption></figure>

**Conditions de déclenchement :** tout est déclenché par défaut. « Filtrer par taille d’ordre d’achat » est désactivé par défaut. Une fois activé, « Quantité d’achat SOL ≥ » et « Quantité d’achat TOKEN ≥ » apparaissent, avec le texte indicatif « laissez vide pour ne pas définir cette condition ». Il n’y a pas de champ USDC ici.

<figure><img src="../../.gitbook/assets/b4-autofreeze-trigger-fields.png" alt="Filtrer par taille d’ordre d’achat : quantité d’achat SOL et quantité d’achat TOKEN"><figcaption><p>Après avoir activé « Filtrer par taille d’ordre d’achat », définissez la condition sur la quantité d’achat en SOL ou en TOKEN</p></figcaption></figure>

**Liste blanche de gel :** les adresses ajoutées ne sont jamais gelées. Une fois l’option activée, saisissez les adresses selon « une adresse de portefeuille par ligne ».

<figure><img src="../../.gitbook/assets/b5-autofreeze-whitelist-empty.png" alt="Liste blanche de gel, texte indicatif une adresse de portefeuille par ligne"><figcaption><p>Liste blanche de gel : une adresse de portefeuille par ligne</p></figcaption></figure>

**Choix du DEX / route de pool de liquidité :** la valeur par défaut est PumpFun Swap ; le menu propose actuellement Raydium CLMM et PumpFun Swap. La rubrique « Description » de la page indique pour sa part : « Seuls les pools de liquidité USDC de Raydium CLMM peuvent actuellement être ajoutés et suivis ; assurez-vous que le portefeuille de suivi dispose de assez de SOL et de tokens, et d’un peu d’USDC. » ainsi que « Pour compléter des tokens, désactivez d’abord le suivi. Si la désactivation échoue, actualisez la page. » Le menu propose PumpFun Swap alors que la description ne mentionne que Raydium CLMM. Fiez-vous au pool que vous voulez réellement surveiller, sélectionnez le DEX correspondant sur la page et tenez compte des indications de la « Description ».

<figure><img src="../../.gitbook/assets/b6-autofreeze-dex-dropdown.png" alt="Menu de choix du DEX : Raydium CLMM et PumpFun Swap"><figcaption><p>Le choix du DEX propose actuellement Raydium CLMM et PumpFun Swap, avec PumpFun Swap par défaut</p></figcaption></figure>

### 5. Ajouter des tokens à la file

La « File de tokens » propose « Ajouter un token », « Supprimer la sélection », « Exécuter la sélection » et « Arrêter la sélection ». Les colonnes du tableau sont : adresse du token, ordres d’achat détectés, statut. Quand la file est vide, le message indique : aucun token dans la file, ajoutez-en ou importez-en par lots ; saisissez l’adresse du token, une par ligne.

Après un clic sur « Ajouter un token » ou « + Ajouter un token », la fenêtre « Ajouter un suivi de token » est identique à celle de la page de copy-sell : saisissez l’adresse du token, une par ligne, le nombre d’adresses après dédoublonnage s’affiche en bas, avec « Vider » ou « Confirmer ».

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Fenêtre Ajouter un suivi de token"><figcaption><p>Ajoutez un token à la file, une adresse par ligne</p></figcaption></figure>

Pour compléter des tokens, désactivez d’abord le suivi. Si la désactivation échoue, actualisez la page.

### 6. Importer le portefeuille d’exécution du gel

Dans « Portefeuille d’exécution du gel », cliquez sur « Importer un portefeuille ». Vous disposez aussi de « Actualiser les portefeuilles », « Tout supprimer », ainsi que « Transférer » et « Collecter ». Les colonnes du tableau sont : #, adresse, solde SOL, token de base, actions. L’état vide indique : aucun portefeuille importé, cliquez sur « Importer un portefeuille » pour en ajouter. La page précise : « Importez selon vos besoins, les portefeuilles en double sont acceptés. »

En mode un vers plusieurs, tous les tokens sélectionnés partagent un même portefeuille de signature. En mode plusieurs vers plusieurs, le 1er portefeuille correspond au 1er token et le nombre de portefeuilles cochés ne peut pas dépasser le nombre de tokens sélectionnés ; lorsque vous retirez un token, les portefeuilles au-delà de la limite sont automatiquement décochés.

<figure><img src="../../.gitbook/assets/b8-autofreeze-wallets-empty.png" alt="Portefeuille d’exécution du gel, état vide"><figcaption><p>Importez le portefeuille d’exécution du gel. La liste reste vide tant que rien n’est importé</p></figcaption></figure>

### 7. Cliquer sur « Exécuter la sélection » et garder la page ouverte

Cochez d’abord les tokens à surveiller et les portefeuilles correspondants, vérifiez les règles de suivi, puis cliquez sur « Exécuter la sélection ». Pour arrêter, cliquez sur « Arrêter la sélection ». Pendant l’exécution, gardez la page ouverte.

Sans événement, le journal d’exécution rappelle qu’après le démarrage vous pouvez y consulter les ordres d’achat détectés et les résultats. Utilisez « Vider le journal » pour effacer l’historique. Sous le journal figure « Frais : 5 % ».

<figure><img src="../../.gitbook/assets/b9-autofreeze-run-and-logs.png" alt="File de tokens et journal d’exécution, frais 5 %"><figcaption><p>Cliquez sur « Exécuter la sélection » dans la file de tokens et consultez les résultats dans le journal d’exécution. En bas : frais 5 %</p></figcaption></figure>

Si les notifications Telegram sont activées, le groupe reçoit aussi les alertes. La capture ci-dessous sert uniquement à illustrer le format du message, pas le résultat de cette procédure.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Exemple d’alerte d’auto-freeze Telegram"><figcaption><p>Exemple de format d’alerte Telegram (pas le résultat de cette procédure)</p></figcaption></figure>

## Résultat et points importants

* Pendant l’exécution, la page doit rester ouverte, sinon le suivi peut s’interrompre.
* Le gel automatique et les alertes Telegram sont indépendants : activez seulement l’un des deux ou les deux selon vos besoins.
* La page affiche 5 % de frais ; les frais de réseau et de priorité Solana sont facturés en plus.
* « Choix du DEX » propose actuellement PumpFun Swap et Raydium CLMM, mais la « Description » ne mentionne que les pools de liquidité USDC de Raydium CLMM. Lisez les deux et choisissez selon le pool que vous voulez surveiller, sans ignorer les indications de préparation des fonds de la « Description ».
* Pour compléter des tokens, désactivez d’abord le suivi ; si la désactivation échoue, actualisez la page.

## Questions fréquentes

### Q: Comment l’auto-freeze est-il facturé ?

**A:** La page affiche 5 % de frais de service. Les frais de réseau et de priorité Solana sont facturés en plus.

### Q: Quels pools l’auto-freeze prend-il en charge ?

**A:** Le menu « Choix du DEX / route de pool de liquidité » propose actuellement Raydium CLMM et PumpFun Swap, avec PumpFun Swap par défaut. La « Description » de la page précise de son côté que seuls les pools de liquidité USDC de Raydium CLMM peuvent actuellement être ajoutés et suivis. Consultez les deux.

### Q: Comment configurer les alertes Telegram ?

**A:** Voir [Configurer les alertes d’auto-freeze](set-up-auto-freeze-broadcasts-tutorial.md). Sur cette page, ouvrez « Paramètres avancés », activez « Notification Telegram » et saisissez l’ID du groupe. Le gel automatique et les alertes Telegram sont deux interrupteurs indépendants.

### Q: Quelle différence entre un vers plusieurs et plusieurs vers plusieurs ?

**A:** En mode un vers plusieurs, un seul portefeuille de signature surveille tous les tokens sélectionnés ; en mode plusieurs vers plusieurs, le 1er portefeuille correspond au 1er token et le nombre de portefeuilles cochés ne peut pas dépasser le nombre de tokens sélectionnés.

### Q: Peut-on cocher plus de portefeuilles que de tokens en mode plusieurs vers plusieurs ?

**A:** Non. Le nombre de portefeuilles cochés suit le nombre de tokens sélectionnés ; lorsque vous retirez un token, les portefeuilles au-delà de la limite sont automatiquement décochés.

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
