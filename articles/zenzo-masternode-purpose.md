![ZENZO masternode purpose explainer](assets/zenzo-guide-article-banner.png)

# What a ZENZO Masternode Does for the Network

See the job of a masternode beyond rewards: fast transactions, governance and a stronger chain.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


The node tools ship in the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

A ZENZO masternode is more than a staking machine. It holds a 15,000 ZNZ collateral, stays online with a public IP and takes part in network services that keep transactions fast and the project governed by its holders. The 65% masternode share of block rewards pays for that service.

<!-- ARTICLE-BODY-BEGIN -->

## A masternode runs a full node
Every masternode validates blocks, relays transactions and serves chain data to other peers. That is the same job as any full node in the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-blockchain-explained.md">ZENZO blockchain explainer</a>, with one addition: the collateral and the key prove the node is a masternode.

Hundreds of independent full nodes make the chain harder to disrupt and faster to reach. Every operator downloads the software from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> page.

## Fast transactions and network services
Masternodes coordinate the services that make everyday payments quick. Instant send and private send are the familiar names from the wider masternode family; ZENZO uses the same core wallet design, and the wallet handles the selection of masternodes behind each transaction.

When a payment needs a fast confirmation, the wallet asks masternodes to lock its inputs, and the locked transaction confirms in the next block.

## Masternode voting and governance
Version 2.0, named Kiyori, added masternode voting to ZENZO Core. Each enabled masternode can vote on proposals, and the wallet records the votes. Governance lets the people who lock collateral and run infrastructure decide the direction of the network.

The voting screen sits beside the masternode tools. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-hd-wallet-cold-staking.md">HD wallet and cold staking explainer</a> explains how the keys and addresses behind a node are organised in the wallet.

## Why the masternode share exists
Stakers earn 35% of each block reward and masternodes earn 65%. The larger share matches the cost and the work: a server that stays online, a public IP and 15,000 ZNZ locked. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-roi.md">ZENZO masternode ROI guide</a> shows how to estimate what that share is worth.

To become an operator, follow the <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-setup-guide.md">ZENZO masternode setup guide</a> step by step.

## ZENZO masternode purpose FAQ
### Are masternodes the same as staking?
No. Staking uses coins in a wallet; a masternode locks 15,000 ZNZ and runs a server with a public IP.

### Do masternodes make the chain more private?
Masternodes run the mixing service behind private transactions. The network also stays transparent and every block remains public.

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
- [ZENZO blockchain explainer](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-blockchain-explained.md)
- [ZENZO masternode setup guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-setup-guide.md)
- [ZENZO masternode ROI guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-roi.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
