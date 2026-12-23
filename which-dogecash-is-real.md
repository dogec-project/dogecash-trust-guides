![Which DogeCash is real official wallet guide](assets/dogecash-wallet-article-banner.png)

# Which DogeCash Is Real: Core Wallet vs the DogeCash App

The official desktop wallet and the names that are not it.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


The official DogeCash Core wallet comes from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> on the dogec-project account.

The real DogeCash is the DOGEC coin on the DogeCash network, and its official software is the DogeCash Core desktop wallet from the dogec-project release page. The third-party DogeCash App is not this project and no longer operates; same-name tokens on other chains are not DOGEC either.

<!-- ARTICLE-BODY-BEGIN -->

## The official DogeCash desktop wallet

The official software is DogeCash Core, the full-node desktop wallet for the DOGEC network, built for Windows, macOS and Linux. It is free, open source under the MIT license, and needs no account, no email and no custodian.

Get the official wallet from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a> page and confirm the file name matches the download table. The About screen in the wallet shows the official project domain, so the identity of the build is visible inside the app.

## What the third-party DogeCash App was

A separate product called the DogeCash App came from another publisher and is not part of this project. That app no longer operates, and no download of it is the official DogeCash wallet.

If you still have that app on a phone or computer, it holds no connection to DogeCash Core. DOGEC lives in the desktop wallet with wallet.dat and its passphrase.

## Tokens with the DogeCash name on other chains

Tokens using the DogeCash name on other chains, which the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-fake-tokens.md">fake token guide</a> covers, are not DOGEC. A BCH CashTokens asset named DOGECASH is a different asset on the Bitcoin Cash chain and cannot be moved by this wallet.

## How to check the software before you install

1. Open the dogec-project account and its release page.
2. Confirm the release tag and the file name for your system.
3. Compare the SHA-256 value of the file with the value on the release page.
4. Open the wallet and check the About screen.

The <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md">DogeCash wallet safety check</a> explains the comparison step by step and what the About screen should show. A file from a chat message or a mirror is not the release file until its checksum matches.

## DOGEC is not DOGE

Dogecoin is a different coin and network, as the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-dogecoin.md">DogeCash vs Dogecoin comparison</a> notes.

What the real DOGEC coin is, covered in the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/what-is-dogecash.md">what is DogeCash guide</a>, sits on its own chain with proof of stake and masternodes.

## FAQ

### Is the DogeCash App the same as DogeCash Core?

No. The DogeCash App was a third-party product from another publisher, not this project, and it no longer operates. The official software is DogeCash Core from the dogec-project release page.

### Is there a mobile wallet that supports DogeCash?

No. DogeCash Core is a desktop wallet for Windows, macOS and Linux, and no official mobile app exists.

### What wallets hold DOGEC?

DogeCash Core is the official wallet for DOGEC. Any other app or token that uses the name is not the project software.

<!-- ARTICLE-BODY-END -->

## How to install DogeCash Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe">dogecash-core-wallet-v5.5.2-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `d3f1a7248e4967807580826163dc65447684d12f8fc56bbd4fee596be530ac8a`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg">dogecash-core-wallet-v5.5.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `a9b2e0ab2f72476ccf5cdb4746adf9c9d1399321e8e6c02b5f6f47cc924d59b2`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip && unzip -o app.zip && chmod +x dogecash-5.5.1/bin/dogecash-qt && ./dogecash-5.5.1/bin/dogecash-qt
```

Manual install:
1. Download <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip">dogecash-core-wallet-v5.5.2-linux.zip</a>.
2. Extract the archive.
3. Run `dogecash-5.5.1/bin/dogecash-qt`.

Check the download: run the command below and compare the result with `cf144ad96752f18892bc92ab284f9aa7e9db7f9ccdb8eaf03ea224d7d3f49fe9`.

```bash
sha256sum app.zip
```


## Related guides

- [DogeCash fake token guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-fake-tokens.md)
- [DogeCash wallet safety check](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md)
- [DogeCash vs Dogecoin comparison](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-dogecoin.md)
- [What is DogeCash guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/what-is-dogecash.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
