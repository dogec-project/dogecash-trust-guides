![DogeCash Wallet fake token guide](assets/dogecash-wallet-article-banner.png)

# Is a DOGECASH Token Real? BCH CashTokens and Look-Alikes

Why a same-name token is not DOGEC and cannot be moved here.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


The official wallet only holds DOGEC on its own chain, which the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> provides.

No. A DOGECASH token on another chain, such as a BCH CashTokens asset, is not DOGEC and cannot be held or moved by the DogeCash wallet. DOGEC exists only on the DogeCash chain; a token with the same name on another network is a different asset with no value in this wallet.

<!-- ARTICLE-BODY-BEGIN -->

## What a same-name token on another chain is

Other blockchains let anyone create a token and give it any name. A BCH CashTokens asset named DOGECASH is a token on the Bitcoin Cash chain, created outside this project, with its own supply and its own market.

Install the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a> to hold and move DOGEC on its own chain.

That token is not the DOGEC coin and has no connection to the DogeCash network. The DogeCash wallet holds DOGEC on its own chain, and no screen in it can move a token from another chain.

## Where a lookalike token shows up in a wallet

A lookalike asset appears inside a wallet for the chain that hosts it, so a BCH wallet shows a DOGECASH CashToken after someone sends it there. The holder then tries to move or sell it and finds no market or no working path.

The <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md">which DogeCash is real guide</a> lists the official software and the look-alike names in one place. The real software is DogeCash Core, the official desktop wallet for the DOGEC network.

## The other wrong-asset mistake with a similar name

People also send DOGE, the Dogecoin coin, to a DOGEC address, which the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-sent-wrong-coin.md">wrong coin send facts</a> cover. The DogeCash send screen refuses a Dogecoin address and names the other chain in the warning.

Ticker look-alikes follow the same pattern on exchanges and chat groups, so match the full name and the chain, not just a short symbol. A coin on the DogeCash network carries DOGEC; anything else is a separate asset.

## Why Dogecoin is a separate case

Dogecoin is a well-known separate coin on its own network, which the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-dogecoin.md">DogeCash vs Dogecoin comparison</a> explains. It is not a token on DogeCash and not a version of DOGEC, so the two never mix in one wallet.

## FAQ

### I hold a DOGECASH token. Is that this coin?

No. A token named DOGECASH on another chain is a different asset and cannot be moved or sold through DogeCash Wallet. Only DOGEC on the DogeCash chain works in DogeCash Core.

### Why can't I move my DOGECASH token?

The token sits on another chain with its own rules and possibly no market. DogeCash Core does not connect to that chain, so it cannot see or spend the token.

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

- [Which DogeCash is real guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md)
- [DogeCash wrong coin send facts](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-sent-wrong-coin.md)
- [DogeCash vs Dogecoin comparison](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-dogecoin.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
