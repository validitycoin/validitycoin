![Validity Wallet guides and downloads](assets/validity-wallet-desktop-staking-profile-banner.png)

# Validity

The official desktop wallet for the Validity (VAL) proof-of-stake network.

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


## What Validity does
Validity gives holders of the VAL coin a desktop wallet that keeps private keys on their own computer. The official client runs on Windows, macOS and Linux, downloads and verifies the Validity chain itself and stores the keys in wallet.dat under a password you choose. Holders receive and send VAL, stake coins from their own wallet without a pool, swap VAL to USDT in the built-in swap screen and send money to a bank account. The project publishes versioned releases with SHA-256 checksums, and the guides under this account cover installation, backups, staking, sync repairs and the move from Radium (RADS) to Validity (VAL). The wallet has no account, no signup and no identity check, so the person who holds the file and the password holds the coins. Version 13.2.1.1 is the current release and carries the fee fix for the sync stall near block 5312140, a reindex prompt for a damaged block database and the newest 2,000 entries in the transaction list.

The official release for each desktop system lists its SHA-256 value on the release page, and the wallet has no account behind it to lock you out. Keep a backup copy of wallet.dat on an offline drive and a second copy in another safe place, then test the restore steps before you need them.

## Guides by need
| Need | Repository | Start with |
| --- | --- | --- |
| Get the desktop wallet | validity-wallet | <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-download-guide.md">Validity Wallet download guide</a> |
| Install and first setup | validity-wallet-guide | <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-setup-checklist.md">Validity Wallet setup checklist</a> |
| Back up and restore keys | validity-wallet-guide | <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md">back up wallet.dat safely</a> |
| Stake VAL on a desktop | validity-staking-guide | <a href="https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md">stake VAL in Validity Wallet</a> |
| Fix sync and startup problems | validity-core-help | <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-not-syncing.md">Validity Wallet not syncing</a> |
| Swap VAL to USDT and send to a bank | validity-core-help | <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-swap-usdt.md">swap VAL to USDT</a> |
| Library for Validity data and wallet files | validity-lib | <a href="https://github.com/validitycoin/validity-lib">validity-lib README</a> |
| UTXO index and chain data server | validity-UTXO_server | <a href="https://github.com/validitycoin/validity-UTXO_server">validity-UTXO_server README</a> |
| Graphical Validity client component | zeroclient_gui | <a href="https://github.com/validitycoin/zeroclient_gui">zeroclient_gui README</a> |

## Start with the current release
Begin at the official release page for the Validity Wallet main repository. That page lists one file for each desktop system: the Windows installer, the macOS disk image and the Linux zip archive. Every file sits next to its SHA-256 value, so you can confirm the download before you run it. The setup wizard in version 13.2.1.1 shows the Validity data folder during install, which is the folder that holds wallet.dat, the block database and the wallet settings.

After the install, let the full-node sync reach the tip of the chain, set a wallet password and copy wallet.dat to an offline drive. Then unlock the wallet for staking and keep the desktop online while it validates blocks. Validity Wallet needs 64-bit Windows 10 (1909) or later, macOS 12 or later, or x64 Linux such as Ubuntu 20.04 or later. The guides under this account cover each step in order, from the download guide to the setup checklist, the backup and restore guides, the staking guides and the Validity Core help guides for sync and startup problems.

## Popular questions
### What is Validity Wallet?
Validity Wallet is the official full-node desktop wallet for the Validity (VAL) network. The guide on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-explainer.md">what Validity Wallet is</a> covers the keys, the chain sync and the built-in staking.

### Where do I download the official files?
Every official file sits on the release page with its SHA-256 value. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-fake-download.md">spot a fake Validity Wallet download</a> shows how to check a file before you run it.

### How do I stake VAL?
Staking runs from the desktop wallet while it stays open, synced and unlocked. Follow the steps to <a href="https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md">stake VAL in Validity Wallet</a> and let new coins mature first.

### Why does the wallet stop syncing?
Older builds stall near block 5312140 because of transaction fee handling. Install version 13.2.1.1 and follow the fix order for <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-not-syncing.md">Validity Wallet not syncing</a>.

### What happened to Radium?
Radium (RADS) became Validity (VAL) at a 1:1 rate, announced on 21-22 December 2020. The explainer on <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-radium-explainer.md">what Radium coin is</a> covers the older name.

## Repositories
The repository <a href="https://github.com/validitycoin/validity-wallet">validity-wallet</a> is the main app repository with the official download block, release files, checksums and release description. The repository <a href="https://github.com/validitycoin/validity-wallet-guide">validity-wallet-guide</a> holds 21 guides for download, install, setup, backup, restore, updates, security and the VAL coin. The repository <a href="https://github.com/validitycoin/validity-staking-guide">validity-staking-guide</a> holds 8 guides for staking VAL, proof-of-stake, rewards and staking fixes. The repository <a href="https://github.com/validitycoin/validity-core-help">validity-core-help</a> holds 15 guides for sync fixes, block database errors, reindex, peers, wrong forks, Radium migration, swaps, bank transfers and explorer checks. The repository <a href="https://github.com/validitycoin/validity-lib">validity-lib</a> is the core library for working with Validity network data and wallet files. The repository <a href="https://github.com/validitycoin/validity-UTXO_server">validity-UTXO_server</a> is the UTXO index and server for Validity chain data used by wallet tools. The repository <a href="https://github.com/validitycoin/zeroclient_gui">zeroclient_gui</a> is the graphical client component for Validity network tooling. This repository, <a href="https://github.com/validitycoin/validitycoin">validitycoin</a>, is the profile repository that introduces Validity Wallet and links every guide hub and tool repository.
