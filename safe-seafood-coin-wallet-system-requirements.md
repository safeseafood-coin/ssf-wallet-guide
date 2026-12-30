![Safe SeaFood Coin wallet system requirements guide](assets/safe-seafood-coin-ssf-wallet-guide-article-banner.png)

# Safe SeaFood Coin Wallet System Requirements

Check your computer before you install the SSF wallet.

## Downloads - v1.1.0.8

<p align="center"><a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`safe-seafood-wallet-v1.1.0.8-windows.exe`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`safe-seafood-wallet-v1.1.0.8-macos.dmg`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`safe-seafood-wallet-v1.1.0.8-linux.zip`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip) |


Download the current <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest">Safe SeaFood Coin Wallet release</a> for your operating system.

The Safe SeaFood Coin Wallet runs on 64-bit Windows 10 (1909) or later, macOS 12 or later, and x64 Linux such as Ubuntu 20.04 or later. Check your version and free disk space first, then download the file that matches your system. An unsupported system can crash, lose data or fail to update.

<!-- ARTICLE-BODY-BEGIN -->

## Supported operating systems

The current release v1.1.0.8 ships three desktop builds. Get them from the <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest">official Safe SeaFood Coin Wallet release</a> page only.

| Platform | Requirements | Installer file |
| --- | --- | --- |
| Windows | Windows 10 (1909) or later, 64-bit | safe-seafood-wallet-v1.1.0.8-windows.exe |
| macOS | macOS 12 or later | safe-seafood-wallet-v1.1.0.8-macos.dmg |
| Linux | x64, Ubuntu 20.04 or later, or equivalent | safe-seafood-wallet-v1.1.0.8-linux.zip |

## Check your device before installation

On Windows, open Settings, System, About and confirm the Windows version and 64-bit system type. On macOS, open the Apple menu, About This Mac and confirm macOS 12 or later. On Linux, run uname -m and confirm x86_64, then check your distribution version.

The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-windows-wallet.md">Safe SeaFood Coin Windows wallet guide</a> covers the full Windows installer process step by step.

For Apple computers, follow the <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-macos-wallet.md">Safe SeaFood Coin macOS wallet guide</a> to install the DMG file safely.

For Linux, use the <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-linux-wallet.md">Safe SeaFood Coin Linux wallet guide</a> to extract the ZIP file and run the wallet.

## Free space and a stable connection

Keep at least a few hundred megabytes free for the wallet and future updates. Leave the download running until the file is complete, and keep your device connected to power during the install. The <a href="https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-wallet-download.md">Safe SeaFood Coin wallet download page</a> lists all three files with their checksums.

## FAQ

### How do I check my device before installing the Safe SeaFood Coin Wallet?

Confirm the operating system version for your platform and the 64-bit or x64 architecture. Then compare your system with the table above before you download.

### Will the wallet run on a 32-bit computer?

No. The official release provides 64-bit Windows, macOS and x64 Linux builds only.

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

- [Safe SeaFood Coin wallet download page](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-wallet-download.md)
- [Safe SeaFood Coin Windows wallet guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-windows-wallet.md)
- [Safe SeaFood Coin macOS wallet guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-macos-wallet.md)
- [Safe SeaFood Coin Linux wallet guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-linux-wallet.md)
- [Current Safe SeaFood Coin release](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest)
