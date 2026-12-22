![ZENZO masternode collateral explainer](assets/zenzo-guide-article-banner.png)

# ZENZO Masternode Collateral: 15000 ZNZ Explained

What the 15,000 ZNZ collateral does, where it stays and how it earns the masternode reward share.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Hold the collateral in the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

A ZENZO masternode locks a collateral of 15,000 ZNZ. The coins never leave your wallet: they sit in a local address under your keys, and the server node proves control of that collateral to the network. In return the node takes 65% of each block reward, while 35% goes to stakers.

<!-- ARTICLE-BODY-BEGIN -->

## Where the 15,000 ZNZ collateral stays
The collateral stays in the wallet where you sent it. You keep the keys, the address and the recovery words. The masternode key in masternode.conf proves that the server node matches the wallet that holds the collateral.

Because the coins stay in your wallet, the node server never sees the private keys. Back up that wallet and store the recovery words offline. Get the wallet from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> before you send the collateral.

## Buy and send the collateral
You need exactly 15,000 ZNZ in one transaction. Where the coin can be acquired today is covered in the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/where-to-buy-zenzo.md">where to buy ZENZO guide</a>, which explains how to check a market and how the in-wallet swap fits in.

Send the full 15,000 ZNZ to a fresh receiving address and wait for the confirmation. A partial amount or a split across addresses does not count as collateral.

## How the collateral earns rewards
Each block reward splits 35% to stakers and 65% to masternodes. The masternode share is divided across the enabled masternodes on the network, so the reward per node depends on the node count. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-roi.md">ZENZO masternode ROI guide</a> shows the calculation with stated inputs.

The collateral is locked for as long as the node runs. To move the coins, stop the node first and wait until the collateral is no longer tied to a running masternode.

## Keep the collateral safe through updates
Install the current release over the old version and keep the data folder, so the collateral address and masternode.conf stay in place. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-setup-guide.md">ZENZO masternode setup guide</a> covers the wallet, config and start steps in order.

After an update, open Masternodes and check that the node still lists as enabled. A failed check points to a config or sync problem rather than a problem with the coins.

## ZENZO collateral FAQ
### Is the collateral spent when the masternode starts?
No. The collateral stays at your address and is locked while the node runs.

### Can two masternodes share one collateral?
No. Each enabled masternode needs its own 15,000 ZNZ collateral in its own address.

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
- [Where to buy ZENZO](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/where-to-buy-zenzo.md)
- [ZENZO masternode setup guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-setup-guide.md)
- [ZENZO masternode ROI guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-roi.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
