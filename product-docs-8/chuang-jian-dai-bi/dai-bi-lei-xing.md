---
description: "Les 7 types de tokens GTokenTool : différences de mécanisme et conseils de choix — standard, dividendes « trou noir », retour marketing, dividendes aux détenteurs, dividendes LP, intérêts composés, dividendes NFT."
---

# Types de tokens (7)

Le type se choisit une fois pour toutes dans « Choisir le type de token » sur la page de création : il détermine le mécanisme de transaction et la structure de frais du contrat. En cas d’erreur, il faut redéployer le contrat ; vérifiez donc votre besoin dans le tableau ci-dessous avant de commencer.

## Tutoriel vidéo

{% embed url="https://youtu.be/ez5duspVQEc" %}

| Type | Mécanisme | Pour qui | Frais BSC | À savoir |
| --- | --- | --- | --- | --- |
| [Token standard](../evm/start/duo-lian-zhi-chi.md) | Aucune taxe de transaction, aucun mécanisme supplémentaire, contrat épuré | Projets qui ont besoin d’un contrat générique et géreront eux-mêmes la suite | 0.05 BNB | Reconnu comme token standard par les portefeuilles, les DEX et les explorateurs de blocs |
| [Dividendes « trou noir »](black-hole-dividends.md) | Les frais de transaction sont envoyés à l’adresse trou noir pour destruction et convertis en poids de dividendes pour les détenteurs | Ceux qui veulent un modèle déflationniste et faire profiter les détenteurs du volume | 0.01 BNB ; 0.25 % prélevés à chaque transaction | Logique complexe, gas de transaction plus élevé, déconseillé sur les chaînes où le gas est cher |
| [Retour marketing](liquidity-generator-token.md) | La taxe de transaction revient au portefeuille marketing et sert à des rachats automatiques qui alimentent la liquidité | Projets disposant d’un budget de promotion à long terme et besoin de trésorerie récurrente | 0.05 BNB | Les taux d’achat et de vente se règlent séparément |
| [Dividendes aux détenteurs](baby-token.md) | La taxe de transaction est versée en token majeur aux détenteurs, au prorata de leur part | Projets communautaires qui encouragent la détention longue durée | 0.05 BNB | Seuil de distribution et détention minimale paramétrables ; gas plus élevé |
| [Ajout de pool (dividendes LP)](add-pool-lp-dividend-token.md) | La taxe de transaction est répartie entre les détenteurs de LP | Ceux qui veulent approfondir le pool et réduire le slippage | 0.05 BNB | Les utilisateurs doivent d’abord ajouter de la liquidité pour détenir des LP |
| [Intérêts composés](interest-bearing-token.md) | Le simple fait de détenir le token dans son portefeuille génère des intérêts composés, le solde augmente avec le temps | Mécanique qui encourage la détention longue durée, sans vente précipitée | 0.05 BNB | Les paramètres sont modifiables avant le début des intérêts, puis verrouillés ; désactiver les intérêts composés n’en génère plus, mais ils peuvent être réactivés ensuite |
| [Dividendes NFT + LP](nft-dividend-token.md) | La taxe de transaction est répartie à la fois entre les détenteurs de NFT et les LP | Communautés NFT existantes qui veulent lier NFT et token | 0.05 BNB | Un contrat NFT est nécessaire ; la pondération des dividendes NFT et LP est réglable |

Les prix du tableau correspondent au token standard sur BSC. Sur ETH, Base et Arbitrum, comptez 0.02 ETH, sur X Layer 0.2 OKB, sur Core 1 CORE ; pour les autres chaînes et les autres types, le montant affiché sur la page de création fait foi ; le gas on-chain est facturé en plus. Le choix réellement disponible pour chacun des 7 types sur chaque chaîne dépend de la page de création.

## Comment choisir : trois questions à se poser

1. **Avez-vous besoin d’une taxe de transaction ?** Si non, prenez le token standard : contrat plus simple et moins de contraintes pour les outils ensuite.
2. **À qui doit aller la taxe ?** Aux détenteurs : dividendes aux détenteurs ; à la promotion : retour marketing ; à l’approfondissement du pool : dividendes LP ; à la déflation : dividendes « trou noir ».
3. **Avez-vous d’autres actifs ?** Une communauté NFT permet d’y ajouter les dividendes NFT ; pour jouer la croissance par intérêts composés, choisissez les intérêts composés.

## Les frais ne sont pas une commission de la plateforme

Les 0.25 % prélevés sur le montant des transactions pour les dividendes « trou noir » sont exécutés par le contrat du token : ils n’ont rien à voir avec les frais de service de la plateforme. Ces derniers ne sont facturés qu’une seule fois, au déploiement ; le montant exact figure dans [Frais de service](../fu-wu-fei-yong.md).

## Questions fréquentes

### Q : Après avoir choisi un type avec taxe, peut-on modifier les taux plus tard ?

Cela dépend de l’ouverture d’un point de modification dans le contrat du type choisi, indiqué sur la page de création. Pour les types qui n’en proposent pas, les taux sont figés dès le déploiement.

### Q : Quand les paramètres d’un token à intérêts composés sont-ils verrouillés ?

Les paramètres de distribution restent modifiables avant le début des intérêts composés ; une fois lancés, ils sont verrouillés et ne peuvent plus être modifiés. Désactiver les intérêts composés arrête simplement la production d’intérêts, et il est possible de les réactiver ensuite.

### Q : Peut-on émettre un token standard et un token à dividendes sur la même chaîne ?

Oui. Ce sont deux déploiements distincts, qui donnent deux contrats indépendants et deux facturations des frais de service de la plateforme.

### Q : Comment combiner type et chaîne ?

Les types fonctionnent sur tous les réseaux EVM et la procédure est identique. Choisissez d’abord le type sur cette page, puis la chaîne et le point d’entrée dans [les guides d’émission par chaîne](biao-zhun-dai-bi/README.md).

