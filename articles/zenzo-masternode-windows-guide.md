![How to set up a ZENZO masternode on Windows](assets/zenzo-guide-article-banner.png)

# How to Set Up a ZENZO Masternode on Windows

Hold the collateral, write masternode.conf and start a ZENZO masternode from a Windows wallet.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Get the Windows installer from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

Most ZENZO masternode guides start on Windows because the wallet with the collateral runs there. Windows holds the collateral and the config; the node itself runs on a server or a machine that stays online. This guide covers the Windows side in order, from install to an enabled node.

<!-- ARTICLE-BODY-BEGIN -->

## Install ZENZO Core on Windows
Install the Windows release file first and let the wallet sync to the current block height. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-core-wallet-install-windows.md">ZENZO Core Windows install guide</a> covers the installer, SmartScreen and the first sync.

A synced wallet is required before the node can start, because the start command reads the chain state. Download the installer from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> first.

## Send the 15,000 ZNZ collateral
Create a new receiving address in ZENZO Core and send exactly 15,000 ZNZ to it. Wait for the confirmation and keep the wallet and its recovery words safe. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-collateral.md">ZENZO masternode collateral explainer</a> explains how the coins stay in your wallet while the node runs.

## Write the masternode configuration
Open Masternodes > Add masternode in ZENZO Core. Enter the alias, the server IP, the port and the masternode key. The wizard writes the matching lines into masternode.conf and zenzo.conf.

Restart ZENZO Core so it reads the new entries. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-setup-guide.md">ZENZO masternode setup guide</a> shows the full order and the server side that matches each entry.

## Start the node from the Masternodes panel
Unlock the wallet, open Masternodes and choose Start next to the alias. The panel checks the collateral, confirmations, config entries, unlock state and network visibility, then reports each result.

Once the checks pass, the node lists as enabled after a few minutes. If a check fails, the <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-not-enabled-fix.md">ZENZO masternode not enabled fixes</a> name the exact cause and the step that repairs it.

## ZENZO Windows masternode FAQ
### Can the masternode run on the same Windows computer?
Yes, on a computer that stays on with a public IP and open port. Most operators keep the wallet on Windows and run the node on a VPS.

### Does the wallet need to stay unlocked?
The wallet must be unlocked for the start command and when the node needs a restart. It can be locked while the node runs.

<!-- ARTICLE-BODY-END -->

## How to install ZENZO

### Windows
Quick install (CMD):

Run this in Command Prompt. The file downloads to your Downloads folder, so the folder you start in does not matter.

```cmd
curl -fLo "%USERPROFILE%\Downloads\setup.exe" https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe && start "" "%USERPROFILE%\Downloads\setup.exe"
```

Manual install:
1. Download <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe">zenzo-core-wallet-v2.1.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">release page</a>.

```cmd
certutil -hashfile "%USERPROFILE%\Downloads\setup.exe" SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg">zenzo-core-wallet-v2.1.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">release page</a>.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip && unzip -o app.zip && chmod +x zenzo-core-wallet && ./zenzo-core-wallet
```

Manual install:
1. Download <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip">zenzo-core-wallet-v2.1.1-linux.zip</a>.
2. Extract the archive.
3. Run `zenzo-core-wallet`.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">release page</a>.

```bash
sha256sum app.zip
```


## Related guides
- [ZENZO Core Windows install guide](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-core-wallet-install-windows.md)
- [ZENZO masternode setup guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-setup-guide.md)
- [ZENZO masternode collateral explainer](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-collateral.md)
- [ZENZO masternode not enabled fixes](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-not-enabled-fix.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
