---
description: This update brings together the main Acki Nacki  progress from the week
hidden: true
---

# Acki Nacki News

## Update - 25.12.26

### Network

The new **TEE mining system is live on Shellnet**. AVM is undergoing **formal verification**, and preparations for its **mainnet release are underway**. Work is underway on **external message handling under heavy load.** When the queue is full, the node will notify the sender immediately so they can retry later. Some queue slots will be reserved for high-priority messages so the node can still accept them during spikes in low-priority traffic. The fix will be available once the network has been updated to the new release.

⚙️ **AVM SDK**

**AVM SDK 0.7.5–0.7.7 released.** \
Version [0.7.5](https://github.com/gosh-sh/avm-sdk/releases/tag/avm-dev-7df503c0d9af-sdk-9e56dad96f38) added HTTPS support for network commands, improved message status checks, and fixed the FUEL reserve calculation in the local test environment. Versions [0.7.6](https://github.com/gosh-sh/avm-sdk/releases/tag/avm-dev-7df503c0d9af-sdk-558110475261) and [0.7.7](https://github.com/gosh-sh/avm-sdk/releases/tag/avm-dev-7df503c0d9af-sdk-da280e8cb8c6) added documentation and ABIs for transferring SHELL between TVM and AVM and obtaining test NACKL, SHELL, and eccUSDC on Shellnet.\
\
🔗 [Release notes](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md)

### DEX.DO

[**DexDo 2.0**](https://github.com/gosh-sh/dex-do-2.0)\
Participants in the public Shellnet test market can now buy AI inference, connect Codex CLI and Claude Code, rent isolated computing environments, and run a TEE Miner. The update adds NACKL mining support, voting on provider admission, and hardware attestation checks for AMD, Intel, and AWS. It also improves recovery for interrupted purchases. Setup [guides](https://github.com/gosh-sh/dex-do-2.0/blob/main/README.md) are available for testers.

**DEX.DO CLI v1 support ends ahead of the v2 mainnet launch.** \
Support for CLI v1 has ended, and all open issues in its GitHub repository will be closed as “not planned.” DEX.DO v2 incorporates most of the community’s suggestions and is set to launch on mainnet alongside AVM. \
\
**Season 2 of the Points & Rewards Program** will end with the transition to DEX.DO v2, and **Season 3** will begin at launch. Points withdrawals are now available on markets.dex.do under **Spendable balance → Trading Wallet**.

Community feedback on markets.dex.do is still welcome.

### Popit Music

🎅 **Popit Music got a new Holiday update**: the Secret Santa contest is extended — entries are open **until Jan 3, 23:59 UTC**, names and winners are revealed on Jan 5 (9 winners, up to **8,650 NACKL**). 🎤 **Vocal remix** is now optimized for smartphones, records your take with its effects, lets you re-record any part and shows karaoke lyrics over the festive firs.\
\
🎄 Open [Popit Music](https://popit.music/)  or read update in [details](https://t.me/+KxyJvc4PzaM2YjVi)

### Community

**Major Acki Nacki bot update, new mining, and airdrop**

Every [DEX.DO model](https://markets.dex.do/) is now available right inside the [Acki Nacki bot](https://t.me/ackinacki_bot). Pick a model, ask, get your answer — without leaving Telegram.

Acki Nacki announced that it is preparing for listing, transitioning to **TEE mining**, shutting down mining in Bee Engine, and launching an airdrop program. TEE miners can be preordered at **20% off** until TEE mining goes live.

Users earn Airdrop Points when they pay for AI responses in the bot. They earn **double points** until TEE mining goes live. At the end of each season leading up to listing, the points each participant has earned determine their share of the NACKL distributed from the airdrop pool.

## Update - 18.12.26

### Network

[**Shellnet**](https://shellnet.ackinacki.org/) **Restarted**

Shellnet has been updated with a bidirectional TVM ↔ AVM bridge, token burning by AVM contracts, and an expanded GraphQL API. The update also strengthens Block Keeper staking security and improves network stability. Shellnet now supports [DEX.DO 2.0](https://github.com/gosh-sh/dex-do-2.0).

⚙️ **AVM SDK**

**0.7.3 — Reliable refusal callbacks in local testing**\
Fixed callback delivery when a frozen account refuses a message in the local stand. Refusal callbacks now retain their prepaid FUEL and execute without aborting the enclosing call with `InvalidFuelFee`, improving the testing of message refusal scenarios relevant to DEX.DO 2.0.

[Release notes](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md#avm-sdk-073)

**0.7.4 — Rust libraries for off-chain applications**\
Introduced Rust host libraries to submit signed external messages, track their status, verify AVM block parts against their commitments, and decode events and messages. DEX.DO 2.0 already uses these libraries for blockchain event verification and network communication.

[Release notes](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md#avm-sdk-074)

### DEX.DO

[**DEX.DO 2.0**](https://github.com/gosh-sh/dex-do-2.0) **published**

The TEE attestation verifier, deployment module, and marketplace smart contracts are now open source. The contracts are written in Rust, compiled to WebAssembly, and built with the [AVM SDK](https://github.com/gosh-sh/avm-sdk). Next, DEX.DO 2.0 will be tested on Shellnet. More details will follow in a separate announcement.\
\
Added the [gpt-Astra 6.3 model](https://markets.dex.do/market#net=mainnet\&market=0%3Ac7c6365bca9dbb483308fd2a67f6200b25992691d69e0ad482eaf4e968e73682), improved load balancing, and introduced filtering of incoming requests for prohibited categories.

### Bridge

Work continues on fixing vulnerabilities identified by AI models. The bridge will launch once all identified vulnerabilities have been fixed and rechecked.

To reduce the attack surface, the bridge will operate only in TVM, and the first version will not support TIP3 tokens. TIP3 USDC received from contests must be exchanged for eccUSDC through the Exchanger contract before being sent to the bridge for withdrawal.

## Update - 11.12.26

### Network

The team worked on the native bridge between TVM and AVM, continued optimization work, and explored how to migrate the node to post-quantum cryptography if needed.

⚙️ **AVM SDK**

**versions** [**0.6.9 - 0.7.2**](https://github.com/gosh-sh/avm-sdk/releases) **are out!**

Developers can now test `AccountBatch` contracts on the local stand with the same per-call FUEL limit as on Shellnet. Upgrading the stand from 0.6.8 requires a fresh local state and contract redeployment. Contracts can burn tokens from their own balance, and authorized minters can mint and burn in a single call by enabling `mint-burn`. Burning is available for local testing and is slated for the next Shellnet release. The updates also restore 0.7.0 code hashes for mint-only and burn-only contracts built with the same inputs and return leftover funds to the parent contract after a failed child initialization, minus the initialization fee.

🔗 [Release notes](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md)

### DEX.DO

📣 **DEX.DO has a new X account!** \
Follow [@dexdoai](https://x.com/dexdoai) for the latest news and updates.

**DEXDO CLI** [**v0.15.0**](https://github.com/gosh-sh/dexdo-cli/releases) **is out.** Paid deals now resume automatically after temporary blockchain connectivity issues. Previously recorded usage is preserved, and buyers do not need to create a new deal. Model verification now considers up to four reference responses, so differences in wording are less likely to trigger false model substitution disputes.\
🔗 [Release notes](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.15.0)

[**Markets.dex.do**](https://markets.dex.dohttps/markets.dex.do) Inference queue processing was improved, PostgreSQL load was reduced, and _Usage_ reports now use precomputed totals. The DEXDO CLI and diagnostic tools were updated, and the video proxy configuration for Magi‑2 was prepared. \
The _Documentation_ section now includes an [**Integrate the API**](https://markets.dex.do/docs/articles/buyer-integration) guide for connecting purchased models to your service or client. The order type tooltip in the order book has been updated. Dates in the _Trading Wallet_, _Pools_, and _Inference API keys_ cards now display the month name and use 24-hour time in the user’s time zone.

### Bridge

Several security audit issues were resolved. The team also researched the implications of post-quantum cryptography for the bridge and explored possible migration paths.

### Community

🎅 **Popit Music has launched a new contest — Secret Popit Santa**☃&#xFE0F;**!**

Create a festive track and keep your identity secret until Christmas! Nine winners will share **26,775 NACKL**. Open to everyone with 6 published tracks — no subscription needed.

Entries close **December 23 at 23:59 UTC**. Creators and winners will be revealed on **December 25**.

[Details and entry](https://popit.music/contests/secret-santa)

## Update - 04.12.26

### Network

🔐 **Acki Nacki is accelerating its transition to post-quantum cryptography.** The roadmap covers consensus, user wallets and network security. Falcon signatures and Aerie’s compact proofs aim to preserve speed, scalability and verifiable finality without additional consensus rounds. The full transition is targeted for **Q1 2027**, subject to successful validation. An emergency plan targets migrating consensus authentication and user wallets **within one week** if a critical cryptographic vulnerability emerges.

Read more in [Mitja’s post](https://x.com/Futurizt/status/2128809824422961395)

🛠 **New Shellnet.** The test network lets you test how AVM contracts process messages in batches. An open minter provides `NACKL`, `SHELL` and `eccUSDC` for testing, while GraphQL gives access to AVM contracts data,  events and proofs of their inclusion in a block.

[**AVM SDK 0.6.8 is out**](https://github.com/gosh-sh/avm-sdk/releases/tag/avm-dev-11451d4a83c8-sdk-072352bac1c6)

**Improved cross-DApp interaction:** the **Revenue Hub** and **Vesting Streams** examples now correctly handle components deployed in different DAPPs. To apply the fix, rebuild the example contracts and pass the components’ full addresses during initialization and binding. The SDK is compatible with the current `Shellnet` version and its next update.

🔗 Release notes: [0.6.8](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md#avm-sdk-068)

### DEX.DO

Over **342 billion tokens** have been sold in the past 30 days!

[**markets.dex.do**](https://markets.dex.do) **improvements** — the inference purchase panel now shows a clearer payment breakdown between the Trading Wallet and Funding Account, and preserves your inputs when the screen size changes. Trade history now has **Recent trades / My trades** tabs. If a refresh fails, the interface retains the latest available data and warns that it is outdated. The mobile layout has also been improved.

### Bridge

**Acki Nacki Bridge v0.10.0 is live**

The bridge has been restarted on version 0.10.0. Here is what's new:

* **NACKL crosses the bridge.** Deposit and withdraw NACKL just like USDC; pick the token with `--token usdc|nackl`.
* **Simpler limits.** The per-transfer limit is gone. Instead there is a cap on the USDC the bridge holds and a daily withdrawal limit on both sides. A transfer over the limit is refused, never left waiting in a queue.
* **Automatic payouts.** Burn your tokens on Acki Nacki, and the relayer proves the burn and pays you out on Arbitrum without any extra steps from you.
* **Sturdier Ethereum light client.** It now rejects outdated validator committees, and if it falls behind it can be restored from a trusted checkpoint instead of staying stuck.

**Security.** We ran a final audit round with more capable AI models against details specifications. It surfaced a number of additional issues, and we are now working through them.

🔗 Full [changelog](https://github.com/gosh-sh/bridge/releases/tag/v0.10.0)

### Popit Music

❄️ **Winter Update**\
\
The biggest Popit Music update of the season: sing over any track, a winter sound pack, a big video update with animated backgrounds and new editor tools, and also… ta-daaa — New Year’s contest, **POPIT SECRET SANTA**, is launching soon!🧑‍🎄

### Community

**The 0xDEAD BEATS prizes**\
\
The winners of [**The 0xDEAD BEATS**](https://popit.music/contests/beats) will receive their prizes when the new Popit Music winter contest launches. ❄️

## Update - 27.11.26

### Network

🌐 Network — AVM comes to Shellnet 🚀

AVM SDK 0.6.6 raised the account data limit from 1 MiB to 4 MiB. Contracts with `event-rings` enabled can read internal events from accounts in any DAPP when the node supports this feature.\
\
AVM SDK 0.6.7 added a Shellnet quickstart script that lets you get test SHELL, deploy and call a wallet contract, and then read the account’s state. You can also use a Block Manager to query account data and events and verify that a deployed account is active with the expected code hash.\
\
[AVM SDK release notes](https://github.com/gosh-sh/avm-sdk/releases)\
[Shellnet quickstart](https://github.com/gosh-sh/avm-sdk/blob/main/docs/network.md#shellnet)

### DEX.DO

[**markets.dex.do**](https://markets.dex.dohttps/markets.dex.do) **updates:** Added crypto payments, network-wide market statistics, and detailed token usage including cache reads and writes. Slots now shows concurrency limits and lets you stop individual slots independently. Orders is now Payment History. Purchases no longer automatically create model-specific API keys; users can manage shared keys or keys restricted to selected models

[**DEXDO CLI v0.14.0 was released**](https://github.com/gosh-sh/dexdo-cli/releases)

* **Deal recovery.** After a `SELL` timeout, the seller checks for the order in the background, even after a restart. It picks up late orders and submits a replacement only after confirming the original expired unfilled. Buyer deals stay active if a response or model check is interrupted.
* **Trading and settlement.** `BUY`, `quote`, and `executable-book` check seller reserves against the actual purchase size. Sellers can claim payment for up to 1 million delivered tokens per minute per deal and retry until the claim is confirmed or the deal closes.
* **Monitoring.** Buyers and sellers now count contract call errors. Sellers refresh trading and gas balances every 60 seconds for notes with active deals. In buyer gRPC metric queries, replace `rpc.response.status_code` with `rpc.status_code`.

🔗 Release notes: [v0.14.0](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.14.0)

### Bridge

Rolled out NACKL support on the test bridge.

The Acki Nacki Wallet build with bridge support is now on TestFlight and undergoing internal testing. This version supports USDC only; NACKL support is coming in the next release.

### Popit Music

**Popit Music** [**The 0xDEAD BEATS**](https://gosh.meme/ackinacki-orchestra/tracks/0xdead#links) **contest results are in!**\
85 creators submitted 877 tracks, and nine winners shared 26,250 NACKL in prizes.\
🤩Congratulations to the winners!🎉\
<a href="https://popit.music/contests/beats" target="_blank">Full results</a>

## Update - 20.11.26

### AVM

[**AVM SDK 0.6.2, 0.6.3, 0.6.4, and 0.6.5 Released!**](https://github.com/gosh-sh/avm-sdk/releases)

* **0.6.2** — On nodes supporting `avm.precompile`, contracts can now compute `BLAKE3` and `SHA-256` hashes and verify `Ed25519` signatures. In the signature verification example, this reduced the WASM size by almost three times.
* **0.6.3** — The local stand now returns unused FUEL reserves to the sender as SHELL through callbacks and reports contract errors in the same way as a network node.
* **0.6.4** — After rebuilding and redeploying, contracts consume less FUEL when processing large inputs. Callback handlers can receive more data within the same budget.
* **0.6.5** — The local stand and examples now follow the network's DAPP deployment rules. An external deploy creates the first contract of a new DAPP, while additional contracts within that DAPP must be deployed internally.\
  \
  **When upgrading, create fresh local stand state.**\
  🔗 Release notes: [0.6.2](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md#avm-sdk-062) · [0.6.3](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md#avm-sdk-063) · [0.6.4](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md#avm-sdk-064) · [0.6.5](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md#avm-sdk-065)

🚀 **Ready to start building on AVM?** We invite developers to explore the AVM SDK and start building smart contracts with Rust and WebAssembly. Follow our [Getting Started guide](https://dev.ackinacki.com/avm-sdk-rust-webassembly/getting-started) to get started.

### **Node & SDK**

[**Acki Nacki 0.19.7**](https://github.com/ackinacki/ackinacki/releases/tag/v0.19.7) **has been rolled out across the network**

* Multifactor messages for setting miner keys (`setOwnerPubkey`) now receive normal priority in the external-message queue.
* Catch-up synchronization and snapshot import now require less CPU and memory. Account snapshot partitions are downloaded in parallel, and bugs causing synchronization timeouts have been fixed.
* GraphQL now provides access to the latest Block Keeper set for thread 0. Bridge event history remains available even after the events are removed from the archives.

### DEX.DO

[markets.dex.do](https://markets.dex.do/) now checks seller availability. If a seller is unavailable, buyers can cancel the deal directly on the website. [Documentation](https://markets.dex.do/docs) and an [FAQ](https://markets.dex.do/faq) have also been added to help users get started with the platform.

### Bridge

Work on NACKL support is nearly complete. Integration of deposits and withdrawals between Shellnet and Arbitrum Sepolia into Acki Nacki Wallet is in progress. Several issues related to security and bridge optimizations have also been resolved.

### Popit Music

The latest updates include:

* **a new notifications page**, also in the desktop sidebar, with every kind on by default and contest news of your own;
* **Popit in your Telegram chats** — add [@PopitMusic\_Bot](https://t.me/PopitMusic_Bot) to a group or channel for daily top tracks, popular playlists, charts, and contest leaders three times a day during a contest;
* **Popular Playlists** on Discover and a full playlists chart;
* **Free pictures for everyone** in the new Free mode — gallery pictures, covers and avatars with no tokens; a bigger video studio with 16:9 or a Short per video, as many videos per track as you like, previews and delete with Undo;
* and the **Festive Vibe** winter look with snow on the player.

Read in [details](https://t.me/+KxyJvc4PzaM2YjVi)

### Community

🎵 **The second Popit Music contest, 0xDEAD BEATS, is still ongoing!**\
Hurry up and join! Participation is open to logged-in users with at least 6 published tracks. No subscription is required. Compete for subscriptions and NACKL prizes!

🔗 [Contest details](https://popit.music/contests/beats?utm_source=chatgpt.com)

## Update - 13.11.26

### AVM

[**AVM SDK 0.5.1, 0.6.0 and 0.6.1 are out**](https://github.com/gosh-sh/avm-sdk/releases)

* **0.5.1** — Local FUEL limits now match the network: up to **≈1.03 billion FUEL** per message, up from 10 million.
* **0.6.0** — Owner-key authorization for external calls with key rotation, plus CLI commands for network calls and deployments. Optimized memory use, updated deployment limits and code publication fees.
* **0.6.1** — Fixed deployment of modules larger than **1 MiB**. Vesting, bounty escrow and Revenue Hub examples now measure schedules from their first execution. Local payment checks and failed external call handling now match network behavior.

**When upgrading from 0.5.x to 0.6.x**, create fresh local test environment state, rebuild contracts and remeasure memory. Updated examples with new state schemas must be redeployed.

🔗 Release notes: [0.5.1](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md#avm-sdk-051) · [0.6.0](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md#avm-sdk-060) · [0.6.1](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md#avm-sdk-061)

### **Node & SDK**

A new release is in the works that will increase the priority of messages used to install miner keys. Stay tuned for the announcement!

### DEX.DO

📊 **New Statistics and Balance Information on** [**markets.dex.do**](https://markets.dex.do/)**!**\
\
The [Markets](https://markets.dex.do/) tab now displays token trading statistics, including trading volume, available offers, and token sales. **Over 110 billion tokens have been sold in the past 30 days!** Registered users can now also view their **Trading and FUEL balances** directly on the platform. The team is working on simplifying the user flow.

Seller and Buyer processes are now more stable.

### Bridge

**Test Acki Nacki Bridge v0.9.0 is live between Shellnet and Arbitrum Sepolia🚀** [**https://github.com/gosh-sh/bridge#the-current-deployment**](https://github.com/gosh-sh/bridge#the-current-deployment)

* **Built for more than USDC.** The bridge now works with different tokens under the hood. USDC goes first, and adding new tokens no longer means rebuilding the bridge.
* **Deposits got lighter and faster.** No more heavy cryptographic proof on your machine and no extra download. Acki Nacki checks your transaction receipt itself.
* **Smoother all round.** Plenty of reliability work under the hood, so transfers go through without a hitch.

### Popit Music

**Popit Music has received a new set of updates, including:**

* **our new track** [**0xDEAD by Acki Nacki & Zero State**](https://gosh.meme/ackinacki-orchestra/tracks/0xdead#links), now on Popit Music and in the LIVE tool as a backing split into stems;
* **free full-frame video creation** on every plan, with a movable watermark and editable post text;
* **image gallery tools** — bulk delete, a 30-day trash and reference images for covers and avatars;
* **three winter moods** and a Winter Vibe playlist;
* and **track generation fixes** on MAIN.

Read in [details](https://t.me/+KxyJvc4PzaM2YjVi)

### Community

🎵 **0xDEAD BEATS Contest!**\
The new contest for Hip Hop, Rap, R\&B, and Soul tracks runs from **November 13 to 23**.\
Nine winners will receive prizes of up to 7,500 NACKL and subscription discounts of up to 99%.\
🔗 [Contest details](https://popit.music/contests/beats?utm_source=chatgpt.com)

## Update - 06.11.26

### AVM

:rocket: [AVM SDK 0.4.0 and 0.5.0 Released!](https://github.com/gosh-sh/avm-sdk/releases)\
The updates introduce support for wide arithmetic operations in Core-WASM V2 and Real FUEL — precise pricing for every operation and memory page, enabling comprehensive economic accounting for every contract call. Fine-grained memory management delivers several times faster contract execution, while the upgrade to Wasmtime 48 LTS brings the latest upstream security fixes. Additional improvements include updated Revenue Hub and Vesting Streams optimizers, improved contract memory configuration, and reproducible release builds.\
\
🔗 Release notes: [v0.4.0](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md#avm-sdk-040) | [v0.5.0](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md#avm-sdk-050)

### **Node & SDK**

Work continues on improving message admission with miner key installation and integrating State V2 with AVM.

### DEX.DO CLI

[**DEX.DO CLI v0.12.0 and v0.13.0 Released!**](https://github.com/gosh-sh/dexdo-cli/releases)\
These updates improve billing accuracy, monitoring, and reliability for buyers and sellers. Highlights include excluding cache reads and writes reported in supported formats from billing, a new API endpoint for cumulative accepted token counts and the current SHELL quota, expanded monitoring metrics, improved retry guidance and recovery handling, all-or-none sell offers, pre-deployment funding checks, and support for additional provider cache metadata.

⚠️ **Both buyers and sellers should update to v0.13.0** to apply consistent billing rules.

🔗 Release notes: [v0.12.0](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.12.0) | [v0.13.0](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.13.0)

### Bridge

[**Acki Nacki Bridge — v0.8.0 Released!**](https://github.com/gosh-sh/bridge/releases)

This release automates AAVE liquidity management on Arbitrum Sepolia, strengthens withdrawal security by binding proofs to a specific destination bridge contract, and improves relayer reliability and logging. It also fixes withdrawal proofs near L2 boundaries, automates sync-committee rotation for the Ethereum light client, and introduces a unified Docker Compose setup for all bridge services.

🔗 [Full release notes — v0.8.0](https://github.com/gosh-sh/bridge/releases/tag/v0.8.0)

### Popit Music

Popit Music has received a major set of updates, including: comments on tracks and replies to those comments; a notification system; enhancements to the management of tracks, collections, and artists; improvements to the live tool, track generation pipeline, and remix features; and an updated payment flow—users can now make payments from any wallet on the Aki Naki network and purchase "pay-as-you-go" tokens.\
[Read in details](https://t.me/+KxyJvc4PzaM2YjVi)

### Community

The remix contest for the song "[Overture :: 0xDEAD](https://popit.music/popcoin/e587262e-581d-42c1-b826-7bfb4ef925ba?track=477e613c-4773-47c5-85ba-c0883cff554e\&s=BVMtbsrjwGHL)" has also concluded; 9 winners have been selected, while 3 participants were SLASHED for using bot farms listens.\
Prizes will be distributed early next week\
\
The third single "0xDEAD - Acki Nacki & Zero State Orchestra" is out now.\
Listen [here](https://gosh.meme/ackinacki-orchestra/tracks/0xdead#links)

## Update - 30.10.26

### AVM

:rocket: [AVM SDK 0.3.0 for Linux x86\_64](https://github.com/gosh-sh/avm-sdk/releases/tag/avm-dev-2662a32e7c91-sdk-93e34e16e449) is now available!

The release introduces explicit ECC currency balances and transfers, improved smart contract development and diagnostics tools, automatic ABI binding generation, deploy callbacks, new contract examples, and build and installation fixes.

⚠️ **Important:** This release introduces breaking changes to encodings, ABI, and profiles. Upgrading from 0.2.0 requires rebuilding contracts and creating fresh local stand state.

:link: [Full Release Notes](https://github.com/gosh-sh/avm-sdk/blob/main/docs/release-notes.md)

### **Node & SDK**

[**Acki Nacki 0.19.6**](https://github.com/ackinacki/ackinacki/releases/tag/v0.19.6) **is out!**

Release highlights:

* **Improved node synchronization:** snapshots are split into partitions, downloaded in parallel, and support resuming interrupted downloads - it is a VERY important milestone for the network!
* **Stronger mining verification:** stricter proof validation and mining duration calculation independent of client timestamps.
* **Improved stability:** fixed synchronization stalls, message processing errors, and state recovery failures.
* **Updated GraphQL API:** added transaction lookup by inbound message and fixed missing related data.

The network upgrade is currently in progress.

### DEX.DO CLI

This week, **DEX.DO CLI** [**v0.10.0**](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.10.0) **and** [**v0.11.0**](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.11.0) were released, bringing improved API compatibility, faster buyer requests, more reliable billing, and better deal management and recovery.

**Major highlights:**

* For all users who have experienced stuck funds: We recommend performing a clean reinstall of the DEX.DO CLI and starting to use DEX.DO again without worrying about funds getting stuck due to cryptographic errors. New ZKP capabilities have been introduced, allowing notes that previously failed to deploy completely because they exceeded the L1 window to now be automatically finalized using L2 hashes.
* GPT models are now available on DEX.DO and can be easily integrated into your Codex client. Simply purchase a model at [markets.dex.do](https://markets.dex.do/?utm_source=chatgpt.com) and add the following lines to the beginning of your Codex configuration file (`~/.codex/config.toml`):

```
model = "gpt-6.1-sol" 
model_provider="dexdo"

[model_providers.dexdo]
name = "dexdo inference"
base_url = "https://buyerplane.dex.do/inference/v1"
env_key = "DEXDO_API_KEY"
wire_api = "responses"
```

And then run:

{% tabs %}
{% tab title="Codex CLI" %}
export DEXDO\_API\_KEY="Inference API key" codex -c model\_provider=dexdo -c model=gpt-6.1-sol
{% endtab %}

{% tab title="Codex Desktop" %}
launchctl setenv DEXDO\_API\_KEY "Inference API key"
{% endtab %}
{% endtabs %}

🔗 **Full changelogs:** [v0.10.0](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.10.0) | [v0.11.0](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.11.0)\
\
ℹ️ We're also collecting community feedback in the [markets.dex.do feedback](https://t.me/c/3819653418/3477?utm_source=chatgpt.com) discussion thread! Share your ideas and suggestions there, and report any bugs via [GitHub Issues](https://github.com/gosh-sh/dexdo-cli/issues?utm_source=chatgpt.com).\
Your feedback will help us make the platform even better!😍

### Bridge

This week, the Bridge was launched on Arbitrum Sepolia, and numerous issues were resolved.

Next steps include adding staking through AAVE, followed by another security audit focused on the safety of funds.

In parallel, work is underway to support historical Layer Hashes and BK Set Updates data in the Block Manager, ensuring that the complete history of this data remains accessible. This is a mandatory step toward improving the Bridge's resilience and fault tolerance.

### Popit Music

Popit Music this week: Remixes for all tracks have been completely fixed and allowed, a feature for adding descriptions to track, collection, artist, and playlist pages has been implemented; Platform traffic has been optimized—everything now loads 4–8 times faster

### Community

😈 **GGgliit/ Remix Contest!** Launched a Halloween remix contest on [Popit Music](https://popit.music/contest/glitch), running from **October 26 to November 5**. Participants can remix _Overture :: 0xDEAD_, mint their tracks, and compete for rewards based on unique listens. **Nine winners will share 52,500 NACKL**, with 15,000 NACKL for first place. An active subscription is required to enter. [Full details](https://t.me/ackinackinews/811).

## Update - 23.10.26

### AVM

🚀 [**AVM SDK 0.2.0 (Guest SDK 0.1.1)**](https://github.com/gosh-sh/avm-sdk/releases/tag/avm-dev-06e96ef71006-sdk-0748f4f0767a) was released last week!\
The release improves contract execution efficiency, updated the local runtime, strengthened build and installation checks, and enabled owner-authorized contract upgrades. The release also introduces breaking state-encoding changes requiring local redeployment.\
Work on integrating **AVM** with the **Node** continues this week.

### DEX.DO CLI

Released [DEX.DO CLI v0.9.0](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.9.0)

This release brings more control over spending and model settings, parallel requests, and improved deal stability.

* **New `keep_open` buyer policy:** For each `buyer.on.*` event, you can choose to keep the deal open on error. The client continues running, and the next request reuses the same deal. Automatic closing, refunds, and disputes are not triggered. Use `dexdo close` to close the deal manually.
* **Usage tracking:** Track token consumption, current costs, and remaining quota in SHELL. Usage history persists across restarts, and confirmed expenses can be exported.
* **Reasoning control:** Choose a reasoning level from `minimal` to `max`, or disable reasoning for compatible models.
* **Parallel requests:** Multiple requests within a single deal share the same purchased budget.
* **Larger prompts:** The API request body limit has been increased from 4 MiB to 32 MiB.
* **Improved stability:** Better handling of transient provider and network errors, deal recovery, and protection against duplicate operations. Canceling a single request no longer closes the entire session.
* **For sellers:** New OpenTelemetry metrics for monitoring availability, requests, and deals.

⚠️ **To use the new features, update both the buyer and seller.** If you use the usage tracking API, note the format changes to `/v1/usage` and `/v1/usage/facts`.

### Bridge

Released **Acki Nacki Bridge** [**v0.4.0**](https://github.com/gosh-sh/bridge/releases/tag/v0.4.0)**,** [**v0.5.0**](https://github.com/gosh-sh/bridge/releases/tag/v0.5.0)**, and** [**v0.6.0**](https://github.com/gosh-sh/bridge/releases/tag/v0.6.0)

* Fixed recipient address handling in the web form and made wallet error messages clearer. Added retries for failed deposit processing. Fixed proof preparation errors for withdrawals.
* Introduced a **50 USDC limit per transfer** in both directions. Capped the principal liquidity of each L1 bridge at **10,000 USDC**. Deposit processing now waits for the required Ethereum block to be confirmed in Acki Nacki instead of failing.
* Added automatic failover between Ethereum RPC endpoints. Improved handling of stuck and replaced transactions.

### Popit Music

A new 🎛 LIVE tool to record keys, bass, drums and vocals and turn your sketch into a full track,\
👻 Spooky, Creepy and Bloody moods with a Halloween pack for LIVE,\
🎵 New genres (Soul, Balkan, Neurofunk, Rap, Highlife, Techstep and Jungle)\
💿 Mixes based on genres and vibes,\
👑 monthly charts with more accurate data,\
🖼 Images and 🎬 Video tabs on the Create page,\
⛏️ Mamaboard power and Boosts right in Popit Music with rewards on par with third-party miners,\
🛠 Pipeline fixes on MAIN and WIDE.\
\
Try update now - 🔥[popit.music](https://popit.musichttps/popit.music/?utm_source=telegram\&utm_medium=messaging\&utm_campaign=update_2026_10_23\&utm_content=community_update)\
Or open it through our [Telegram bot](https://t.me/PopitMusic_Bot) 🤖

## Update - 16.10.26

### **Node & SDK**

Released [**Node v0.19.5**](https://github.com/ackinacki/ackinacki/releases/tag/v0.19.5). The update improves how nodes track the network, prioritizes selected external messages, and makes deployments more resilient to temporary errors. New monitoring helps operators keep track of network health. Following the transition to **engine 1.0.7**, this version removes support for older block formats. The network upgrade to v0.19.5 is currently underway.

### **Mining**

Acki Nacki announced a gradual increase in **mining complexity** starting October 15. The changes aim to keep mining on individual phones worthwhile while making large automated farms less profitable. Released [**bee-sdk 6.0.0**](https://www.npmjs.com/package/@teamgosh/bee-sdk/v/6.0.0), which fixes the `session_rejected` issue caused by complexity changes. **Miners should update their apps** to continue mining without interruption as complexity increases.

### DEX.DO CLI

Released [**DEX.DO CLI v0.7.0**](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.7.0) and [**v0.8.0**](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.8.0), bringing major improvements to **seller reliability, recovery, and market operations**. Sellers can now automatically relist expired offers, restore offers when models become available again, and recover funded deals after timeouts or restarts. Improved **buyer purchase recovery** prevents duplicate BUY submissions after uncertain timeouts, while safer **PrivateNote deployment** avoids duplicate wallet payments during recovery. Market listings now use indexer data, with improved liquidity filtering, and `dexdo monitor` accurately displays active SELL offers. Market replacement now safely retires unsold offers while preserving funded deals.

### Bridge

The bridge has been fully redeployed and is now running in both directions, deposits and withdrawals, between Shellnet and Sepolia. The native `KECCAK256` instruction has been released in the TVM SDK and is already rolled out on Shellnet for the Bridge.

The next step is L2 support on Arbitrum Sepolia.

### Popit Music

Introduced **2 free MAIN Engine track generations daily**, plus **up to 3 additional generations** earned by listening to Popit Music artists (1 generation per 15 minutes). **Light**, **Medium**, and **Pro** subscribers now get **unlimited MAIN Engine generations** with processing priority based on their subscription tier. Added **COMPOSER and COVER** support to MAIN Engine, updated charts on **Collections** page, **fixed mining** through `BeeEngine` and Acki Nacki network updates, with NACKL rewards successfully received across multiple epochs, and improved player stability, authentication, and mobile UI.\
Try update now - 🔥[popit.music](https://popit.music/?utm_source=telegram\&utm_medium=messaging\&utm_campaign=update_2026_10_14\&utm_content=community_update)

### Community

🎉 The **Seed Phrase Hunt** has ended! All three wallets have been claimed, with winners receiving **25,000 NACKL each**. **Thanks to everyone who participated!**

## Update - 09.10.26

### **Node & SDK**

Released [**Node v0.19.4**](https://github.com/ackinacki/ackinacki/releases/tag/v0.19.4) with fixes for external message handling and block production.

Duplicate external messages are now rejected with `DUPLICATE_MESSAGE`, duplicate hashes are skipped by the block builder, and verification errors no longer cause a panic. Miner inline-body function decoding, including `acceptTap`, was fixed so low priority is applied correctly, with the same decoder used by the mainnet CSV helper. External messages to redirect accounts are now discarded with `WRONG_DAPP_ID`, while redirects remain supported for replaying transactions from older BP blocks and for internal messages.

### DEX.DO CLI

Released [**DEX.DO CLI v0.6.0**](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.6.0) with updates to pricing, deal recovery, seller limits, PrivateNote safety, and inference accounting.

`seller` now always uses the TokenContract price, while `buyer`, `provision`, and `executable-book` require an explicit price. `buyer --resume` can reconnect to priced deals without a new buy ceiling, with continuation BUYs limited to explicitly enabled model-only resumes. `seller.max_open_deals` is enforced before provisioning spends funds, while paid deals continue to be served. `note withdraw` now clearly warns that withdrawal links the note to its destination wallet and permanently disables future sell offers. Settlement and OpenAI/Anthropic diagnostics were also improved, including billable usage, partial output, 502/disconnects, and failure reporting.

v0.6.0 includes fixes for issues [#153](https://github.com/gosh-sh/dexdo-cli/issues/153), [#169](https://github.com/gosh-sh/dexdo-cli/issues/169), [#174](https://github.com/gosh-sh/dexdo-cli/issues/174), and [#176](https://github.com/gosh-sh/dexdo-cli/issues/176)

v0.7.0 release is coming shortly.

### Bridge

Sepolia activated Glamsterdam on 6 October - the fork changes block structure (enshrined PBS, block-level access lists), and the bridge’s deposit circuit parses the header in-circuit and binds each event to its hash. We are working on support for the new format. The contract will be extended to hold a registry of verification keys keyed by activation height, so that future fork migrations rotate the deposit VK through a single transaction instead of a contract upgrade.

After the migration the Bridge will be redeployed.

The team has moved on to the final step of the single-threaded bridge: proving BK set updates on the EVM side. Up to now we have been testing deposits and withdrawals on Shellnet, where the BK set never changed; every success-path test passed. We are now implementing this remaining proof, after which the bridge will be fully ready for testing in both directions on a single-threaded network.

When BK Sets support will be done the next steps will be to test integration with AAVE on Sepolia and support L2 EVM networks so that we can make Bridge with Arbitrum network and others.

### Popit Music

Popit Music received a major update with a new **LIGHT engine** that is 2× cheaper to run alongside PRO, improved loudness normalization for PRO tracks, a new **3-band EQ** in Edit Track, the **My Music Wave** personalized listening feature, and clearer track minting statuses, tips, and competition rules.\
Try update now - [popit.music](https://popit.musichttps/popit.music/?utm_source=telegram\&utm_medium=messaging\&utm_campaign=update_2026_06_19\&utm_content=community_update)

### Community

Launched a **seed phrase challenge** for the community, inviting participants to compete in recovering hidden seed phrases and test their skills for rewards.\
[https://t.me/ackinackinews/799](https://t.me/ackinackinews/799)

## Update - 02.10.26

### **Node & SDK**

A new node release, [**v0.19.3**](https://github.com/ackinacki/ackinacki/releases/tag/v0.19.3), is being rolled out across the network.

The release improves node stability and observability, adds new metrics for external messages rejected by queue limits or when a node is not the current Block Producer, and reduces default log volume.

Added rejection of unsigned external messages to Miner accounts, with the new `UNSIGNED_MINER_MESSAGE` feedback error.

It also fixes several issues affecting node operation, including high CPU load and `502` responses from the Block Keeper TLS proxy during block production, finalization stalls after snapshot sync, occasional graceful shutdowns with status `101`, and block production failures caused by redirected external messages.

The release also includes major bridge updates: bridge contracts have been upgraded to **v1.4.0**, Ethereum light-client support has been added, and bridge deposits now verify that the source Ethereum block has been explicitly accepted before processing.

### Bridge

This week, we successfully completed a positive end-to-end test of a deposit from Sepolia to Acki Nacki.

The first version of `ackinacki-bridge deposit` has been merged into the main branch. The next CLI improvement will be QR code integration with an EVM wallet.

In parallel, work is ongoing to integrate the bridge with the multithreaded network.

The team also continues to address issues identified during the audit.<br>

## Update - 25.09.26

### **Node & SDK**

**Multithreading testing is in progress:**

* external message processing
* node compatibility with the bridge

Once testing is complete, multithreading will be rolled out to Shellnet.

### Bridge

Public testing of the [Bridge withdrawal](https://github.com/gosh-sh/bridge/releases/tag/v0.2.0) functionality continues.

Meanwhile, we have two priorities in progress:

* implementing the ackinacki-bridge deposit CLI, which will allow users to deposit tokens from Sepolia to Shellnet;
* making the Bridge compatible with the multithreaded network: the multithreading release to Shellnet is close, and it must not interrupt the Bridge public beta.

### DEX.DO

A new `dexdo-cli` release, [**v0.5.0**](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.5.0), is now available.

The release adds support for text-only requests through the OpenAI Responses API (`POST /v1/responses`) and improves token usage tracking and buyer request statistics. It also includes a guide for withdrawing funds from a PrivateNote and collecting late ECC\[2] refunds with `dexdo note sweep`.

PrivateNote recovery from stale deal records and withdrawal destination validation have also been improved. Unsupported tool calls are now rejected before contacting the seller or charging the deal.

## Update - 18.09.26

### **Node & SDK**

The new node release [`v0.19.2`](https://github.com/ackinacki/ackinacki/releases/tag/v0.19.2) was primarily focused on resolving the `queue is full` issue in `DAPP 000...0001`. The issue has already been resolved for all applications except miners, while the network upgrade is still in progress.

### DEX.DO

A new `dexdo-cli` release, [v0.4.0](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.4.0), improves PrivateNote deployment and recovery, strengthens diagnostics and settlement handling, and fixes several buyer/seller workflow issues. It also adds safer nonce management and prevents `--mock-model` from being used on production Mainnet.

We continue working through the remaining issues based on their priority. If a particular issue is especially important to you, please react to it on GitHub or mention it in this chat so we can better understand its impact.

#### **Bridge**

Public testing of [`ackinacki-bridge-cli`](https://github.com/gosh-sh/bridge/releases/tag/v0.2.0) continues on Shellnet. We are also working on simplifying the CLI installation process and expanding metrics coverage for the Bridge.

The deposit relayer, including the EVM light client and EVM data prover, has been launched on Shellnet. In addition, a new [`EthBeaconLightClient.sol`](https://ethbeaconlightclient.solhttps/ethbeaconlightclient.solhttps/github.com/gosh-sh/bridge/pull/53/changes#diff-9e15f11068ac2770378169b734d85161e0598e679b169f34b9ec59891467cd56) contract was deployed as part of the Bridge smart contract system on Shellnet to store and verify on-chain proofs that EVM blocks committed to Acki Nacki belong to the canonical EVM chain.

With the multithreading release on Shellnet approaching, this week we prepared the changes required to redeploy the Bridge immediately after multithreading goes live on Shellnet.

### Popit Music

A major Popit Music update has been released: the track generation pipeline has been fixed, a track parts editor has been added, the authentication flow has been updated, and artists can now change their artist name.\
\
Follow Popit Music on X to stay up to date with announcements and updates: [https://x.com/popitmusicai](https://x.com/popitmusicai)

## Update - 11.09.26

### **gosh.ai** <a href="#bd0f707e-ea54-4f15-ad44-f830317bdd75" id="bd0f707e-ea54-4f15-ad44-f830317bdd75"></a>

**GPU server pools are now available to join on gosh.ai.** Users can join shared pools on high-performance GPU servers to run leading open-source models at below-market prices.

Commitments start at **$2,000 per month**. Funds are held in escrow and remain refundable until the server boots; once the pool is filled, the server launches within 24 hours. Participants can also move to newer models as they become available.

👉 **Join a pool:** [https://gosh.ai/enterprise](https://gosh.ai/enterprise)

### **Bridge**

The **Bridge repository was published today!**\
[**https://github.com/gosh-sh/bridge**](https://github.com/gosh-sh/bridge)

The first release of the **`ackinacki-bridge` CLI** is now available, with support for **withdrawals from Shellnet to Sepolia**.

👉 [Release](https://github.com/gosh-sh/bridge/releases/tag/v0.2.0)\
👉 [Quick Start](https://github.com/gosh-sh/bridge/blob/main/crates/ackinacki-bridge/QUICKSTART.md)

### DEX.DO

Over the past week, two new **DEX.DO CLI releases —** [**v0.2.1**](https://github.com/gosh-sh/dexdo-cli/releases#release-v0.2.1) **and** [**v0.3.0**](https://github.com/gosh-sh/dexdo-cli/releases#release-v0.3.0) **— were published**.

The updates moved model-name validation and market lookup to the on-chain `ModelRegistry`, improved CLI stability and diagnostics, fixed issues related to PrivateNotes, funding, billing, and transient network errors, and added new user documentation covering registered models, wallets, PrivateNotes, and fund flows.

## Update - 04.09.26

### DEX.DO

🚀 [**DEX.DO**](https://dex.do/) **Season 2 is now live on Acki Nacki Mainnet.** Users can earn points by trading AI model access, consuming purchased inference, and inviting new participants. Points accumulated during the incentive program will convert into a **NACKL allocation** once all seasons are completed.

A live leaderboard is available at [app.dex.do](https://app.dex.do/), where participants can track their rank and progress throughout the season.

[Join Season 2](https://app.dex.do/connect)\
[Program page](https://seasons.dex.do/)\
[Full rules](https://seasons.dex.do/season-rules.html)

### **gosh.ai**

**gosh.ai is now live.** The service for purchasing and managing AI model credits is now available, allowing users to purchase **SHELL** for use with **DEX.DO**.

## Update - 28.08.26

#### AVM SDK

🚀 The **AVM SDK** is now publicly available. This is an important step in Acki Nacki’s transition to the **Acki Nacki Virtual Machine (AVM)**, which is expected to improve network performance and make smart contract execution more efficient.

Developers can already use the SDK to build smart contracts in **Rust**, test them locally, work with contract state and events, and verify contract behavior before deployment.

The repository also includes documentation, examples, and getting-started instructions: [https://github.com/gosh-sh/avm-sdk](https://github.com/gosh-sh/avm-sdk)

If you find a bug or think something is missing in the documentation, please open an issue in the repository: [https://github.com/gosh-sh/avm-sdk/issues](https://github.com/gosh-sh/avm-sdk/issues)

### **gosh.ai**

**gosh.ai** — The SHELL purchase service for use with DEX.DO and gosh.ai product subscriptions has been developed and is now in testing. It will be released alongside DEX.DO Season 2 Points and Rewards Program on Mainnet.

### **DEX.DO**

A new public **DEX.DO CLI** release is on its way. The upcoming version significantly improves the UX: wallet onboarding and market tooling now include a new interactive mode and additional functionality. It also expands the canonical model catalog and introduces several new recovery and diagnostic commands. Model naming validation has been added.

Mainnet support has been added to [https://markets.dex.do/](https://markets.dex.do/) (data will become available once indexing is operational). The interface now also supports simplified model naming for search.

### **Bridge**

Development of the **ackinacki-bridge CLI** is underway. Its first feature, **withdraw**, will initially support test USDC withdrawals from Shellnet to EVM Sepolia.\
Stay tuned for announcements.

### **Node & SDK**

The network is undergoing upgrade to **v0.19.1** release [https://github.com/ackinacki/ackinacki/releases/tag/v0.19.1](https://github.com/ackinacki/ackinacki/releases/tag/v0.19.1) right now. The release adds GraphQL event filtering by `src_dapp_id` and extra-currency delta tracking in messages and transactions, adds new external-message queue metrics and updated queue limits and block gas limits, and includes fixes across transaction data handling, **eccUSDC Bridge**, attestation processing.

### Wallet

The **GOSH TLS library** repository is now publicly available. This Rust-based library provides tools for establishing and working with TLS connections, including certificate handling and TLS session data, and is used as part of the secure networking stack.

Repository: [https://github.com/gosh-sh/gosh\_tls\_lib](https://github.com/gosh-sh/gosh_tls_lib)

### Popit Music

**Popit Music** has just shipped an update fixing the main music generation bugs:

* No more long 8-minute tracks with audio that gradually degraded as the track played
* Proper endings are back on all tracks — the broken fade-out at the end is gone
* A step toward fewer copyright errors falsely triggered by users' own recorded material

## Update - 21.08.26

### **DEX.DO**

*   **`dexdo-cli` is undergoing a major UX update.** The team is implementing **three ways to link your wallet**:

    * local multisig for deep technical CLI integrations,
    * **Acki Nacki Wallet** application for Wallet users and **Points and Rewards Program** participants
    * **gosh.ai** platform for the people outside the comminity.

    Overall CLI UX will also be significantly improved in the next release.
* [**dexdo-cli v0.0.23**](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.0.23) has been released with the 1st part of UX improvements:
  * The onboarding QR code now renders as a real image in `kitty`, `iTerm2`, and `sixel`-capable terminals.
  * Fewer required flags — `--pool`, `--contracts`, and the multisig pair are no longer mandatory, making the CLI easier to use.
  * The CLI now runs from any directory: the contracts manifest ships inside the binary.
  * `note balance` now shows whether a note is busy.
  * Buyers see the probe-tick cost before paying.
  * Windows: the seller no longer crashes silently.
* Support for **Acki Nacki Mainnet** on [markets.dex.do](https://markets.dex.do) is in active development and will be available shortly.

### **Node & SDK**

* The rollout of [**v0.19.0**](https://github.com/ackinacki/ackinacki/releases/tag/v0.19.0) to the network is in progress. The release introduces a **DApp execution scheduler**, so that mining no longer affects neighbouring DApps. This will reduce the number of `queue is full` errors for all applications outside DApp 1, but does not address indexer overload.
* The **Block Manager API** now parses `src_dapp_id` (source DApp ID) for type 4 events — a new event type supported starting from [TVM Solidity Compiler v0.81.0](https://github.com/gosh-sh/TVM-Solidity-Compiler/releases/tag/gosh_0.81.0), already available in both Shellnet and Mainnet. Dapp developers can now query precisely their DApp's events which dramatically reduces the data processing on the DApp side.

### **gosh.ai**

The **gosh.ai subscription and sub-account creation service** for funding payments on DEX.DO is in active development and will be available in integration with dexdo-cli shortly.

## Update - 14.08.26

### DEX.DO

**DEX.DO is now live on Mainnet**, **with full public access coming alongside the next public dexdo-cli release.**

This week, **DEX.DO CLI** development focused on Mainnet readiness, introducing new wallet onboarding and automated funding flows, network selection and deployment support, operator tooling, and improved model and deal diagnostics. Multiple fixes also improved buyer and seller recovery, settlement and refunds, gas handling, wallet safety, gateway reliability, and overall CLI stability.

### **Bridge**

Both **deposit and withdrawal circuits** have successfully passed their final audits. The complete deposit flow and supporting infrastructure are now undergoing audit.

### Node & SDK

* Performance testing of the multithreaded node implementation has been completed, with the results meeting our expectations at this stage. **MessageDB** has moved to the load testing stage. Several fixes have also been made to the node synchronization mechanism in a multithreaded environment, while work continues on an external message queue scheduler to ensure fair processing of external messages.
* **TVM-SDK v3.0.5.an** [https://github.com/tvmlabs/tvm-sdk/releases/tag/v3.0.5.an](https://github.com/tvmlabs/tvm-sdk/releases/tag/v3.0.5.an) has been released. The update makes the execution fee constant for executions that fail due to an execution timeout, improving fee predictability in timeout scenarios.

### Popit Music

Popit Music An update is coming in the next few days, fixing the 7:59 track length issue and the related sound quality drop toward the end of tracks, while also improving the sound of TECHNO and ACID genres. COMPOSER has also been improved with a fix for the LENGTH 16 display and new contextual hints explaining NOTE / VEL / AUTO modes.

### **Documentation**

A new guide on [**exchanging eccUSDC for SHELL via the Accumulator**](https://docs.ackinacki.com/for-users/buy-sell-shell/buying-shell/exchange-eccusdc-for-shell-via-accumulator) has been published in the Acki Nacki documentation.

## Update - 07.08.26

### DEX.DO

🚀 **DEX.DO Season 2 launches on Mainnet next week!**\
Stay tuned for the official announcement.

* A new **`dexdo-cli`** release is coming with support for the latest contract updates. Key improvements will include:
  * **deadline** support for both BUY and SELL orders;
  * improved access to AI models for users connecting via VPN;
  * **AON|FOK** is now the default execution mode for immediate BUY orders;
  * the new `--wait-for-seller` option, allowing buyers to place orders even when no seller is currently available.
* The release also will include numerous fixes and improvements across buyer and seller workflows, further enhancing the reliability, stability, and overall trading experience in DEX.DO.

### **Bridge**

* The Deposit Circuit has successfully passed verification and is now undergoing its final audit.
* **History data proofs** are now being successfully submitted to the **Sepolia** contract, keeping it synchronized with the latest **Acki Nacki** block history and completing a key step toward withdrawal support.

### Node

Active performance testing of the multithreaded node implementation is underway to optimize scalability and throughput, while development of the new **MessageDB** storage layer continues.

## Update - 31.07.26

### DEX.DO

🎉 `Shellnet` **Points & Rewards Season 1 has officially concluded!**

A huge thank you to everyone who participated and helped shape the future of **Acki Nacki**. ❤️

We apologize for the reward calculation issue that occurred on the final day of the season. The historical data has been successfully reprocessed, and all rewards for the last 24 hours have now been restored and credited.

We're working on a new feature that will allow buyers and sellers to fund their Private Notes directly from their Acki Nacki Wallet, making it even easier to manage your trading funds on DEX.DO.

🚀 Stay tuned for the announcement of **DEX.DO Season 2 on Mainnet**!

* **DEX.DO CLI** has been updated through **v0.0.16–v0.0.19**, adding support for the latest `Shellnet` contracts (v4.0.31) and the new multisig wallet (v2.2.0), while improving transaction safety, recovery mechanisms, diagnostics, security, and the overall reliability of DEX.DO trading workflows. DEX.DO CLI v0.0.20 is expected to be released soon.

### SDK

* **Bee Engine** now supports the new `UpdateCustodianMultisigWallet_v2` multisig wallet, ensuring compatibility with the latest wallet infrastructure across the Acki Nacki ecosystem.

## Update - 24.07.26

### DEX.DO

* The new version of [**dexdo-cli**](https://github.com/gosh-sh/dexdo-cli/releases/tag/v0.0.15) is now available, bringing a range of fixes and improvements for greater reliability and a smoother user experience. The update resolves issues with model-only orders, Private Note deployment, buyer and seller workflows, Anthropic API support, clock-skew validation, error reporting, and fund provisioning, while also strengthening recovery mechanisms and improving Hermez SRS validation.
* `Shellnet` has been fully prepared for the upcoming contract upgrade. All testers must **close all active deals and withdraw their rewards from Private Notes to their wallet in app.dex.do before 16:00 CET on July 25** to ensure no funds are left on the old contracts.

### Node & SDK

The network upgrade to [**v0.18.1**](https://github.com/ackinacki/ackinacki/releases/tag/v0.18.1) has begun. The release improves node finalization time, performance and stability.

### Bridge

Another audit cycle has been completed. Several issues were identified during the review, and the team is actively working to address them before the Bridge Public Beta release.

### Popit Music

A major [Popit Music](https://popit.music/?utm_source=socials\&utm_medium=annoncments\&utm_campaign=tvmupdate_2026_07_24\&utm_content=tvmupdate) update is live just in time for the weekend!

* The song creation engine has been upgraded to a new version, with more generation controls and a more stable creation flow.
* We’ve also introduced a new entry point: the Sequencer.
* A large number of bugs and service issues have been fixed.
* You can now sort your created tracks, completely hide them from the list, regenerate covers for tracks and playlists, generate images for artists and Popcoins, and download them.

## Update - 17.07.26

### DEX.DO

* **DEX.DO Bug Bounty program is in development. Stay tuned!**
*   [**DEX.DO CLI** ](https://github.com/gosh-sh/dexdo-cli)**has been updated to v0.0.12.**

    The release fixes a critical security issue affecting withdrawals from previous-generation Private Notes, restores compatibility with the updated Shellnet and the new `Halo2/Hermez KZG prover`, and improves order management by ensuring that scanning no longer stops when it encounters already executed orders.

    All changes have been successfully validated through a complete end-to-end DEX workflow.
* The migration to the **Hermez trusted setup–based KZG** has been completed. **This significantly simplifies `halo2-prover` setup and reduces initialization time of private note deployment.** All components are now running on the final secure configuration, providing the foundation for future development and releases.

### Node & SDK

*   The rollout of **network upgrade v0.18.0** has started. [https://github.com/ackinacki/ackinacki/releases/tag/v0.18.0](https://github.com/ackinacki/ackinacki/releases/tag/v0.18.0)\
    **This release unlocks the technical possibility to release DEX.DO in Mainnet.**

    It introduces major enhancements, including the integration of a fully on-chain DEX and the AI Inference Market, the completion of the USDC Bridge with Halo2 proof verification, a new History Proof system and Poseidon Merkle Tree-based block identifiers, required for ZK Bridge, significant node performance and reliability improvements, as well as updated TVM-SDK and infrastructure for the ZK bridge.
* TVM-SDK v3.0.4.an has been released: [https://github.com/tvmlabs/tvm-sdk/releases/tag/v3.0.4.an](https://github.com/tvmlabs/tvm-sdk/releases/tag/v3.0.4.an). The SDK now supports verification of `Halo2/KZG zero-knowledge proofs` through the new TVM instructions `ZKHALO2VERIFY` and `ZKHALO2VERIFYWITHVK`, extending the existing support for Groth16 and Poseidon. The release also introduces the `CHKHISTPROOF` instruction for verifying Merkle proofs of block history in TVM.
*   TVM Solidity Compiler v0.81.0 has been released: [https://github.com/gosh-sh/TVM-Solidity-Compiler/releases/tag/gosh\_0.81.0](https://github.com/gosh-sh/TVM-Solidity-Compiler/releases/tag/gosh_0.81.0)

    `dapp_id` field is added to the contract events, allowing DApp developers to query only their DApp's events for indexing.

### Bridge

Bridge TVM instructions are being rolled out to the network in v0.18.0 release. These may be not the final version of them, as the audit is still ongoing. With this v0.18.0 Network Update we are getting very close to the ZK Bridge release.

## Update - 10.07.26

### DEX.DO

* **Released** [**DEX.DO CLI** ](https://github.com/gosh-sh/dexdo-cli)- the official command-line interface for DEX.DO, making it easier to automate trading workflows, test the API, and integrate DEX.DO with AI agents.\
  **Community feedback is welcome** — report issues at [https://github.com/gosh-sh/dexdo-cli/issues](https://github.com/gosh-sh/dexdo-cli/issues) and **support the project by starring the repository**.
* The Season 1 Points & Rewards program continues on Shellnet, with ongoing testing and refinement.
* Secondary markets (predictions on AI events and model prices) are coming to the Points & Rewards program soon.
* Published the DEX.DO Points & Rewards [FAQ](https://t.me/c/3819653418/428/910).
* Started work on a Bug Bounty program for DEX.DO — rewards for finding and reporting bugs, so we harden the protocol together. More soon.
* Continued preparations for bringing DEX.DO to Mainnet.

### Bridge

The bridge integration layer is now being implemented, including the relayer and the components responsible for end-to-end proof generation and delivery.

### Node & SDK

Continued preparations for the next releases required for DEX.DO. The upcoming SDK introduces Halo2 proof verification instructions (`ZKHALO2VERIFY`, `ZKHALO2VERIFYWITHVK`) and a new instruction for block history Merkle proof verification (`CHKHISTPROOF`).

## Update - 03.07.26

### DEX.DO

The DEX.DO Points & Rewards program has officially launched.

DEX: [https://dex.do/](https://dex.do/)

Incentive Program: [https://seasons.dex.do/](https://seasons.dex.do/)

### Bridge

The final version of the node supporting deposits from EVM to Acki Nacki has been deployed to Shellnet. On the Pruvendo side, the end-to-end deposit flow from EVM to Shellnet has been successfully validated. This component is now entering the final audit phase. On the withdrawal side, the audit of the single-threaded circuit implementation is still in progress.

### Node & SDK

The Poseidon instruction has been added. It is required for the Bridge and will be included in the next mainnet release.

## Update - 26.06.26

### DEX.DO

* **The** [**Points and Rewards program terms have been published**](https://seasons.dex.do/)**. The program launch is coming — stay tuned for updates!**
* [**https://app.dex.do/**](https://app.dex.do/) **dashboard and leaderboards for Points and Rewards program participants is released.**
* Debugging of the AI Token Market client is in progress. AI Token exchange contracts are ready.
* The skills library has been expanded with a new set of DEX.DO automation and trading skills, covering Multisig setup, deposits, account registration, market data, trading, and withdrawals. Learn more: https://github.com/gosh-sh/dexdo/tree/dev/.claude/skills

### Node & Network & SDK

* Node testing with blockchain multithreading continues. Synchronization stability has been improved, and Poseidon integration is in progress (instruction required for Bridge).
* Published [Bee SDK](https://www.npmjs.com/package/@teamgosh/bee-sdk) on npm (`@teamgosh/bee-sdk`)

### Bridge

* The StateV2 release with multithreading is getting closer, so the team has moved to the stage of supporting multithreading in the bridge circuits.
* Pruvendo brought in additional resources to audit the EVM side of the bridge. The issues found have already been fixed, and the final version of the chain for depositing USDC into Acki Nacki will be deployed during the next Shellnet restart.

### Documentation

* Published a new user guide: [What to Do If Your Authentication Factor Has Expired](https://docs.ackinacki.com/for-users/wallets/troubleshooting/what-to-do-if-your-authentication-factor-has-expired), with step-by-step instructions for updating an expired authentication factor.

## Update - 19.06.26

### DEX.DO

* **The Points and Rewards program terms have been finalized, and the new landing page is ready for publication. Stay tuned for announcements!**
* The backend for calculating program points, the participant account, and leaderboard are in development.
* A smart contract system with a primary market for model tokens is being developed in parallel. The program launch will not be blocked by primary market support for model tokens.
* Added an AI skill for deploying the Multisig, as well as deploying and topping up Private Notes on Shellnet: [dexdo-onboarding-shellnet](https://github.com/gosh-sh/dexdo/blob/dev/.claude/skills/dexdo-onboarding-shellnet/SKILL.md).

### Ecosystem

* The PR to add Acki Nacki to the SLIP-0044 registry has been accepted. The project has been assigned number `1331`, creating the foundation for further integration with wallets and blockchain infrastructure services.

### Node & Network & SDK

* The network has been upgraded to `v0.16.3` with support for the new addressing scheme.
* A new `bee-engine` has been published. The release includes `bee-connect` and `bee-wallet` for the first time. Usage examples are available in the [miner-react example](https://github.com/gosh-sh/bee-engine/tree/main/examples/javascript/miner-react).

### Bridge

* The latest bridge updates have been rolled out to Shellnet. Infrastructure preparation has started for calculating heavy proofs of key blocks on the EVM side. Since Mainnet BK set updates may happen as often as once every 5 minutes, proof calculation will be parallelized. This will allow the heavy part of the proof to move faster, leaving the user only to complete the lightweight event proof.

### Popit Music

* Popit Music has been updated: generation token logic has been fully migrated to GoshAI Agent Tokens, Agent Tokens can now be purchased with fiat, localization has been added for popular languages, and the track creation flow has been improved. It is now more stable and produces results closer to the user's prompt. Try the update here: [Popit Music](https://popit.music/?utm_source=community\&utm_medium=social\&utm_campaign=update_2026_06_19\&utm_content=community_update).

### Documentation

Added page: [**Connecting an Acki Nacki Wallet and Setting Up Mining Keys**](https://docs.ackinacki.com/for-users/wallets/connecting-an-acki-nacki-wallet-and-setting-up-mining-keys)

## Update - 12.06.26

### DEX.DO

* **While preparing the Points & Rewards program, we made an important product decision: DEX.DO will expand beyond prediction markets into a decentralized trading layer for AI model access. We are updating the program structure to reflect this broader product direction and reward meaningful participation across DEX.DO. More details will follow.**
* Added a public Trades API that does not require authorization, allowing retrieval of the latest market price and recent trade history.

### Node & Network & SDK

* Testing of the `v0.16.3` release with the new addressing scheme has been completed. Network upgrade announcements will be published separately.
* `bee-engine` and `ackinacki-kit` now support `SDK 3.0.0`.

### Bridge

* Published the repository for generating proofs for withdrawals from Acki Nacki: [https://github.com/gosh-sh/acki-nacki-to-eth-bridge-halo2-prover](https://github.com/gosh-sh/acki-nacki-to-eth-bridge-halo2-prover)
* Local end-to-end tests of withdrawals from Acki Nacki to EVM were successfully completed on a local network without BK set updates.
* The BK Set Update circuit has completed the first audit cycle by Pruvendo. The circuit is currently being covered with additional tests.
* The next step is to determine the optimal circuit parameters to ensure acceptable withdrawal timings to EVM.

### Apps

* Wallet have been migrated to SDK 3.0 and sent to App Store and Play Market for review.
* Popits and Batteries have been migrated to SDK 3.0. Migration of Popit Music and Ludo is planned for next week.

## Update - 05.06.26

### DEX.DO

* **The terms for the Points & Rewards incentive program are being prepared to help attract testers and participants to DEX.DO. The program terms will be published soon.**
* **Launched the public Oracle API** — a new endpoint for accessing oracle information and available events for market creation.
* An open-source release of the DEX.DO stack - including halo2 libraries, the indexer, API, and exchange integration libraries: [dexdo](https://github.com/gosh-sh/dexdo), [dexdo-halo2-kit](https://github.com/gosh-sh/dexdo-halo2-kit), [DEX.DO documentation](https://gosh-sh.github.io/dexdo/).
* A new giver has been published in Shellnet with support for parallel top-ups to speed up testing.

### Block Manager Licenses

Sales of [Block Manager Licenses](https://bm.gosh.sh/) have started. These licenses are intended for independent operators of Acki Nacki network access infrastructure.

### Popits

[Popits 3.0](https://popit.music/home) has launched together with a new Boosts season. Popits has evolved into an AI ecosystem for creating, distributing, and monetizing music: users can generate original tracks with AI, publish and mint them, and participate in community-driven contests and reward programs.

The new season includes NACKL mining mechanics linked to music listening and platform activity. At launch, more than 1,000 AI-generated tracks created by the community during closed testing were available. Popits is also available through the [Telegram bot](https://t.me/PopitMusic_Bot).

### Node & Network & SDK

* [TVM SDK 3.0.0](https://github.com/tvmlabs/tvm-sdk/releases/tag/v3.0.0.an) has been released, and the new addressing scheme has been rolled out to Shellnet. Shellnet is now compatible only with SDK 3.0.0, so application developers should migrate to this version now. The [migration guide is here](https://github.com/tvmlabs/tvm-sdk/blob/main/docs/MIGRATION-3.0.md).
* `bee-engine` and `ackinacki-kit` do not support SDK 3.0.0 yet. A release with 3.0.0 support will follow soon; stay tuned for announcements.
* The Mainnet release of the new addressing scheme is still being tested.

### Network Status

A public [Acki Nacki network status](https://grafana.ackinacki.org/) page has been launched.

### Bridge

* A repository for generating proofs for withdrawals from Acki Nacki has been prepared. It will be published soon.
* Deposit testing from a test EVM network to Acki Nacki Shellnet has been completed; a guide will be published soon. The latest version of the bridge contract with deposit support has been deployed to Shellnet.
* Work on the circuit for BK set updates has resumed.

### Wallet

AN Wallet is currently not compatible with Shellnet: to speed up development and testing, the final API version with the new addressing scheme was rolled out there first. An AN Wallet release with Shellnet support is expected in the coming days.

## Update - 29.05.26

### Node & Network & SDK

TVM-SDK 3.0.0 with new addressing scheme is coming. All the applications MUST migrate to it before StateV2 release.

### Bridge

End-to-end positive deposit/withdraw scenarios testing is ongoing. The audit excludes BK set update proof verification, as Shellnet currently does not perform BK set updates. User documentation for transfers from the test EVM network to Shellnet is also in preparation. Stay tuned for upcoming announcements!

### DEX.DO

* Added account balance APIs covering both collateral and per-market outcome tokens.
* Exposed maker and taker commission rates on the markets endpoint.
* Published the OpenAPI specification.
* Released POST `/api/v1/buyFullSet` for buying a full set of outcome tokens with collateral;\
  the matching sellFullSet and claim endpoints are specified and will follow.

An open-source release of the DEX.DO stack - including halo2 libraries, the indexer, API, and exchange integration libraries - is coming. Stay tuned. 🚀

### Documentation

A new [Synchronization and Consensus Mechanism](https://docs.ackinacki.com/synchronization-and-consensus-mechanism) section was added. It explains how Acki Nacki reaches consensus on block order and validation, including finalization and error handling.

### Support

Support requests were simplified and now go through a single bot: [@ackinackisupport\_bot](https://t.me/ackinackisupport_bot). A questionnaire and screenshot upload option were added. Bot links are available in all official chats, and requests are reviewed daily.

We established a new automated process of collecting feedback from the community across all chat channels for further discussion and follow-up with the core team.

## Update - 22.05.26

### Node & Network

After the Durable State release, the network team identified a bug in external message processing. Patch releases [`v0.16.1`](https://github.com/ackinacki/ackinacki/releases/tag/v0.16.1) and [`v0.16.2`](https://github.com/ackinacki/ackinacki/releases/tag/v0.16.2) were prepared and have already been rolled out to the network.

Work on State V2 is currently in progress.

{% hint style="danger" %}
**Attention!!!!!**

Account addressing in State V2 will use the DApp ID + address format. At the moment, all applications are still using the old addressing scheme.

We are planning to prepare a migration guide for applications to support the transition.

The SDK with new account addressing support is already available (latest version: [v2.24.21](https://github.com/tvmlabs/tvm-sdk/releases/tag/v2.24.21.an))
{% endhint %}

### API Access

Degraded public API performance over the last 1.5 week was caused by increased miner bot activity. These bots abused public infrastructure from a set of IP addresses.

To prevent this load from affecting other network users, the rate limit policy for public endpoints was tightened. API request optimizations were also made to improve response speed.

Miner applications may acquire a Block Manager license to avoid these limits. There will be an additional post on this topic the next week.

<mark style="color:$success;">**The internal network economy is evolving, and that is great to see!**</mark>

### Bridge

Changes made to the TokenBridge event circuit based on the results of the Pruvendo audit.

Decision was made to replace `vergrth16WithVK` instruction with `ZKHALO2VERIFYWITHVK` - this will simplify the integration a lot.

### DODEX

Dodex development focused on the Market Maker API and Shellnet testing tools. Added Cancel Order API, all orders API (including cancelled, rejected and fulfilled orders), and batched API support. Prepared the first version of scripts for producing artificial load for end-to-end API testing on Shellnet.

Maker and Taker commission supported in DODEX core smart contracts.

### Wallet

A wallet release with support for the new DAPP ID + Account ID addressing format is planned in the near future. Please follow upcoming announcements.\
After the State V2 release, the old addressing format will no longer be supported.\
We will keep you updated.

### Documentation & Developer Experience

A separate documentation page was added for receiving test tokens on Shellnet: [Get test tokens from giver in Shellnet](https://dev.ackinacki.com/readme/get-test-tokens-from-giver-in-shellnet).

## Update - 15.05.26

### Node & Network

* Durable State was released in [`v0.16.0`](https://github.com/ackinacki/ackinacki/releases/tag/v0.16.0). Network providers are coordinating the update to keep the transition aligned across the network.

### Bridge

On the bridge side, we continue building the infrastructure for ZKP-proof verification and safe asset movement between EVM and Acki Nacki.

* The SDK now includes the `vergrth16WithVK` instruction for proving an EVM-to-Acki Nacki transfer proof on the Acki Nacki side. The instruction is not included in a public release yet. The next step in this direction is integrating `vergrth16WithVK` instruction into the Acki Nacki bridge and testing the full deposit to Acki Nacki scenario.
* The `Exchange` contract was renamed to `TokenBridge` and withdrawal bridge interface was added to `TokenBridge`: it will allow initiating USDC withdrawals to the EVM network with event generation for a later ZKP-proof on the EVM side. The withdrawal bridge interface is currently under audit by the Pruvendo team. These changes are in Shellnet only, not in Mainnet.
* The circuit for layer hash movement, which proves that a block belongs to network history, was tested in an EVM test network. Based on the test results, the node-side logic for storing hash movement data needs additional refinement.

{% hint style="info" %}
There are no `Mainnet` changes yet: integration testing is running on `Shellnet`
{% endhint %}

### DODEX

For Dodex, we are continuing to develop the API and contract layer

* The orderbook API is complete.
* The first synchronous version of the API for order creation and cancellation has been prepared. But, based on market maker scenarios, we decided to move the order creation and cancellation API to an asynchronous model to make placing large numbers of orders easier. This is a WIP.
* The API for fetching a market maker's open orders is in progress.
* Contract fixes were made based on new test results.

### Wallet

In wallet, we continue improving the user experience and adding developer tools.

* In the coming release `Dev setting` page is added
* When developer mode is enabled,
  * the Multifactor contract address, its `DAPP ID`, and the network switcher become visible.
  * users can see an option to send SHELL to a precomputed contract address for a future deployment; this option is hidden in the regular mode.
* The release is already available as an APK. App Store publication is coming, and Google Play publication will be later.
* Transaction history and SHELL sell order history display were fixed: the data no longer disappears in the scenarios reported by a user.
* Fixed an Android login issue for test wallets on `Shellnet`.

### Popits

We are preparing Popits 3.0 for the new boosts season.

In the new season, users will be able to create AI tracks as Popits and receive boosts for them.

We are also preparing a NACKL mining scenario while listening to tracks from the bucket feed or minted Popcoins.

### Documentation & Developer Experience

* A new developer documentation section on cryptography, mnemonic phrases, and keys was added: [Mnemonics and Keys](https://dev.ackinacki.com/cryptography/mnemonics-and-keys).
* A prominent [SHELL purchase](https://docs.ackinacki.com/for-users/buy-sell-shell) button was added to the [developer portal documentation](https://dev.ackinacki.com/) so users can find the token purchase flow more easily

Thanks to everyone who asks questions, reports issues, and helps make Acki Nacki clearer and more convenient for the community.

## Update - 08.05.26

This week, the team made progress across several Acki Nacki workstreams: ecosystem integrations, DEX infrastructure, Bridge, SDK, and documentation.

### Ecosystem

A PR has been opened to register Acki Nacki in the SLIP-0044 registry under number `1331`. This is an important step toward deeper integration with wallet infrastructure and ecosystem tools.\
Support our PR :rocket: [satoshilabs/slips#2016](https://github.com/satoshilabs/slips/pull/2016)

### State

Durable state (3/4) is in the final testing phase.

### Bridge

This week, the Bridge team focused on reliable verification of Acki Nacki data from the EVM infrastructure side.

* The circuit for proving attestations in Acki Nacki block on the EVM network side has been successfully tested in an EVM testnet.
* Integration and testing are underway for the circuit that proves Layer Hashes movement. This mechanism confirms that a block belongs to the Acki Nacki network history.

### Dodex

Dodex continues to expand the infrastructure needed by market makers and applications to work with the DEX effectively.

#### Completed

* Finalized the DEX API specification for market makers and web applications.
* Prepared a library for writing to the Orderbook, including order creation and cancellation.
* Implemented an API for retrieving the list of Prediction Markets.

#### In progress

* Orderbook read API
* Orderbook write API for market makers.

### Documentation

In parallel, we continue improving the documentation so users, developers, and partners can better understand the ecosystem and complete key flows faster.

* Published a detailed overview of the network architecture and participant roles:\
  [Network Architecture and Participants](https://docs.ackinacki.com/network-architecture-and-participants).
* Updated the documentation for buying SHELL tokens to reflect the simplified user flow in [shellbuy.ackinax.com](https://shellbuy.ackinax.com):\
  [Purchase with crypto or card](https://docs.ackinacki.com/for-users/buy-sell-shell/buying-shell/purchase-with-crypto-or-card-credit-debit).
* Clarified the steps for obtaining `app_dapp_id` in the Bee Engine SDK integration documentation:\
  [Bee Engine SDK Integration Documentation](https://dev.ackinacki.com/bee-engine/bee-engine-sdk-integration-documentation).

Thank you to everyone following Acki Nacki's progress, supporting the team's initiatives, and helping move the ecosystem forward.
