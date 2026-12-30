![Safe SeaFood Coin harvest tags guide](assets/safe-seafood-coin-ssf-wallet-guide-article-banner.png)

# Safe SeaFood Coin Harvest Tags: A Practical Explainer

What a shellfish and seafood harvest tag records on the SSF chain.

## Downloads - v1.1.0.8

<p align="center"><a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`safe-seafood-wallet-v1.1.0.8-windows.exe`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`safe-seafood-wallet-v1.1.0.8-macos.dmg`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`safe-seafood-wallet-v1.1.0.8-linux.zip`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip) |


Download the current <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest">Safe SeaFood Coin Wallet release</a> to manage SSF on the network.

A Shellfish and Seafood Harvest Tag records where and when seafood was harvested and who issued the tag. Safe SeaFood Coin writes these tags to its own blockchain so a buyer or inspector can look them up by transaction identifier. The second record type is the parasite destruction record, covered in its own guide.

<!-- ARTICLE-BODY-BEGIN -->

## What a harvest tag contains

A harvest tag carries the harvest date, the harvest area, the quantity and the harvester details. These are the facts an inspector checks when a delivery is questioned. On Safe SeaFood Coin, the tag details are written to the chain as a record that stays retrievable. The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-traceability.md">Safe SeaFood Coin traceability guide</a> shows how the tag fits the full harvest to inspection flow.

## When a harvest tag is created

A harvester issues the tag at the point of harvest. The tag travels with the product through transport and delivery. A restaurant or buyer can check the tag before accepting a delivery, and an inspector can verify it later without asking for paper copies. The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-restaurants.md">Safe SeaFood Coin restaurant guide</a> explains how a buyer uses the record.

## How the tag links to the other record

Where a treatment step is required, the parasite destruction record is created after the harvest tag. Both records sit in the same system and can be checked by transaction identifier. The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-parasite-records.md">Safe SeaFood Coin parasite destruction guide</a> covers the treatment record.

## Who checks a harvest tag

Inspectors look up the tag on the explorer and compare the stored fields with the delivery documents. The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-inspectors.md">Safe SeaFood Coin inspector guide</a> lists the fields to compare first.

Get the wallet from the <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest">official Safe SeaFood Coin release</a> if you also hold SSF.

## FAQ

### Do I need to be a crypto user to record harvest tags?

Business users record harvest tags through the project's business record flow. Holding SSF in the wallet is a separate function.

### What are shellfish and seafood harvest tags?

Records issued at the point of harvest that show where, when and by whom seafood was harvested.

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

- [Safe SeaFood Coin traceability guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-traceability.md)
- [Safe SeaFood Coin parasite destruction guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-parasite-records.md)
- [Safe SeaFood Coin restaurant guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-restaurants.md)
- [Safe SeaFood Coin inspector guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-inspectors.md)
- [Current Safe SeaFood Coin release](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest)
