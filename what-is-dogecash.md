![What is DogeCash DOGEC coin guide](assets/dogecash-wallet-article-banner.png)

# What Is DogeCash? DOGEC Coin Supply and Utility

The coin, the network and the official desktop wallet.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Get the official DOGEC desktop wallet from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> on the dogec-project account.

DogeCash is a cryptocurrency network launched in 2018 with the ticker DOGEC. It uses proof of stake with a tier-two masternode network, decentralized governance and SHIELD shielded transactions, and its official software is the free DogeCash Core desktop wallet for Windows, macOS and Linux.

<!-- ARTICLE-BODY-BEGIN -->

## The DOGEC coin and its network

DogeCash is its own blockchain with its own coin, ticker DOGEC, and its own nodes and addresses. It launched in 2018 and runs an open, public chain that anyone can join with the desktop wallet.

DOGEC pays staking rewards, masternode rewards and governance funding on the network. The coin supply and emission schedule are set by the network rules, and the DogeCash block explorer shows the live supply.

## Proof of stake and masternodes

Holders earn DOGEC through proof of stake, which the <a href="https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-guide.md">DogeCash staking guide</a> explains. The wallet stakes while it is unlocked, running and fully synced, and no minimum balance is required.

The network also has a tier-two masternode layer. Each masternode locks 15,000 DOGEC as collateral, runs on a dedicated server, and earns block rewards. Masternodes also carry the governance votes of the network.

## Governance and SHIELD privacy

The network runs a decentralized governance system built on the masternodes, with proposals and voting handled in the wallet. Node operators vote on how the network funds work and projects.

The SHIELD privacy feature, covered in the <a href="https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-shield-privacy.md">SHIELD privacy guide</a>, adds shielded transactions to the wallet through zk-SNARKs. You choose per transaction whether to use the shielded option.

## What the official desktop wallet does

The DoGEC wallet from the release page is DogeCash Core, a full-node wallet for Windows, macOS and Linux. Install the build from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> and the wallet creates wallet.dat and its data folder on first run.

The wallet includes staking controls, a masternode wizard and status view, cold staking delegation, governance screens, SHIELD transactions, exchange from DOGEC to USDT, USD, EUR or GBP and a bank cash-out journey. It also has coin control, an address book, receive and send screens, message signing and a CSV export view.

## How DogeCash differs from Dogecoin

Comparing DogeCash with the better-known coin is the job of the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-dogecoin.md">DogeCash vs Dogecoin comparison</a>. DogeCash uses proof of stake with masternodes and governance, while Dogecoin uses proof of work, and the two coins never share a chain or an address.

## Is DogeCash still active?

Current project status and latest version are covered in the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/is-dogecash-dead.md">is DogeCash dead guide</a>. The project is actively maintained, and version 5.5.2 was published in December 2026.

## FAQ

### What is a core wallet?

A core wallet is the full-node desktop wallet for a coin: it downloads and checks the chain itself and stores your keys in wallet.dat. DogeCash Core does that and adds staking, masternodes, governance and exchange.

### Does DogeCash use proof of stake?

Yes. DogeCash uses proof of stake with a tier-two masternode network, and the wallet stakes when unlocked, running and synced.

### What is the DogeCash max supply?

The DogeCash network rules set the coin supply and emission, and the block explorer shows the live supply. The wallet does not change those rules.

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

- [DogeCash vs Dogecoin comparison](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-dogecoin.md)
- [DogeCash staking guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-guide.md)
- [SHIELD privacy guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-shield-privacy.md)
- [Is DogeCash dead guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/is-dogecash-dead.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
