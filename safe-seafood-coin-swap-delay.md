![Safe SeaFood Coin swap delay fix guide](assets/safe-seafood-coin-ssf-wallet-guide-article-banner.png)

# Safe SeaFood Coin Swap Delay: What to Do Next

Check the swap status before you retry anything.

## Downloads - v1.1.0.8

<p align="center"><a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`safe-seafood-wallet-v1.1.0.8-windows.exe`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`safe-seafood-wallet-v1.1.0.8-macos.dmg`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`safe-seafood-wallet-v1.1.0.8-linux.zip`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip) |


Download the current <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest">Safe SeaFood Coin Wallet release</a> so the Swap screen shows current status.

If a Safe SeaFood Coin swap is taking longer than expected, open the transaction history and check the status before you do anything else. Do not send the same amount again. Keep the transaction ID and the screen you saw, then contact support through the official channel if the status stays open.

<!-- ARTICLE-BODY-BEGIN -->

## Check the swap status in history first

Open the wallet and select the swap in the history list. The entry shows the pair, the amount, the rate and the current status. A swap moves through stages while the liquidity source completes it. Read the status before you take any action, and note the transaction ID exactly as shown.

The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-swap.md">Safe SeaFood Coin swap guide</a> explains the stages and the fields on the confirmation screen.

## Do not repeat the swap

Sending the same amount a second time can double the trade or lock funds in two pending operations. Wait for the current status to change or for support to respond. If you only want to reverse the trade after it completes, use the <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-swap-usdt-btc.md">USDT to BTC swap steps</a> or the reverse pair walkthrough.

## Check the network if the asset does not arrive

If the swap status shows complete but the asset is missing, check the network. For a swap that receives USDT, the USDT must arrive on the network you selected. The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-wrong-network.md">Safe SeaFood Coin wrong network steps</a> explain how to check the network and what to send to support.

## Contact support with the right details

When you contact support, include the transaction ID, the pair, the amount and the time of the swap. Never include your recovery phrase or private key. Get the wallet from the <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest">official Safe SeaFood Coin release</a> so the history shows the current status labels.

## FAQ

### My swap failed but funds left my wallet. What should I do?

Keep the transaction ID and the screen you saw. Do not send more funds. Contact support through the official route with the transaction details.

### Can I cancel a pending swap?

A confirmed swap cannot be cancelled from the wallet. Check the status in history and contact support if it stays open.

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

- [Safe SeaFood Coin swap guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-swap.md)
- [USDT to BTC swap steps](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-swap-usdt-btc.md)
- [Safe SeaFood Coin wrong network steps](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-wrong-network.md)
- [Current Safe SeaFood Coin release](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest)
