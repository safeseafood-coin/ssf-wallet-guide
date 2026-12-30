![Safe SeaFood Coin explorer lookup guide](assets/safe-seafood-coin-ssf-wallet-guide-article-banner.png)

# Safe SeaFood Coin Explorer: Look Up a Record

Find a harvest or treatment record by transaction ID.

## Downloads - v1.1.0.8

<p align="center"><a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`safe-seafood-wallet-v1.1.0.8-windows.exe`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`safe-seafood-wallet-v1.1.0.8-macos.dmg`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`safe-seafood-wallet-v1.1.0.8-linux.zip`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip) |


Download the current <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest">Safe SeaFood Coin Wallet release</a> to manage SSF records and transfers.

Open the project explorer and paste the transaction identifier for the record you want to check. The explorer shows the record entry, its timestamp and the fields stored on the chain. Use the transaction ID from the wallet history or from the document that came with the seafood.

<!-- ARTICLE-BODY-BEGIN -->

## Get the transaction identifier first

Every record and transfer has a transaction identifier. In the wallet, open the history list, select the entry and copy the identifier shown in the details. Keep the identifier with your business records so an inspector or buyer can verify the entry later. The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-blockchain.md">Safe SeaFood Coin blockchain guide</a> explains how records are written to the chain.

## Read a Safe SeaFood Coin record entry

Paste the identifier into the explorer search field and open the result. Check the record type first: a Shellfish and Seafood Harvest Tag or a Parasite Destruction Record. Then read the date, the parties and the product details stored in the entry. The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-harvest-tags.md">Safe SeaFood Coin harvest tag guide</a> explains what a harvest record contains.

## Use the explorer during an inspection

An inspector can check a record without asking for paper copies. Open the explorer on any connected device, enter the transaction identifier and compare the stored fields with the delivery documents. The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-inspectors.md">Safe SeaFood Coin inspector guide</a> lists the fields to compare first.

To manage SSF in your own wallet, get the <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest">current Safe SeaFood Coin release</a> for Windows, macOS or Linux.

## FAQ

### How do I read a Safe SeaFood Coin transaction record?

Open the explorer result, check the record type, the timestamp and the stored fields. The record type tells you whether it is a harvest tag or a treatment record.

### Where do I find the transaction ID?

Open the wallet history, select the entry and copy the identifier shown in the details panel.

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

- [Safe SeaFood Coin blockchain guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-blockchain.md)
- [Safe SeaFood Coin harvest tag guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-harvest-tags.md)
- [Safe SeaFood Coin inspector guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-inspectors.md)
- [Current Safe SeaFood Coin release](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest)
