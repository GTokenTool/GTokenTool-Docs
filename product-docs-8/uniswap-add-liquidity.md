---
description: Ajoutez de la liquidité à un pool Uniswap V2.
icon: droplet
---

# Ajouter de la liquidité sur Uniswap

Uniswap est l’échange décentralisé le plus utilisé sur Ethereum. Voici les étapes standard pour ajouter de la liquidité V2. Les captures de cette page montrent l’interface Uniswap en français (fr-FR) ; elles ont été prises sans connecter de wallet et sans signer ni envoyer de transaction.

## Étapes pour ajouter de la liquidité sur Uniswap

### **1. Ouvrez la page de création de position Uniswap et cliquez sur Commencer en haut à droite**

Ouvrez la page d’ajout de liquidité Uniswap : [Uniswap](https://app.uniswap.org/positions/create/v2)

![connect](.gitbook/assets/uniswap-connect-fr.png)

Le bouton en haut à droite est **Commencer**.

![wallet](.gitbook/assets/uniswap-wallet-picker-fr.png)

Le titre du panneau est **Connecter un wallet**.

### **2. Choisissez Position v2 (version antérieure, plus simple)**

![v2](.gitbook/assets/uniswap-v2-create-fr.png)

L’écran affiche la création de pool et **Position v2**.

### **3. Saisissez les adresses de la paire**

![pair](.gitbook/assets/uniswap-pair-fr.png)

**Sélectionner une paire** (ETH sélectionné ; le second token affiche encore **Choisir un token**).

### **4. Saisissez les montants à déposer**

![amounts](.gitbook/assets/uniswap-amounts-fr.png)

Exemple de dépôt (100 USDC / 0,067174930171934817 ETH).

### **5. Après saisie des montants, le bouton principal est Connecter le wallet**

Sans wallet connecté, Review et Create n’apparaissent pas. Après connexion, vérifiez la position puis confirmez dans le wallet.

![review](.gitbook/assets/uniswap-review-fr.png)

Après saisie des montants, le bouton principal est **Connecter le wallet** (pas d’écran Review/Create sans wallet).

## FAQ

### **Q: What happens to my assets after I add liquidity?**

**A:** You receive LP tokens and earn a share of the trading fees on that pair (typically 0.3%). Fees accrue in the pool and are included when you withdraw.

### **Q: Why is the add-liquidity button greyed out?**

**A:** Common causes:

* The wallet is not connected (for example, MetaMask).
* The token balance is too low.
* The contract has not been approved to spend the tokens.
* The amount is 0 or invalid.

### **Q: Why did I receive fewer tokens than I deposited when I withdrew?**

**A:** Impermanent loss or price movement can change the ratio. If one token has risen sharply, you typically withdraw more of the token that lagged and less of the token that outperformed.

### **Q: Can I exit at any time after adding liquidity?**

**A:** Yes, but you will pay gas. You withdraw both tokens at the current pool ratio (including any accrued fees).

### **Q: Why does one token in the pair show “-”?**

**A:** It may be a new token or a pool with little liquidity. Be careful — pools like this can be very risky.

## Se connecter à GTokenTool

* **Telegram**: [https://t.me/gtokentool](https://t.me/gtokentool)
* **Twitter (X)**: [https://x.com/gtokentool](https://x.com/gtokentool)
* **Docs**: [https://docs.gtokentool.com/fr](https://docs.gtokentool.com/fr)
* **GitHub**: [https://github.com/Gtokentool/docs/blob/master/SUMMARY.md](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [https://www.youtube.com/@GTokenTool](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils ; les négocier comporte un risque important. **Investissez avec prudence.**
