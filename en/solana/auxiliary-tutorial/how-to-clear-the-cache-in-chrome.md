---
description: Clear site data for a single site in Chrome to fix caching problems with GTokenTool or a wallet extension.
---

# How to clear the cache in Chrome

If a page comes up blank, you still see an old UI, or the wallet connection misbehaves, clear the site data for **sol.gtokentool.com** (or whichever site is affected) and then hard refresh. You don't need to wipe your whole browsing history.

## Before you start

1. Use Google Chrome. The steps in Edge are similar.
2. Confirm the domain you want to clear (for example `sol.gtokentool.com`).
3. Back up any unsaved form content first. Clearing a single site's data normally doesn't touch your wallet extension, but make sure the wallet is backed up before you start.

## Steps

### 1. Open Settings, then Privacy and security

Chrome menu, then **Settings**, then **Privacy and security**.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-27-55.png" alt="" width="238"><figcaption></figcaption></figure>

### 2. Go to site settings / cookies

Open **Site settings** (or "Cookies and site data").

<figure><img src="../../.gitbook/assets/en-solaux-chrome-settings-sidebar.png" alt="" width="218"><figcaption><p>Privacy and security in the Settings sidebar</p></figcaption></figure>

### 3. Review permissions and data per site

Open the "View permissions and data stored across sites" list.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-privacy-and-security.png" alt=""><figcaption><p>Site settings in the Privacy and security panel</p></figcaption></figure>

### 4. Search for the site and delete it

Search for `gtokentool` or the exact domain, open that site, then choose **Delete data** to clear it.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-site-settings.png" alt=""><figcaption><p>View permissions and data stored across sites</p></figcaption></figure>

### 5. Go back to the site and hard refresh

Reopen GTokenTool, hard refresh with `Ctrl+Shift+R` (macOS: `Cmd+Shift+R`), and try connecting your wallet again.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-all-sites-gtokentool.png" alt=""><figcaption><p>Search for gtokentool, then delete its data</p></figcaption></figure>

## Results and notes

* You can also click the lock icon in the address bar, then site settings, then clear data. The exact path varies slightly between Chrome versions.
* If the problem is the wallet extension, open `chrome://extensions` and confirm Phantom is enabled and is the official extension. If you have to, reset only that site's permissions; don't reset the wallet itself unless you have a reason to.

## FAQ

### Q: Will clearing the cache lose my seed phrase?

**A:** Clearing site cookies and local storage doesn't normally remove the wallet inside the Phantom extension, and your offline backup is still what you rely on. If you have browser sync turned on, weigh that risk separately.

## Connect with GTokenTool

* **Telegram community**: [join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [follow us for updates](https://x.com/gtokentool)
* **Docs**: [read the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
