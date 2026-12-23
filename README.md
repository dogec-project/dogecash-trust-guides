![DogeCash trust and safety guides](assets/dogecash-wallet-staking-proof-of-stake-desktop-hub-banner.png)

# DogeCash Trust Guides

Check the official wallet, tell real DOGEC from look-alikes and send safely.

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


> Every guide below starts with the same first step: install the current DogeCash Wallet release.

## Which trust questions this guide set answers

These guides answer the questions that come before and around a transaction: which software is the real DogeCash wallet, which coin is really DOGEC, how to check a download before it runs, and what happens when a coin from another chain lands at a DOGEC address. They cover DogeCash against Dogecoin, DogeCash against PIVX, same-name tokens on other chains, the third-party DogeCash App that no longer operates, and the current project status. Each article opens with the short answer, then gives the steps or the evidence in plain words, and ends with the next action. The official wallet is free, open source under the MIT license, and keeps your keys in wallet.dat with a passphrase, so several guides explain how to keep that file private.

## Which coin, which wallet and which chain

- [DogeCash vs Dogecoin: Chains Addresses and Differences](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-dogecoin.md) compares the two coins in a neutral table and explains why the networks never mix.
- [DogeCash vs PIVX: Codebase Staking and Wallet Differences](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-pivx.md) explains how the two proof-of-stake networks relate and why each needs its own wallet.
- [Which DogeCash Is Real: Core Wallet vs the DogeCash App](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md) identifies the official desktop wallet and the third-party app that no longer operates.
- [What Is DogeCash? DOGEC Coin Supply and Utility](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/what-is-dogecash.md) covers the DOGEC coin, proof of stake, masternodes, governance and SHIELD.

## Safe downloads and wrong assets

- [Is the DogeCash Wallet Safe? Verify the Official Download](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md) walks through the SHA-256 check, the security prompt and the About screen.
- [Is a DOGECASH Token Real? BCH CashTokens and Look-Alikes](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-fake-tokens.md) explains why a same-name token on another chain is not DOGEC.
- [Sent DOGE to a DogeCash Address: What Can You Do?](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-sent-wrong-coin.md) states the honest limit on wrong-chain sends and how the send screen prevents one.

## Project status

- [Is DogeCash Dead? Project Status and Latest Release](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/is-dogecash-dead.md) shows the current release, the active network and what the wallet still does.

## Check a download before you install

1. Open the release page from the main repository and read the file name for your system.
2. Compare the SHA-256 value of your downloaded file with the value printed on the release page.
3. Confirm the About screen inside the wallet shows the official project domain.
4. Ignore mirrors, chat attachments and download pages that do not carry the matching checksum.

The [DogeCash wallet safety check](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md) expands each step and explains why Windows and macOS show a publisher warning for open-source tools. A matching checksum is the difference between the release file and a copy of unknown origin.

A checksum is a fingerprint of the file contents. The release page prints the SHA-256 value for each installer, and your system computes the same value from your downloaded copy. One different character means the file is not the release file, even when the name and size look right.

## Common problems and quick fixes

| Symptom | First fix |
| --- | --- |
| Windows warns before the installer runs | Compare the SHA-256 value with the release page, then continue the setup |
| A token named DOGECASH will not move | A token on another chain is not DOGEC; use the official desktop wallet for DOGEC |
| Coins sent from another chain | A wrong-chain send cannot be recovered from this wallet; check addresses before sending |
| A similar app asks for wallet.dat | The project never asks for the file or the passphrase; use the release page only |

## Questions people ask

### Is the DogeCash App the same as DogeCash Core?

No. The DogeCash App was a third-party product from another publisher and no longer operates. DogeCash Core from the release page is the official desktop wallet.

### Is DogeCash the same as Dogecoin?

No. DogeCash uses the ticker DOGEC on its own chain, while Dogecoin uses DOGE on a different chain with different wallets and addresses. The [DogeCash vs Dogecoin comparison](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-dogecoin.md) lists the differences.

### Why does the project never ask for wallet.dat?

The wallet file holds your keys, so anyone who receives it can try to open your coins, and no legitimate support step needs it. Keep wallet.dat and its passphrase on your own computer.

### Can I use a mobile wallet for DOGEC?

No. DogeCash Core is a desktop wallet for Windows, macOS and Linux, and no official mobile app exists. The [which DogeCash is real guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md) covers the names that are not the project.

## About and license

These guides describe the official DogeCash Core desktop wallet for the DOGEC network, developed on the dogec-project GitHub account. The wallet and its documentation are released under the MIT license, with the full license text in the main repository COPYING file.
