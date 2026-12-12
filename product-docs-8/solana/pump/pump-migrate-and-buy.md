---
description: "Achetez d’abord sur la bonding curve de pump.fun, déclenchez la migration vers PumpSwap, puis continuez d’acheter depuis le nouveau pool dans le même Jito Bundle."
---

# Migration Pump puis achat

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/pump/pumpMigrationAndBuy)** <!-- tool-cta -->

« Pump : migration et achat » achète d’abord sur une bonding curve pump.fun arrivée à son terme, déclenche la migration vers PumpSwap, puis continue d’acheter depuis le nouveau pool dans le même Jito Bundle. Les portefeuilles du marché interne et du marché externe forment deux tableaux distincts. L’encadré jaune précise la limite d’adresses et qui paie. Sans connexion, l’action principale est **Connect** et les boutons « Résultat de la simulation » et « Achat groupé (bundled buy) » n’apparaissent pas (ces libellés figurent dans la bande jaune et le guide). Les frais en bas de page sont de **0.005 SOL** (prix unitaire) ; le guide indique que les frais de service sont calculés sur le nombre total de portefeuilles et réglés en une fois par le premier portefeuille du marché externe. Le formulaire vide ne comporte pas de sélecteur DEX / PumpFun.

## Prérequis

1. Un ordinateur ou un téléphone, avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. L’adresse de contrat du token déjà sur la bonding curve et prêt à migrer.
3. Les portefeuilles acheteurs du marché interne et du marché externe, avec leur montant d’achat respectif ; le premier portefeuille du marché externe doit pouvoir payer le pourboire Jito et les frais de service, et signer le lancement de la migration.
4. **Frais et limites** :
   * Texte de la bande jaune : **12** portefeuilles maximum sur le marché interne ; la limite du marché externe diminue avec le nombre de portefeuilles internes (pour 1–4 / 5–8 / 9–12 portefeuilles internes : **6 / 4 / 2**). Le pourboire Jito et les **0.005 SOL par portefeuille** de frais de service sont payés par le **premier portefeuille du marché externe** ; chaque portefeuille doit néanmoins couvrir son montant d’achat et ses frais de réseau.
   * Texte du guide : frais de service de **0.005 SOL × nombre total de portefeuilles (interne + externe, VIP 0.001)**, réglés en une fois par le premier portefeuille du marché externe dans la transaction de migration ; les frais en bas de page correspondent au prix unitaire.
   * Paliers de pourboire (bribe) : **0.0001 / 0.0003 / 0.0008** SOL.

## Étapes

### 1. Ouvrir la page Pump : migration et achat

Ouvrez : [https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)

Le titre de la page est « Pump : migration et achat ». Sans connexion, **Connect** est visible.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="Page Migration et achat, non connectée"><figcaption><p>Page avant connexion : token à acheter, portefeuilles interne/externe, pourboire d’accélération et explications de la bande jaune ; l’action principale est Connect</p></figcaption></figure>

### 2. Saisir le token à acheter

Dans « 01 Token à acheter », saisissez l’adresse du token. Le formulaire vide de cette page ne comporte pas de sélecteur DEX / PumpFun (l’outil est dédié à Pump).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="Champ du token à acheter vide"><figcaption><p>Saisir le token à migrer et à acheter ; pas de liste déroulante DEX</p></figcaption></figure>

### 3. Configurer les portefeuilles du marché interne

Dans « 02 Paramètres des portefeuilles d’achat du marché interne », cliquez sur « Importer des portefeuilles » et saisissez les quantités d’achat. État vide : aucun portefeuille importé, cliquez sur « Importer des portefeuilles » pour en ajouter. Actualiser, tout supprimer, transférer et collecter restent disponibles.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="Tableau des portefeuilles du marché interne vide"><figcaption><p>Liste vide : importez les portefeuilles et saisissez les quantités d’achat ; la limite figure dans la bande jaune</p></figcaption></figure>

### 4. Configurer les portefeuilles du marché externe

Dans « 03 Paramètres des portefeuilles d’achat du marché externe », importez de la même façon les portefeuilles et saisissez les quantités d’achat. Le premier portefeuille du marché externe paie les frais de service et le pourboire Jito, et signe le lancement de la migration.

{% hint style="warning" %}
Assurez-vous que le premier portefeuille du marché externe dispose d’assez de SOL. N’importez les clés privées que sur la page officielle et ne les transmettez à personne.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="Tableau des portefeuilles du marché externe vide"><figcaption><p>Liste des portefeuilles externes ; le premier supporte les frais de service, le pourboire et lance la migration</p></figcaption></figure>

### 5. Lire la bande jaune et définir le pourboire

Dans « 04 Pourboire d’accélération », choisissez un palier. Lisez intégralement l’encadré jaune (points principaux du texte d’origine) : les achats du marché interne, la migration et les achats du marché externe sont signés dans le même Jito Bundle et exécutés dans cet ordre, l’ensemble passant on-chain ou échouant ensemble ; 12 portefeuilles maximum sur le marché interne ; 6/4/2 sur le marché externe selon le nombre de portefeuilles internes ; le pourboire Jito et les 0.005 SOL par portefeuille de frais de service sont payés par le premier portefeuille du marché externe ; « Résultat de la simulation » ne fait qu’une simulation du bundle complet, sans diffuser de transaction.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="Pourboire d’accélération et explications de la bande jaune"><figcaption><p>Paliers de pourboire et indications de la bande jaune sur les limites d’adresses et la prise en charge des frais</p></figcaption></figure>

### 6. Simuler puis acheter en groupé après connexion

Sans connexion, l’action principale du formulaire est **Connect** non cliqué et les boutons « Résultat de la simulation » et « Achat groupé (bundled buy) » ne s’affichent pas. La section « Comment faire » du guide indique : cliquez d’abord sur « Résultat de la simulation » pour simuler le bundle complet sur mainnet (sans diffusion), puis, après vérification, sur « Achat groupé (bundled buy) ». Une fois le portefeuille connecté, utilisez les boutons réellement affichés à l’écran et confirmez dans le portefeuille. Les frais en bas de page affichent **0.005 SOL** (prix unitaire).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="Connect et frais avant connexion"><figcaption><p>Avant connexion, seuls Connect et les frais de 0.005 SOL s’affichent ; les boutons de simulation et d’achat groupé suivent l’affichage de la page après connexion</p></figcaption></figure>

## Résultat et points importants

* Achats du marché interne → migration → achats du marché externe se font dans le même bundle : tout réussit ou tout échoue.
* La limite d’adresses et le payeur sont ceux de la bande jaune ; les frais en bas de page sont unitaires, le total s’estime avec la formule du guide.
* Sans connexion, les boutons « Résultat de la simulation » et « Achat groupé (bundled buy) » n’apparaissent pas.
* Ce tutoriel ne montre ni signature ni résultat envoyé.

## Questions fréquentes

### Q : Combien de portefeuilles au maximum sur le marché interne et externe ?

**R :** Bande jaune : 12 maximum sur le marché interne ; 6 / 4 / 2 sur le marché externe pour 1–4 / 5–8 / 9–12 portefeuilles internes.

### Q : Qui paie les frais de service et comment sont-ils calculés ?

**R :** Bande jaune : le pourboire Jito et les 0.005 SOL par portefeuille de frais de service sont payés par le premier portefeuille du marché externe. Guide : 0.005 SOL × nombre total de portefeuilles (interne + externe, VIP 0.001), réglés en une fois dans la transaction de migration ; les frais en bas de page sont unitaires.

### Q : Pourquoi « Résultat de la simulation » n’apparaît-il pas ?

**R :** Sans portefeuille connecté, le formulaire n’affiche que Connect. Les libellés de simulation et d’achat groupé figurent dans la bande jaune et le guide ; après connexion, utilisez les boutons réellement affichés.

### Q : Y a-t-il un choix de DEX ?

**R :** Le formulaire vide ne comporte pas de sélecteur DEX / PumpFun.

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
