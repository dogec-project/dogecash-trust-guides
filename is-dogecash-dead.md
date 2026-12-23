![Is DogeCash dead project status guide](assets/dogecash-wallet-article-banner.png)

# Is DogeCash Dead? Project Status and Latest Release

The current release, the active network and what still works.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


The <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a>, version 5.5.2, shows the current build and its publication date.

No. DogeCash is actively maintained, with DogeCash Wallet 5.5.2 published in December 2026 for Windows, macOS and Linux. The network keeps running proof of stake with masternodes, governance and SHIELD, and the official wallet still supports staking, masternode setup and in-wallet exchange.

<!-- ARTICLE-BODY-BEGIN -->

## The latest release shows current work

The release page on the dogec-project account lists the current version, its date and the files for each platform. The <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a> is the record that answers the status question: a project that publishes a current desktop build for all three platforms is active.

The build names and the release date are visible on that page, and the download table at the top of this guide repeats them. Any claim that the project stopped does not match the published release.

## The network keeps producing blocks and rewards

DOGEC runs on its own chain with proof of stake and a tier-two masternode network. Continuing to earn DOGEC on the current build works through staking, which the <a href="https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-guide.md">DogeCash staking guide</a> covers.

Masternodes still lock 15,000 DOGEC as collateral, earn block rewards and carry governance votes. Holders who do not run a server can stake from the desktop wallet or delegate through cold staking.

## What the current wallet still does

1. Stakes DOGEC from an unlocked, synced wallet.
2. Runs the masternode wizard, status view and start signal.
3. Manages cold staking delegation and undelegation.
4. Opens governance proposals and voting screens.
5. Sends SHIELD shielded transactions with zk-SNARKs.
6. Exchanges DOGEC to USDT, USD, EUR or GBP and supports bank cash-out.

The wallet also includes coin control, an address book, message signing, a CSV export view, a repair view and a launch integrity check for wallet.dat. What the project is and who uses it sits in the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/what-is-dogecash.md">what is DogeCash guide</a>.

## Moving an old install to the current release

An old build can stop at an old block height and look like an inactive project when the real cause is the version. Moving an old install to the current release is covered in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md">DogeCash wallet update guide</a>: back up wallet.dat, install 5.5.2 over the old build and keep the data folder in place.

## Why quiet forums do not mean a dead project

Public chat channels rise and fall, and a quiet channel says nothing about the code or the chain. The repository, the release page and the block explorer are the places that show current work, and all three are public on the dogec-project account.

## FAQ

### What is the latest DogeCash wallet version?

Version 5.5.2 is the current release, published in December 2026 for Windows, macOS and Linux.

### How do I know my wallet is current?

Compare the release page version with the version you installed. If yours is older, install the current build over it and keep your data folder.

### Is there a mobile wallet?

No. DogeCash Wallet is a desktop wallet for Windows, macOS and Linux.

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

- [DogeCash wallet update guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md)
- [What is DogeCash guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/what-is-dogecash.md)
- [DogeCash staking guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-guide.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
