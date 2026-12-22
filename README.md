![MYCE WALLET desktop wallet for the MYCE chain](assets/myce-wallet-yce-profile-banner.png)

# MYCE WALLET

The official desktop wallet for the MYCE (YCE) chain, with downloads, guides for holders and chain information in one GitHub account.

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


> MYCE WALLET keeps your YCE keys on your own computer and connects to the MYCE chain, where a block arrives about every 60 seconds.

## What MYCE WALLET does

MYCE WALLET is a desktop wallet for the MYCE (YCE) network. It runs on Windows, macOS and Linux, stores your keys in a wallet.dat file on your own computer and connects straight to the MYCE chain. You hold the coins yourself; there is no sign-up and no company account in the middle.

Inside the wallet you review your balance and history, send YCE to an address you checked, receive YCE on your own address and stake YCE while the computer stays online. Wallet > File > Backup Wallet saves a wallet.dat copy that restores the wallet on a new computer. The exchange screen shows the amount, the fee and the rate before you approve an asset swap.

The MYCE chain uses Scrypt, adds a block about every 60 seconds, has a 6-hour staking age, 100,000 YCE masternode collateral and a maximum supply of 250,000,000 YCE. The current release is v3.0.5, published in the myce-desktop-wallet repository under the MIT license.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Download and install the wallet | myce-desktop-wallet | [MYCE WALLET download guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md) |
| Set up the wallet and make a backup | myce-wallet-guide | [MYCE WALLET setup steps](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-setup.md) |
| Fix sync, startup and balance problems | myce-wallet-guide | [MYCE WALLET sync steps](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md) |
| Learn the coin, the chain, staking and masternodes | myce-yce-guide | [MYCE (YCE) explainer](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-what-is-it.md) |
| Check a trade or a block on chain | myce-yce-guide | [MYCE block explorer guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md) |
| Security, scams, checksums and backups | myce-wallet-security | [MYCE WALLET security checklist](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-security-checklist.md) |
| Read the explorer source | explorer | [MYCE block explorer guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md) |
| Run nodes in Docker | myce-docker | [MYCE masternode setup guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode-setup.md) |

## How the repositories fit together

Seven repositories make up this account. The main repository, myce-desktop-wallet, holds the wallet source code, the LICENSE file and the v3.0.5 release with the three installers. The three guide repositories hold the written how-to pages: myce-wallet-guide for using the wallet, myce-yce-guide for the coin and the chain, myce-wallet-security for safety and verification. The explorer repository holds the block explorer web app, and myce-docker holds the Docker setup for running MYCE nodes. This profile repository ties them together with the need table above and the common questions below.

A reader who wants to hold YCE starts in the main repository, installs the release and follows the setup steps. A holder who hits a problem opens the guide repository for that task. A node operator reads the masternode guides first, then the Docker setup for the host side.

## Popular questions

### How do I install MYCE WALLET?
Download the file for your system from the release page, check its SHA-256 value and run it. The [MYCE WALLET download guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md) lists the Windows EXE, the macOS DMG and the Linux ZIP.

### How do I keep my YCE safe?
Save wallet.dat offline after setup and keep the password in a separate place. The [MYCE WALLET security checklist](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-security-checklist.md) lists the ten habits that protect a wallet.

### What is YCE staking?
Staking lets a synced, open wallet support the chain and earn block rewards. The [MYCE staking guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking.md) explains the 6-hour staking age and what a holder needs.

### How do I know a download is genuine?
Compare the SHA-256 value of the file with the published value for the same file name. The [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md) shows the check for each platform.

### Where do I look up a payment?
Paste the transaction ID into the MYCE block explorer and read the confirmation count. The [MYCE block explorer guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md) explains each field on the page.

## Repositories

- myce-desktop-wallet is the main app repository with the MYCE WALLET source code, the MIT license, the v3.0.5 release and the SHA-256 table; open the [main repository](https://github.com/myce-network/myce-desktop-wallet).
- myce-wallet-guide holds sixteen guides on installing, running, backing up and fixing MYCE WALLET, from the download page to the exchange screen.
- myce-yce-guide holds ten guides on the MYCE (YCE) coin, the Scrypt chain, staking, masternodes and the block explorer.
- myce-wallet-security holds six guides on checksums, scams, phishing, wallet.dat and recovery from a compromised wallet.
- explorer is the MYCE block explorer web app based on Iquidus Explorer 1.4.1, run with Node.js and MongoDB next to a MYCE node.
- myce-docker holds the Docker setup that builds the mycewallet image and runs MYCE nodes on RPC port 4515.
- myce-network is this profile repository with the account overview, the need table and the shared guides.

Every repository follows the same rules: the website points to the main repository, topics start with the MYCE brand, and every link stays inside this GitHub account.

## How to install MYCE WALLET

### Windows
Quick install (CMD, PowerShell or Git Bash):

```cmd
curl.exe -fLo setup.exe https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe
powershell.exe -NoProfile -Command "Start-Process ./setup.exe"
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe">myce-wallet-v3.0.5-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg">myce-wallet-v3.0.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install (no quick install command for this file):
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip">myce-wallet-v3.0.5-linux.zip</a>.
2. Extract the ZIP archive to a folder you control.
3. Open the extracted folder and start the MYCE WALLET program.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```bash
sha256sum myce-wallet-v3.0.5-linux.zip
```
