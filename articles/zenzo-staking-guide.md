![ZENZO staking guide](assets/zenzo-guide-article-banner.png)

# How ZENZO Staking Works and How to Start

Stake ZNZ from your own wallet, earn a share of block rewards and know when the first reward is due.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Use the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a> for staking; the staking dashboard ships inside it.

ZENZO runs on proof of stake. Coins held in a synced wallet take part in producing blocks, and the network pays staking rewards from each block. The published split gives 35% of the block reward to stakers and 65% to masternodes. Keep the wallet open and connected, let coins reach the minimum age, and read the Staking tab for your eligibility.

<!-- ARTICLE-BODY-BEGIN -->

## What staking needs from you
A staking wallet needs three things: coins in your own wallet, a full sync and an open connection. The Staking tab shows each requirement at a glance, with the eligible balance and a plain status line.

Coins become eligible after the minimum age of 3 hours, and newly produced or received coins need 50 confirmations before they take part. The Staking tab counts down both figures for you. Run the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> to see the countdown on the Staking tab.

## Start staking from a funded wallet
1. Install the current release and let the wallet reach the current block height.
2. Back up the recovery words and store them offline; the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-backup-guide.md">ZENZO wallet backup guide</a> shows the guided check.
3. Send ZNZ to a receiving address in the wallet and wait for the confirmations.
4. Open the Staking tab and check that staking is on. Keep the wallet open while it stakes.

Rewards are not a fixed rate. Your chance of earning a reward depends on how many coins are staking across the network and how long your coins have been eligible. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-calculator.md">ZENZO staking calculator guide</a> shows how to work through the figures with stated assumptions.

## Pool staking and shared masternodes
If you do not want to run a masternode, a staking pool or a shared masternode lets several holders combine collateral. The operator runs the node, and the pool shares the rewards by the contribution of each holder.

Read the terms, the collateral custody and the payout schedule before you join a pool. A shared masternode locks the 15,000 ZNZ masternode collateral; the <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-setup-guide.md">ZENZO masternode setup guide</a> explains what the operator does with it.

## When staking does not start
A synced wallet can still wait for coin age or maturity. When the Staking tab reports a block or the wallet is not staking, the <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-wallet-not-staking-fix.md">ZENZO wallet not staking fixes</a> list the causes and the order to check them.

For larger holdings, a masternode pays the 65% share of the block reward and takes part in masternode voting. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-purpose.md">ZENZO masternode purpose explainer</a> covers what the node does for the network.

## ZENZO staking FAQ
### Do I need to keep the wallet open to stake?
Yes. Staking happens while the wallet is open, synced and connected. A closed wallet earns nothing.

### Do staked coins leave my wallet?
No. Staked coins stay in your wallet under your keys; the wallet uses them to take part in block production.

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
- [ZENZO wallet backup guide](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-backup-guide.md)
- [ZENZO staking calculator guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-calculator.md)
- [ZENZO masternode setup guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-setup-guide.md)
- [ZENZO wallet not staking fixes](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-wallet-not-staking-fix.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
