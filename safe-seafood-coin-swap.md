![Safe SeaFood Coin wallet swap guide](assets/safe-seafood-coin-ssf-wallet-guide-article-banner.png)

# Safe SeaFood Coin Swap: How In-Wallet Swaps Work

Swap USDT and BTC inside the SSF wallet with clear checks.

## Downloads - v1.1.0.8

<p align="center"><a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`safe-seafood-wallet-v1.1.0.8-windows.exe`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`safe-seafood-wallet-v1.1.0.8-macos.dmg`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`safe-seafood-wallet-v1.1.0.8-linux.zip`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip) |


Download the current <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest">Safe SeaFood Coin Wallet release</a> to use the Swap screen.

The Safe SeaFood Coin Wallet includes in-wallet swaps between USDT and BTC. Open Swap, choose the asset you send and the asset you receive, enter the amount and read the rate, fees and limits on the review screen. Press Confirm to lock the quote shown on that screen.

<!-- ARTICLE-BODY-BEGIN -->

## Choose a pair and enter the amount

Open the wallet and select Swap. Pick USDT as the asset you send and BTC as the asset you receive, or the reverse. Enter the amount and check the minimum and maximum shown for the pair.

The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-swap-usdt-btc.md">USDT to BTC swap walkthrough</a> shows each step on the review screen.

The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-swap-btc-usdt.md">BTC to USDT swap walkthrough</a> covers the reverse pair with the same checks.

## Read the rate and fees before you confirm

The review screen shows the conversion rate, the swap fee and the network fee. The rate is a snapshot: it can move before you confirm, so the rate shown at confirmation is the rate you get. Some fees are built into the rate and some appear as separate lines. Check which is which on the review screen.

## Choose the right USDT network

USDT exists on several blockchains, including TRC20 on Tron and ERC20 on Ethereum. Choose the network the recipient or the swap expects before you confirm. The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-usdt.md">Safe SeaFood Coin USDT network guide</a> compares TRC20 and ERC20 and lists the checks to complete.

Send USDT on the wrong network and the funds can be lost; the <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-wrong-network.md">wrong network recovery steps</a> explain what to do next.

## Confirm and track the swap

After you press Confirm, the wallet records the request and shows its status in history. The swap is completed by the liquidity source, and the received asset arrives at your wallet address on the network you chose. Keep the transaction record for your accounts. Use the <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest">current Safe SeaFood Coin release</a> so the Swap screen shows current limits.

## FAQ

### What rate does a swap use?

The rate quoted on the confirmation screen. Quotes move with the market, so confirm only when the figures match what you expect.

### What fees apply to a swap?

The review screen lists the swap fee and the network fee. Read both lines before you confirm.

### Are swaps available in my country?

Swap availability can depend on your country. Check the restrictions shown in the wallet before you start a swap.

### Can I lose money when I swap?

Yes. Crypto prices move, and a swap is final once confirmed. Use only amounts you can afford to lose.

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

- [USDT to BTC swap walkthrough](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-swap-usdt-btc.md)
- [BTC to USDT swap walkthrough](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-swap-btc-usdt.md)
- [Safe SeaFood Coin USDT network guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-usdt.md)
- [Wrong network recovery steps](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-wrong-network.md)
- [Current Safe SeaFood Coin release](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest)
