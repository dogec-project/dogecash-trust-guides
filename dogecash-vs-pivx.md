![DogeCash Wallet vs PIVX comparison guide](assets/dogecash-wallet-article-banner.png)

# DogeCash vs PIVX: Codebase Staking and Wallet Differences

How the two proof-of-stake networks relate and differ.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


DogeCash needs its own desktop wallet from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a>, whatever other wallets you use.

DogeCash and PIVX are separate proof-of-stake networks with their own coins, wallets and addresses. DogeCash and PIVX both use proof of stake with masternodes, and each project runs its own chain with its own wallet and addresses; a PIVX wallet never holds DOGEC.

<!-- ARTICLE-BODY-BEGIN -->

## Separate chains and separate wallets

Both projects grew from the same family of proof-of-stake wallets, so their desktop wallets look related. The coins, chains and nodes stay separate: PIVX holds PIVX, and DogeCash Core holds DOGEC on the DogeCash network.

Install the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a> for the DOGEC chain before you move any coins.

The coin and its features are covered in the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/what-is-dogecash.md">what is DogeCash guide</a>. DogeCash launched in 2018, is free and open source under the MIT license, and runs on Windows, macOS and Linux.

## What DogeCash adds on its own chain

DogeCash uses proof of stake with a tier-two masternode network and a decentralized governance system. Masternodes lock 15,000 DOGEC as collateral and carry governance votes, which the <a href="https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-masternode-setup.md">DogeCash masternode setup guide</a> covers.

Holders earn through staking from an unlocked, synced wallet, covered in the <a href="https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-guide.md">DogeCash staking guide</a>. The wallet also includes SHIELD shielded transactions and in-wallet exchange to USDT or fiat.

## DogeCash and PIVX side by side

| Feature | DogeCash | PIVX |
| --- | --- | --- |
| Ticker | DOGEC | PIVX |
| Consensus | Proof of stake with masternodes | Proof of stake with masternodes |
| Staking in the wallet | Yes | Yes |
| Masternode tier | Yes | Yes |
| Official desktop wallet | DogeCash Core | PIVX Core |
| Supported platforms | Windows, macOS, Linux | Windows, macOS, Linux |

## Moving between the two wallets

A wallet file from one project does not hold keys for the other network, so keep one backup for each wallet you own. The DogeCash backup path uses wallet.dat and its passphrase in the DogeCash data directory.

When you check an address, confirm it belongs to the DogeCash network before you send. The receive screen in DogeCash Core generates a DogeCash address, and the address book stores only the contacts you add there.

## FAQ

### Is DogeCash the same as PIVX?

No. DogeCash and PIVX are different projects with different coins, chains and wallets. A PIVX address or wallet does not hold or move DOGEC.

### Can I use a PIVX wallet for DOGEC?

No. Use DogeCash Core from the DogeCash Wallet release, because a PIVX wallet does not connect to the DogeCash network or hold DOGEC.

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

- [What is DogeCash guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/what-is-dogecash.md)
- [DogeCash masternode setup guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-masternode-setup.md)
- [DogeCash staking guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-guide.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
