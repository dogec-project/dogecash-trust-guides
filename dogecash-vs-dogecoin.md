![DogeCash Wallet vs Dogecoin comparison guide](assets/dogecash-wallet-article-banner.png)

# DogeCash vs Dogecoin: Chains Addresses and Differences

Two different coins, networks and address formats.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Run the DogeCash desktop wallet from its own <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a>, never from a Dogecoin download.

DogeCash (DOGEC) and Dogecoin (DOGE) are separate coins on separate chains with different address formats. DogeCash runs proof of stake with masternodes, governance and SHIELD, while Dogecoin uses proof of work; each coin needs its own wallet and never moves between the two networks.

<!-- ARTICLE-BODY-BEGIN -->

## Two coins, two chains

DogeCash launched in 2018 as its own network with the ticker DOGEC. The coin behind this wallet is covered in the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/what-is-dogecash.md">what is DogeCash guide</a>, including proof of stake, masternodes and governance.

Dogecoin is a different network with the ticker DOGE. The two chains share a name root and little else: separate nodes, separate supply and separate wallets keep them apart.

The <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a> installs DogeCash Core for the DOGEC chain, while Dogecoin Core is a separate download.

## Address formats and wallets do not overlap

A DOGE address sent to a DOGEC address cannot be recovered, which the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-sent-wrong-coin.md">wrong coin send facts</a> explain. The DogeCash send screen refuses a Dogecoin address and names the other chain in the warning.

The official wallet is the DogeCash Core desktop wallet for Windows, macOS and Linux, which the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md">which DogeCash is real guide</a> confirms. Dogecoin Core is a separate application for the Dogecoin network.

## DogeCash and Dogecoin side by side

| Feature | DogeCash | Dogecoin |
| --- | --- | --- |
| Ticker | DOGEC | DOGE |
| Consensus | Proof of stake with masternodes | Proof of work |
| Staking in the wallet | Yes | Not part of the protocol |
| Masternodes and governance | Yes | Not part of the protocol |
| Shielded transactions | SHIELD with zk-SNARKs | Not part of the protocol |
| Official desktop wallet | DogeCash Core | Dogecoin Core |

## Same name tokens on other chains

Tokens that borrow the DogeCash name on another chain are not DOGEC, as the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-fake-tokens.md">fake token guide</a> explains. A BCH CashTokens asset named DOGECASH cannot be held or moved by this wallet.

## FAQ

### Is DogeCash the same as Dogecoin?

No. DogeCash uses the ticker DOGEC on its own chain, while Dogecoin uses DOGE on a different chain. The two coins have separate wallets, addresses and supply.

### Can I send Dogecoin to a DogeCash address?

No. The two networks cannot see each other, and coins sent to an address of the other chain cannot be recovered. The send screen refuses a DOGE address before you send.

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

- [DogeCash wrong coin send facts](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-sent-wrong-coin.md)
- [Which DogeCash is real guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md)
- [DogeCash fake token guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-fake-tokens.md)
- [What is DogeCash guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/what-is-dogecash.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
