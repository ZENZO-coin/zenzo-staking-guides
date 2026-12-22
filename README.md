![ZENZO staking guides hub](assets/zenzo-wallet-guides-hub-banner.png)

# ZENZO Staking and Masternode Guides: Earn ZNZ Rewards

Ten guides on staking ZNZ from a wallet and on running a 15,000 ZNZ masternode.

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


> Staking and masternode tools ship inside the current release. Download it above before you start.

## What these staking and masternode guides cover
ZENZO secures its chain with proof of stake. Every block reward splits 35% to stakers and 65% to masternodes. Staking is the simple path: keep coins in a synced ZENZO Core wallet and the wallet takes part in producing blocks after a 3-hour minimum coin age and 50 confirmations. A masternode is the operator path: lock a 15,000 ZNZ collateral in your wallet, run a node on a server with a public IP and earn the masternode share of each block. These guides cover both paths from start to finish. They show how the Staking tab reports eligibility, how to work through a reward estimate with stated inputs, how to set up and troubleshoot a masternode, and what a node does for the network beyond its rewards. Every guide is written for the current release, version 2.1.1, whose staking dashboard and Masternodes panel show the live status of each step. Rewards are not a fixed rate: the share of each block reward that reaches a wallet depends on the total coins staking across the network, and the masternode share is divided across the enabled nodes. The calculator and ROI guides show how to work through those figures with stated inputs, and the not staking and not enabled fixes cover the failures operators meet most.

## Guides by task
### Stake ZNZ from a wallet
- The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md">ZENZO staking guide</a> explains how staking works, how to start from a funded wallet and how pool staking fits in.
- The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-wallet-not-staking-fix.md">ZENZO wallet not staking fixes</a> work through the Staking tab, sync, coin age, maturity and cold staking settings in order.
- The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-calculator.md">ZENZO staking calculator guide</a> shows which inputs set a reward estimate and how to work through one example.

### Run a ZENZO masternode
- The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-setup-guide.md">ZENZO masternode setup guide</a> takes you from the collateral transaction and config files to a started node.
- The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-collateral.md">ZENZO masternode collateral explainer</a> explains the 15,000 ZNZ lock and how the coins stay in your own wallet.
- The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-vps-guide.md">ZENZO masternode VPS guide</a> installs the daemon on a rented server, places the config and opens the port.
- The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-windows-guide.md">ZENZO masternode Windows guide</a> covers the wallet side for operators who keep their collateral on Windows.

### Fix the node and read the returns
- The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-not-enabled-fix.md">ZENZO masternode not enabled fixes</a> check the five conditions a node needs: collateral, confirmations, config, wallet lock and network visibility.
- The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-roi.md">ZENZO masternode ROI guide</a> sets out the inputs for a reward estimate and what changes the result.
- The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-purpose.md">ZENZO masternode purpose explainer</a> covers the services a node provides: validation, fast transactions, private transactions and voting.

## Common staking symptoms and where to look
| Symptom | Where the fix lives |
| --- | --- |
| Staking switch is on but nothing stakes | Check sync, coin age and maturity in the not staking fixes. |
| New coins wait before staking | Coins need 50 confirmations and a 3-hour minimum age. |
| Node stays MISSING after start | Unlock the wallet and compare both config files using the not enabled fixes. |
| Node shows ENABLED but earns nothing | Check that the server stays online and synced. |
| No fixed reward rate found | Rewards move with network weight; use the calculator and ROI guides. |

## Questions about ZENZO staking and masternodes
### How much ZNZ does a masternode need?
A masternode locks exactly 15,000 ZNZ as collateral in a wallet you control. The server node never holds the coins.

### How long before new coins can stake?
Newly received or produced coins need 50 confirmations and a 3-hour minimum age. The Staking tab counts both down for you.

### Is staking the same as running a masternode?
No. Staking uses coins in a wallet that stays open; a masternode locks 15,000 ZNZ and runs a server with a public IP address.

### Can a masternode run on a home computer?
Yes, on a computer that stays on with a public IP address and an open network port. Many operators keep the collateral wallet on Windows and run the node on a rented VPS.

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


## About and license
These guides are published by the ZENZO-coin GitHub account for ZENZO holders and node operators. ZENZO Core is released under the MIT license. The other hubs are the [ZENZO wallet guides](https://github.com/ZENZO-coin/zenzo-wallet-guides) and the [ZENZO coin guides](https://github.com/ZENZO-coin/zenzo-coin-guides).
