---
---

# Troubleshooting

Common problems are grouped by situation below, each with quick checks and a fix that works. When something breaks, work through this page first; if it is still not solved, ask the community [official Telegram group](https://t.me/gtokentool).

{% hint style="warning" %}
Before you run any "Reset" or "Remove" action, make sure you have a correct seed phrase / private key backup. One wrong move can put your assets out of reach for good.
{% endhint %}

### 1. Wallet connection problems

**Symptom:** the dApp cannot connect the wallet, or no approval popup appears.

\*\*Checks:\*\*1. Confirm the wallet is unlocked and running in the right browser (or mobile app). 2. Check that you are on the right network (look at the network selector at the top of MetaMask). 3. Close and reopen the browser extension or mobile app; if that fails, switch RPC (use a backup public node). 4. With a browser extension, clear the page cache, or try incognito or another browser. 5. Check whether an ad blocker or privacy extension is blocking popups; turn it off and retry.

### 2. Transaction fails / revert

**Symptom:** the transaction is mined but its status is failed (reverted), with a revert or an inner error message.

\*\*Checks:\*\*1. Open the tx in a block explorer and read the exact failure reason (sometimes the revert string comes back). 2. Check the inputs: target address, amount, and the exact contract method name. 3. For an ERC20 transfer, confirm the sender has approved enough allowance to the contract. 4. For a contract call, check what the contract logic requires (an allowlist, a minimum holding, a pause switch, and so on). Ask the contract developer or read its public docs. 5. If a token creation or deployment failed, check the deployment init parameters and the constructor.

**Suggested fixes:**\* Reproduce it on a testnet first (strongly recommended).

* If it is an allowance problem, call approve first, then run the transfer or swap.
* If the contract logic itself is the cause, the developer has to fix it, or you operate the contract the way it expects.

### 3. Not enough gas / gas estimate fails

**Symptom:** sending is rejected (insufficient funds), the gas estimate fails, or the transaction sits at pending.

\*\*Checks:\*\*1. Confirm the account holds enough of the native coin (the chain's gas token, such as ETH/BNB/OKB/XPL), not a token balance. 2. On chains that support sponsored or stablecoin gas, confirm whether you still need a small amount of the native coin for the minimum fee. 3. If the transaction has been pending too long, use **Speed up** in your wallet (replace it at a higher fee) or **Cancel** (send an empty tx with the same nonce and a higher gas price to replace it). 4. If the wallet cannot estimate gas, switch RPC (temporarily to Infura/Alchemy or a public node) and send again. 5. Constant estimate failures usually mean an RPC node problem, or a contract with heavy computation timing the estimate out. Use a paid node, or call the contract in smaller steps.

### 4. Transaction stuck at pending

**Symptom:** the transaction stays pending: it neither fails nor confirms.

\*\*Checks:\*\*1. In a block explorer, compare the transaction's gas price with the chain's current average gas price. 2. If yours is lower, use the wallet's Speed up to replace it at a higher gas price, or use "replace transaction" in an advanced wallet (same nonce, higher fee). 3. To cancel, send a "cancel" transaction with the same nonce and a higher gas price that does nothing (mind the risk, and back up your seed phrase before you touch anything). 4. If the RPC node is out of sync, switch nodes and check again.

### 5. Token transfer succeeded but no balance / contract unverified

**Symptom:** the tx shows success, but the wallet shows no token balance, or the contract is unverified on the explorer.

\*\*Checks:\*\*1. Confirm you are checking the balance on the right network; tokens sometimes land on another chain. 2. For a new token, add it manually in the wallet (**Add token**) using the contract address and the token standard for that chain. 3. Unverified contract: search the address on an explorer (Etherscan / BaseScan / BscScan / PlasmaScan). If it is unverified, contact the issuer or submit the source for verification following the explorer's guide. 4. If the contract address is 0x... and the transaction succeeded with a Transfer log, the transfer is on-chain and only the wallet display is missing the token's metadata.

**Suggested fixes:**\* Add the token contract and decimals manually.

* Projects should publish and verify the contract source on-chain; it earns user trust.

### 6. Approvals and the risk of being drained

**Symptom:** an approval given to a contract cannot be taken back, or you worry about being drained.

\*\*Checks and fixes:\*\*1. Use Revoke.cash / Etherscan Token Approvals to review and revoke large or unused approvals. 2. Don't grant unlimited approvals to contracts you don't know; set the minimum amount, or approve for a single use. 3. Review your approval list regularly and revoke the risky ones.

### 7. Wallet says the network doesn't match, or chain parameters are wrong

**Symptom:** MetaMask reports "connected to the wrong network", or a failed transaction mentions a chain ID mismatch.

\*\*Checks:\*\*1. Check that the RPC URL and chain ID in the wallet's network settings match the chain you are working on. 2. With a custom RPC, confirm the RPC, chain ID, and symbol all match. 3. On a newer chain (such as Plasma or X Layer), always check whether you need a different gas token (OKB, XPL, and so on).

### 8. Hardware wallet (Ledger/Trezor) problems

**Symptom:** signing hangs, or the device never sees the request.

\*\*Checks:\*\*1. Update the hardware wallet firmware and the companion app (Ledger Live) to the latest version. 2. Connect through the official bridge software (Ledger Live or the matching browser extension). 3. If the signature is rejected, check that the device showed the correct transaction details (amount, recipient, chain). 4. Some complex contract calls need extra data confirmed on the device; read it before you approve.

### 9. Quick self-help moves (advanced users)

* Switch RPC: add or select a stable node (Infura/Alchemy/QuickNode) in the wallet's network settings.
* Reset the MetaMask account (clears local transaction history only, assets stay): **Settings → Advanced → Reset Account**. Confirm your seed phrase is backed up before you reset.
* Check the nonce and replace a transaction: look up the latest nonce on a block explorer and send a new transaction with the same nonce to overwrite the old one.

\*\*\*Note: with GTokenTool, 90% of problems come from **wallet setup** or **network problems**.

{% hint style="success" %}
1. Refresh the page and switch networks.
2. Clear the wallet cache (MetaMask: Settings > Advanced > Reset).
3. Check the tx hash status in an explorer.
{% endhint %}

### Error list and fixes at a glance

|             Error message             |          Cause          |                    Fix                    |
| :-----------------------------------: | :---------------------: | :---------------------------------------: |
|           **Out of Gas**              |    Gas limit too low    |   Raise the gas limit to 500k+. The GTokenTool default is a safe value.   |
|       **Nonce Too Low/High**          |     Nonce conflict      | The wallet is waiting on the previous tx, or set the next nonce manually (look it up in an explorer). |
|       **Insufficient Funds**          |  Not enough balance     |  Confirm the gas token (BNB/ETH/OKB) and keep 0.1 unit spare.  |
|    **Replacement Transaction**        |  Duplicate signature    |       Cancel the previous tx, or speed it up (raise the priority fee).       |
| **RPC Error / Network Not Found**     |      RPC is down        |            Switch to a backup RPC from the list.            |
|         **User Rejected**             |   Signature declined    |       Confirm the popup looks right, reconnect the wallet.      |
|   **Contract Deployment Failed**      | Problem in the contract code | Check the parameters (total supply >0, no special characters). Verify on a testnet. |
|         **Low Gas Price**             |  Priority fee too low   |        Raise the priority fee to 1 Gwei+.       |
|       **Execution Reverted**          |  Contract logic error   |       Open the tx details; often the LP pool doesn't exist.       |
|         **MetaMask Stuck**            |   Gas estimate bug      |      Turn on "Advanced Gas" and set it manually.     |

\*\*Still stuck?\*\* Join the [official Telegram group](https://t.me/gtokentool) and ask with a screenshot.

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [follow us for updates](https://x.com/gtokentool)
* **Docs**: [read the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
