![ZENZO staking calculator guide](assets/zenzo-guide-article-banner.png)

# ZENZO Staking APY and Reward Calculator Guide

Work out what a ZNZ stake can earn with clear inputs and no promised rate.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


The staking dashboard comes with the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

ZENZO does not publish a fixed staking APY. Each block pays a reward, 35% of it goes to stakers and 65% to masternodes, and your share depends on the network weight. A calculator gives useful numbers only when you state its inputs: the coins staking across the network, your share and the block reward. This guide shows how to set those inputs and read the result.

<!-- ARTICLE-BODY-BEGIN -->

## The inputs a ZENZO staking calculation needs
- Block reward: the amount each block pays to the staking and masternode side.
- Block time: ZENZO targets 1-minute blocks.
- Staking share: 35% of the block reward goes to stakers.
- Network weight: the total coins staking across all wallets.
- Your stake: the eligible coins in your wallet.

Change any one input and the answer changes. The Staking tab in the wallet shows your eligible stake and the expected reward timing from the live network figures. Those figures come from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> dashboard.

## Work through one example
Suppose the network weight is 10,000,000 ZNZ and your wallet holds 10,000 ZNZ, which is 0.1% of the weight. Over 1,440 blocks a day, your share of the staking side is 0.1% of the 35% staking rewards. Multiply that by the block reward and you get a daily estimate in ZNZ.

The result is an estimate, not a promise. When more coins stake, the network weight rises and the estimate falls. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md">ZENZO staking guide</a> explains the rules that apply before a coin can stake at all.

## Compare staking with a masternode
A masternode locks 15,000 ZNZ and takes the 65% masternode share of the block reward. Split that share across the active masternodes and you get the reward per node. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-roi.md">ZENZO masternode ROI guide</a> walks through the same inputs for a node and adds the hosting cost.

Decide between the two by the coins you hold and the work you want: staking runs in a wallet you already keep open, and a masternode needs a server and configuration.

## Read the result the right way
A calculator answers "what would this earn if the network stayed the same". The network does not stay the same. Use the number to compare options and to check that your wallet is staking correctly, never as a forecast.

If the wallet reports coins that are not eligible, the reason is in the Staking tab. The fixes are listed in the staking section of the <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-wallet-not-staking-fix.md">ZENZO wallet not staking guide</a>.

## ZENZO staking calculator FAQ
### Why is there no fixed ZENZO staking APY?
The reward per staker changes with the total stake on the network. A fixed rate would be wrong the moment the network weight moves.

### What block time does the calculation use?
ZENZO targets 1-minute blocks, or 1,440 blocks per day.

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
- [ZENZO staking guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md)
- [ZENZO masternode ROI guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-roi.md)
- [ZENZO wallet not staking guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-wallet-not-staking-fix.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
