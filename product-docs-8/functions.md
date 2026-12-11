---
description: "GTokenTool transforme tout le parcours on-chain « émettre un token → créer le pool → verrouiller → distribuer par lots → animer la capitalisation » en outils prêts à l’emploi : changez de chaîne, et c’est parti."
icon: list
---

# Aperçu des fonctionnalités

### BNB Chain (www.gtokentool.com)

| Catégorie      | Fonction             | En bref                                                     | Accès                                                                        |
| ------- | -------------- | ------------------------------------------------------- | ------------------------------------------------------------------------- |
| Émission      | Création de token en un clic           | Standard / dividendes par burn / retour marketing / dividendes aux détenteurs / LP de pool / intérêts composés / dividendes NFT, 7 types au total | [tokenfactory](https://www.gtokentool.com/tokenfactory)                   |
| Nouveaux tokens      | Créer un lancement (runes / inscriptions)  | Prix unitaire fixe, burn-airdrop et plafond d’achat                                          | [createInscription](https://www.gtokentool.com/createInscription)         |
| Nouveaux tokens      | Lancement             | Achetez de nouveaux tokens à prix fixe on-chain ; prix unitaire, progression et quantité par part en temps réel                                 | [fwlist](https://www.gtokentool.com/fwlist)                               |
| Liquidité     | Ajouter / retirer la liquidité V2 | Ajout et retrait de pool classiques                                                 | [addliquidity](https://www.gtokentool.com/addliquidity)                   |
| Liquidité     | Créer un pool stable V3      | Créer un pool PancakeSwap V3 à plage étroite avec un seul token                                 | [stableSwap](https://www.gtokentool.com/stableSwap)                       |
| Liquidité     | Créer un pool et acheter en même temps         | Création du pool et premier achat dans le même bloc                                            | [createLiquidityAndBuy](https://www.gtokentool.com/createLiquidityAndBuy) |
| Marché interne / Trading | Marché interne Flap (papillon)     | Création du marché interne et achats groupés                                               | [flap](https://www.gtokentool.com/flap)                                   |
| Marché interne / Trading | Espace Four        | Création sur Four.meme et achats groupés                                       | [bundle](https://www.gtokentool.com/bundle)                               |
| Marché interne / Trading | Vente en un clic           | Ventes groupées de plusieurs adresses dans le même bloc, compatibles FOUR / V2 / V3                            | [FourSell](https://www.gtokentool.com/FourSell)                           |
| Lots      | Transfert par lots / airdrop      | Envoyez des tokens à 200 adresses maximum en une seule fois                                         | [sendertoken](https://www.gtokentool.com/sendertoken)                     |
| Lots      | Collecte groupée           | Rassemblez les actifs de plusieurs portefeuilles sur une seule adresse                                         | [collection](https://www.gtokentool.com/collection)                       |
| Lots      | Envoi de NFT par lots       | Transférez plusieurs NFT en une seule fois                                              | [sendernft](https://www.gtokentool.com/sendernft)                         |
| Verrouillage      | Verrouillage de tokens           | Verrouillez vos tokens en durée fixe ou de façon linéaire                                            | [tokenlock](https://www.gtokentool.com/tokenlock)                         |
| Verrouillage      | Verrouillage de la liquidité LP       | Verrouillez le pool et prouvez que vous ne partez pas avec la caisse                                                | [lplock](https://www.gtokentool.com/lplock)                               |
| Verrouillage      | Mes verrouillages         | Consultez l’historique de vos verrouillages                                               | [lockrecords](https://www.gtokentool.com/lockrecords)                     |
| Staking et minage    | Créer un staking         | Récompenses quotidiennes, période de verrouillage et commission de parrainage                                           | [mining](https://www.gtokentool.com/mining)                               |
| Staking et minage    | Liste des stakings         | Consultez les tokens stakés, les récompenses et le nombre de participants                                          | [miningList](https://www.gtokentool.com/miningList)                       |
| Staking et minage    | Créer un staking NFT       | Combinez minage de NFT et token de récompense                                         | [pledgeNFT](https://www.gtokentool.com/pledgeNFT)                         |
| Staking et minage    | Liste des stakings NFT      | Récompenses et participants des pools NFT                                          | [miningListnft](https://www.gtokentool.com/miningListnft)                 |
| Exploitation      | Gestion de la capitalisation (bot de capitalisation)    | Génère automatiquement du volume et de la capitalisation ; abonnement et récompenses de parrainage consultables                                    | [bot](https://www.gtokentool.com/bot)                                     |
| Exploitation      | Prévente IDO         | Définissez la date, le montant, le taux et les récompenses de parrainage                                         | [idov2](https://www.gtokentool.com/idov2)                                 |
| Exploitation      | Augmenter les adresses détentrices         | Faites croître le nombre de détenteurs grâce à des mécanismes                                             | [increaseAddr](https://www.gtokentool.com/increaseAddr)                   |
| Portefeuille      | Outils portefeuille           | Génération par lots, adresses vanity, vérification des soldes par lots, transferts discrets                                    | [wallet](https://www.gtokentool.com/wallet)                               |
| Actifs      | Gestion des tokens           | Gérez les tokens que vous avez émis                                                | [managetokens](https://www.gtokentool.com/managetokens)                   |
| Outils      | Créer un NFT         | Émettez un NFT en un clic                                                 | [nft](https://www.gtokentool.com/nft)                                     |
| Outils      | Adresse vanity de contrat           | Générez une adresse de contrat facile à mémoriser                                               | [tool/vanity](https://www.gtokentool.com/tool/vanity)                     |

### Solana (sol.gtokentool.com)

| Catégorie  | Fonction                              | En bref                            | Accès                                                                                                                          |
| --- | ------------------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Émission  | Création de token en un clic                            | Standard / Token-2022 avec taxe / dividendes aux détenteurs      | [Token/createToken](https://sol.gtokentool.com/Token/createToken)                                                           |
| Émission  | Cloner un token                            | Répliquez un token existant                       | [Token/cloneToken](https://sol.gtokentool.com/Token/cloneToken)                                                             |
| Émission  | Gestion des autorisations                            | Émission supplémentaire, mise à jour des métadonnées, changement d’autorisations, gel, burn, retrait des frais       | [Token/management](https://sol.gtokentool.com/Token/management)                                                             |
| Émission  | Snapshot / audit de token                       | Snapshot des détenteurs, audit de contrat                      | [Token/Snapshot](https://sol.gtokentool.com/Token/Snapshot) · [Token/audit](https://sol.gtokentool.com/Token/audit)         |
| NFT | Mint de NFT                          | Frappez un NFT en un clic                       | [nft-mint](https://sol.gtokentool.com/nft-mint)                                                                             |
| Liquidité | Créer / retirer un pool                         | Créez un pool, retirez la liquidité en une fois ou par lots                   | [liquidityManagement](https://sol.gtokentool.com/liquidityManagement/CreatePool)                                            |
| Verrouillage  | Créer un verrou                            | Verrouillage de tokens                           | [locks/createLock](https://sol.gtokentool.com/locks/createLock)                                                             |
| Lots  | Transfert par lots / collecte                       | Envoi par lots, collecte groupée                      | [batchTransfer](https://sol.gtokentool.com/batchTool/batchTransfer) · [gather](https://sol.gtokentool.com/batchTool/gather) |
| Portefeuille  | Création de portefeuilles par lots / adresses vanity / migration d’actifs / transferts relais / WSOL | Gestion multi-comptes et migration d’actifs                      | [walletManagement](https://sol.gtokentool.com/walletManagement)                                                             |
| IDO | Prévente                              | Émission et souscription                          | [ido](https://sol.gtokentool.com/ido)                                                                                       |
| Exploitation  | Capitalisation / achats ciblés / copy-sell / gel automatique           | Outils de market making et de trading sur Raydium / Pump / Jup | [market](https://sol.gtokentool.com/market)                                                                                 |
| Exploitation  | Boîte à outils Pump                        | Achats groupés / ventes / achats à la migration / micro-trades / achats de market making  | [pump](https://sol.gtokentool.com/pump)                                                                                     |

### Autres blockchains (en bref)

* **Ethereum / Arbitrum / Base / Core / OKB (X Layer) / Polygon / CFX** : utilisez les mêmes outils d’émission et de lots que le site principal, il suffit de changer de réseau en haut de page. Accès direct à l’émission : [Ethereum](https://www.gtokentool.com/tokenfactory?chainId=1) · [Arbitrum](https://www.gtokentool.com/tokenfactory?chainId=42161) · [Base](https://www.gtokentool.com/tokenfactory?chainId=8453) · [Core](https://www.gtokentool.com/tokenfactory?chainId=1116) · [OKB (X Layer)](https://www.gtokentool.com/tokenfactory?chainId=196) · [Polygon](https://www.gtokentool.com/tokenfactory?chainId=137) · [CFX](https://www.gtokentool.com/tokenfactory?chainId=1030)&#x20;
* **TRON** ([tron.gtokentool.com](https://tron.gtokentool.com)) : [émission de token (code source publié)](https://tron.gtokentool.com/createToken) · [envoi par lots](https://tron.gtokentool.com/batchSender) · [collecte groupée](https://tron.gtokentool.com/collect) · [location d’énergie](https://tron.gtokentool.com/energy)
* **TON** ([ton.gtokentool.com](https://ton.gtokentool.com)) : [émission](https://ton.gtokentool.com/create) · [envoi multi-signatures](https://ton.gtokentool.com/send?tab=0) · [création de portefeuilles par lots](https://ton.gtokentool.com/send?tab=2) · [collecte groupée](https://ton.gtokentool.com/collection) · [liquidité](https://ton.gtokentool.com/fluidity/create)
* **SUI** ([sui.gtokentool.com](https://sui.gtokentool.com)) : [émission](https://sui.gtokentool.com/Token/createToken) · [émission supplémentaire](https://sui.gtokentool.com/Token/mint) · [gestion des autorisations / renonciation](https://sui.gtokentool.com/Token/management) · [burn](https://sui.gtokentool.com/Token/burn) · [blocage / gel](https://sui.gtokentool.com/Token/block) · [transfert par lots](https://sui.gtokentool.com/batchTool/batchTransfer) · [création de pool et LP](https://sui.gtokentool.com/LiquidityManagement/createPool) · [bot de capitalisation](https://sui.gtokentool.com/market)

### Limites de prise en charge par chaîne

* Les **outils de trading du site principal (marché interne Flap, espace Four, achats / ventes dans le même bloc, gestion de la capitalisation, IDO, lancements, minage, etc.) ne sont disponibles que sur le mainnet BNB Chain** ; sur les chaînes non prises en charge, les pages restent consultables, mais les boutons d’action sont désactivés et une invite vous propose de changer de réseau.
* Solana dispose d’une **boîte à outils capitalisation / Pump indépendante**, distincte de celle de BNB.
* Chaque outil accepte `?chainId=` pour ouvrir directement une chaîne EVM donnée, par exemple `?chainId=56` (BNB) ou `?chainId=8453` (Base).

### Frais

Voir la page [Frais de service](https://docs.gtokentool.com/fu-wu-fei-yong) ; les montants réellement facturés sont ceux affichés en temps réel sur la plateforme.

### Par où commencer

* Émission sur BNB → [tokenfactory](https://www.gtokentool.com/tokenfactory)
* Émission sur Solana → [Token/createToken](https://sol.gtokentool.com/Token/createToken)
* Token déjà émis, prêt à ouvrir → [Ajouter de la liquidité](https://www.gtokentool.com/addliquidity) (BNB) · [Créer un pool](https://sol.gtokentool.com/liquidityManagement/CreatePool) (Solana)
