![DogeCash Wallet wrong chain send guide](assets/dogecash-wallet-article-banner.png)

# Sent DOGE to a DogeCash Address: What Can You Do?

Why a wrong-chain send cannot be recovered, and how to avoid one.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


The <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> refuses a Dogecoin address in the send screen before a transaction is built.

Coins sent from another chain, such as DOGE, to a DogeCash address cannot be recovered from the DogeCash wallet. The two networks are separate ledgers, so DogeCash nodes never see a Dogecoin transaction; the only real protection is the address check before you send.

<!-- ARTICLE-BODY-BEGIN -->

## Why the two networks cannot see each other

A DogeCash address belongs to the DOGEC network and a Dogecoin address belongs to the DOGE network. Coins sent to an address of the other chain never reach the wallet that shows that address, which the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-dogecoin.md">DogeCash vs Dogecoin comparison</a> sets out.

The receiving wallet has no key for the other chain and no path to the transaction, so no setting in DogeCash Core can bring those coins back. This is a property of separate blockchains, not a fault in the wallet.

## What the send screen does before you send

The send screen in the current wallet from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a> checks the address format and refuses a Dogecoin (DOGE) address with a warning that names the other chain. That check stops the most common wrong-chain send before any coins move.

Other wrong-asset mistakes use the same name on another chain, and the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-fake-tokens.md">fake token guide</a> covers those cases. A DOGECASH token on another chain is not DOGEC and cannot be recovered here either.

## Check the address format before you send

1. Open the receive screen in the wallet that holds the coins.
2. Copy the address from that screen, not from an old message or an exchange page.
3. Confirm the address comes from the DogeCash wallet, as the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-address.md">DogeCash wallet address guide</a> shows.
4. Paste it into the DogeCash send screen and read the warning line before you confirm.

## Stay clear of people who offer to recover the coins

After a wrong-chain send, offers appear that promise to recover the coins for a fee or for access to your wallet. The <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md">DogeCash wallet safety check</a> states the honest rule: no one can recover coins from another chain, and the project never asks for wallet.dat or the passphrase.

Keep a record of the transaction ID from the sending wallet in case the other chain's support asks about it. Do not pay anyone who says a tool can undo the send.

## FAQ

### Can I recover DOGE sent to a DogeCash address?

No. DogeCash nodes never see a Dogecoin transaction, so the coins cannot be recovered from this wallet. Treat a wrong-chain send as final and check addresses before every send.

### Why did my send go to the wrong address?

The address was copied from another network, another wallet or an old message. The current send screen refuses a DOGE address, so a mismatched address that still sends points to a clipped or edited value.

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
- [DogeCash fake token guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-fake-tokens.md)
- [DogeCash wallet address guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-address.md)
- [DogeCash wallet safety check](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
