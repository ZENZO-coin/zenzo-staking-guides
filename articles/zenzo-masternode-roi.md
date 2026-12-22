![ZENZO masternode ROI guide](assets/zenzo-guide-article-banner.png)

# ZENZO Masternode ROI: How to Estimate the Return

Set the inputs, work through the reward share and see what changes the result.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Check the reward figures against the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

A ZENZO masternode locks 15,000 ZNZ and earns the 65% masternode share of block rewards. How fast that pays back depends on three things you can state: the block reward, the number of active masternodes and the running cost of the server. ZENZO publishes no guaranteed return, and any ROI figure is an estimate with inputs attached.

<!-- ARTICLE-BODY-BEGIN -->

## Inputs for a ZENZO masternode estimate
- Block reward: what each block pays, with 65% going to masternodes.
- Block time: ZENZO targets 1-minute blocks, or 1,440 a day.
- Active masternodes: the count in the Masternodes panel.
- Running cost: the monthly price of the VPS and any extras.
- Collateral: 15,000 ZNZ locked while the node runs.

Put the inputs in a row and the arithmetic is simple; the result is only as good as the inputs. The reward figures come from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> status panels.

## Work through the arithmetic
Take the daily masternode share: 1,440 blocks times the block reward times 65%. Divide that by the number of active masternodes to get the daily reward per node in ZNZ. Multiply by 365 for a yearly estimate, then compare with the 15,000 ZNZ collateral to express it as a percentage.

Subtract the monthly VPS cost converted to ZNZ to see the net estimate. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-calculator.md">ZENZO staking calculator guide</a> runs the same method for staking, which shares the 35% side.

## What changes the result
More active masternodes lower the reward per node. A higher coin price lowers the ZNZ cost of the VPS. Node downtime lowers rewards directly, because a node that is offline earns nothing for the blocks it misses. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-collateral.md">ZENZO masternode collateral explainer</a> covers the 15,000 ZNZ lock and how the coins stay in your wallet.

Run the numbers again after any change in node count or price. A figure that is three months old misleads.

## Add uptime and hosting to the estimate
Every hour a masternode is offline is an hour without rewards. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-vps-guide.md">ZENZO masternode VPS guide</a> shows how to keep a node online and how to check it after a restart.

A node in MISSING state is not earning. If the status panel reports a failed check, fix it with the <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-not-enabled-fix.md">ZENZO masternode not enabled fixes</a> before you count any reward.

## ZENZO masternode ROI FAQ
### Is ZENZO masternode ROI fixed?
No. The reward per node changes with the block reward and the active node count, and the running cost changes with your host.

### What margin does a masternode need?
The collateral outweighs the VPS cost by a wide margin, so the running cost is a small part of the estimate. The main variable is the reward per node.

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
- [ZENZO staking calculator guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-calculator.md)
- [ZENZO masternode collateral explainer](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-collateral.md)
- [ZENZO masternode VPS guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-vps-guide.md)
- [ZENZO masternode not enabled fixes](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-not-enabled-fix.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
