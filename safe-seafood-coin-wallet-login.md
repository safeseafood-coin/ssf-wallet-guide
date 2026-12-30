![Safe SeaFood Coin wallet login guide](assets/safe-seafood-coin-ssf-wallet-guide-article-banner.png)

# Safe SeaFood Coin Wallet Login: What to Expect

The SSF wallet uses a PIN and recovery phrase, not a website login.

## Downloads - v1.1.0.8

<p align="center"><a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`safe-seafood-wallet-v1.1.0.8-windows.exe`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`safe-seafood-wallet-v1.1.0.8-macos.dmg`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`safe-seafood-wallet-v1.1.0.8-linux.zip`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip) |


Download the current <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest">Safe SeaFood Coin Wallet release</a> from the official page.

The Safe SeaFood Coin Wallet does not use an email or website login. You unlock the app with the PIN or passcode you set, and you restore it with your recovery phrase only on the wallet's own recovery screen. If an app or website asks for an email password or your recovery phrase to log in, stop at once.

<!-- ARTICLE-BODY-BEGIN -->

## How unlocking works in the real app

After setup, open the wallet from your Start menu, Applications folder or Linux folder and enter the PIN or passcode you chose. The wallet then shows your balances, history, Send, Receive and Swap. There is no account name, no email field and no web login page.

The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-wallet-security.md">Safe SeaFood Coin wallet security guide</a> explains how to set a strong PIN and keep the phrase private.

## When a login screen is a warning sign

A fake app can look like the real wallet and show a login form that asks for an email password or your recovery phrase. Close the app and do not type anything. Remove it, then install the real wallet only from the <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-wallet-download.md">Safe SeaFood Coin wallet download page</a>.

If you already typed your recovery phrase into a login screen, move your funds to a new wallet immediately. Follow the <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-fake-app.md">Safe SeaFood Coin fake app guide</a>.

## Forgotten PIN or passcode

The PIN only unlocks the app on this device. If you forget it, reinstall the wallet and choose Restore an existing wallet with your recovery phrase. A forgotten PIN never exposes your funds as long as the recovery phrase stays private.

## Confirm the app you opened is official

Get the installer from the <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest">official Safe SeaFood Coin release</a> and compare its SHA-256 value with the release page. The real wallet opens on a welcome screen with Create a new wallet and Restore an existing wallet.

## FAQ

### Does the Safe SeaFood Coin Wallet ask for an email login?

No. The wallet unlocks with the PIN or passcode you set. It never asks for an email password.

### What if the wallet asks for my recovery phrase to log in?

Stop and close the app. The real wallet asks for the phrase only on its own Restore an existing wallet screen.

<!-- ARTICLE-BODY-END -->

## How to install Safe SeaFood Coin

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe">safe-seafood-wallet-v1.1.0.8-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `679b314ad28609d39791b5766c88eb9d7df584e1b89e10cb9f7a258ea4a58340`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg">safe-seafood-wallet-v1.1.0.8-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `d870c0346bafa3cee529d04375154cd5055316b1e62b7e560b5acb645ad16911`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install:
1. Download <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip">safe-seafood-wallet-v1.1.0.8-linux.zip</a>.
2. Extract the archive to a folder you own.
3. Open the wallet folder inside the extracted files, allow executing the wallet program, then start it.

Check the download: run the command below and compare the result with `f717721d01887c1eca42d923947364e1b5419a6d601c957977a542a16659fb2d`.

```bash
sha256sum safe-seafood-wallet-v1.1.0.8-linux.zip
```


## Related guides

- [Safe SeaFood Coin fake app guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-fake-app.md)
- [Safe SeaFood Coin wallet security guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-wallet-security.md)
- [Safe SeaFood Coin wallet download page](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-wallet-download.md)
- [Current Safe SeaFood Coin release](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest)
