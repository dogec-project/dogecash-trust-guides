![DogeCash Wallet download safety check guide](assets/dogecash-wallet-article-banner.png)

# Is the DogeCash Wallet Safe? Verify the Official Download

Check the file, the release page and the About screen.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Download only from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a> page on the dogec-project account.

The official DogeCash Wallet is free, open source under the MIT license, and built for Windows, macOS and Linux, with no account and no custodian. Download it only from the dogec-project release page, compare the SHA-256 value shown there, and ignore anyone who asks for wallet.dat or your passphrase.

<!-- ARTICLE-BODY-BEGIN -->

## Download only from the main repository release

The <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a> page on the dogec-project account is the one source for the official files. Pick the installer for your system, and ignore copies from chat messages, video descriptions or other download pages, because the release page publishes the file names and their SHA-256 values.

1. Open the dogec-project account and the release page.
2. Read the release tag and the file names in the download table.
3. Pick the file for Windows, macOS or Linux.

## Compare the SHA-256 value before you install

Each release file has a SHA-256 value printed on the release page. Compute the value of your downloaded file with your system's checksum tool and compare the two strings; a single different character means the file is not the release file.

The Windows install flow, including the security prompt, sits in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-install-windows.md">DogeCash Windows install steps</a>. On macOS and Linux the same checksum comparison applies before you open the file.

## Why the operating system warns you

Windows and macOS warn about applications from publishers they do not recognise, and many open-source desktop tools trigger the same prompt. The warning is about publisher registration, not about the file contents, so compare the SHA-256 value with the release page and continue the setup when the values match.

A warning is also a prompt to check the file if it came from anywhere else. Delete a file that came from a mirror without a matching checksum, then download again from the release page.

## Check the About screen after launch

The About screen inside the wallet shows the official project domain, which confirms that the app you opened is DogeCash Core. The wallet also performs its own checks on launch: it verifies wallet.dat integrity, compares its chain height and shows a fork warning on a wrong chain.

## Avoid look-alike apps and tokens

Avoid look-alike names, which the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md">which DogeCash is real guide</a> lists beside the official wallet. A separate app called the DogeCash App was a third-party product and no longer operates.

Why a same-name token is not DOGEC appears in the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-fake-tokens.md">fake token guide</a>. A token on another chain cannot be moved by DogeCash Wallet and carries no connection to this project.

## Keep wallet.dat and the passphrase private

What wallet.dat and the passphrase can and cannot recover is covered in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-seed-phrase.md">seed phrase facts</a>. The file holds your keys, the passphrase protects it, and DogeCash has no seed phrase and no recovery service.

Never send wallet.dat, the passphrase or a screenshot of either to anyone. No support channel, exchange or recovery service needs the file to answer a normal wallet question.

## FAQ

### Why does Windows warn me before the installer runs?

Windows warns about publishers it does not recognise, and many open-source desktop tools trigger the same prompt. Compare the file name and SHA-256 value with the release page, then continue the setup if they match.

### Is DogeCash Wallet open source and free?

Yes. The wallet is free, open source under the MIT license, and the source code is public on the dogec-project account.

### Do I need an account to use it?

No. The wallet needs no account and no email; your keys stay in wallet.dat on your own computer.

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

- [DogeCash Windows install steps](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-install-windows.md)
- [Which DogeCash is real guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md)
- [DogeCash fake token guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-fake-tokens.md)
- [DogeCash seed phrase facts](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-seed-phrase.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
