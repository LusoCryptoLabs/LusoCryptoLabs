<a href="https://lusocryptolabs.com"><img src="profile/lcd.svg" width="720" alt="LusoCryptoLabs"></a>

We build on Nervos CKB and we review the contracts the ecosystem runs on.

We make Cellula ([cellula.id](https://cellula.id)), a wallet with `.cell` names and Fiber payments, and the hosted Fiber LSP behind it. From running real products on CKB we built an adversarial engine that attacks a deployed script with its own bytes, and we use it to find flaws in the contracts people trust with funds. What we find goes to the maintainers first, under coordinated disclosure; the classes we confirm become public write-ups in [ckb-script-pitfalls](https://github.com/LusoCryptoLabs/ckb-script-pitfalls). The contributions below are the record.

For a security review or a disclosure: hello@lusocryptolabs.com

The list below updates itself each day from GitHub's public data.

### Writing

- [Cais 7: a browser shooter built on CKB, in open beta until December 31](https://talk.nervos.org/t/cais-7-a-browser-shooter-built-on-ckb-in-open-beta-until-december-31/11595) (2026-12-27)
- [Sorus: an open protocol for badges and tickets on CKB, with no CKB locked to hold them](https://talk.nervos.org/t/sorus-an-open-protocol-for-badges-and-tickets-on-ckb-with-no-ckb-locked-to-hold-them/11587) (2026-12-25)
- [Before mainnet: 20 questions and 24 CKB script bug classes | 上主网之前](https://talk.nervos.org/t/before-mainnet-20-questions-and-24-ckb-script-bug-classes/11397) (2026-11-30)
- [CKB Pulse today: a new look, lessons from real fixes, and CKB inside your tools](https://talk.nervos.org/t/ckb-pulse-today-a-new-look-lessons-from-real-fixes-and-ckb-inside-your-tools/11268) (2026-11-19)
- [RFC draft: Lock Proof, proving control of a CKB lock](https://talk.nervos.org/t/rfc-draft-lock-proof-proving-control-of-a-ckb-lock/11260) (2026-11-19)

All of it, with our research and packages: [lusocryptolabs.com/record.html](https://lusocryptolabs.com/record.html).

So far: 21 pull requests merged in 8 repositories, 5 open, and 21 reports.

### Fiber ([nervosnetwork/fiber](https://github.com/nervosnetwork/fiber))

Merged:

- [#1795](https://github.com/nervosnetwork/fiber/pull/1795) fix(channel): stop replaying announcement signatures once ready (merged 2026-11-27)
- [#1787](https://github.com/nervosnetwork/fiber/pull/1787) perf(channel): index pending TLC payment hashes (merged 2026-11-26)
- [#1744](https://github.com/nervosnetwork/fiber/pull/1744) fix: do not settle upstream TLCs on a closed channel (merged 2026-11-12)
- [#1743](https://github.com/nervosnetwork/fiber/pull/1743) test: read the block timestamp of a block of its own (merged 2026-11-12)
- [#1734](https://github.com/nervosnetwork/fiber/pull/1734) fix: log TLC rejections only when a TLC is rejected (merged 2026-11-11)

<details><summary>8 more merged</summary>

- [#1735](https://github.com/nervosnetwork/fiber/pull/1735) fix: do not log a missing payment session after a dry run (merged 2026-11-10)
- [#1707](https://github.com/nervosnetwork/fiber/pull/1707) fix: hold cells across funding and the watchtower (merged 2026-11-05)
- [#1718](https://github.com/nervosnetwork/fiber/pull/1718) fix: keep store change subscribers through a burst (merged 2026-11-03), from our report [#1717](https://github.com/nervosnetwork/fiber/issues/1717)
- [#1719](https://github.com/nervosnetwork/fiber/pull/1719) fix: build one CKB client for the watchtower round (merged 2026-11-03)
- [chenyukang/fiber#9](https://github.com/chenyukang/fiber/pull/9) fix(lsp): look tenants up by key without reading them all (merged 2026-11-01)
- [#1715](https://github.com/nervosnetwork/fiber/pull/1715) fix: replace secp placeholders when merging funding witnesses (merged 2026-10-29)
- [#1708](https://github.com/nervosnetwork/fiber/pull/1708) fix: fail a funding tx that conflicts with one in the pool (merged 2026-10-29)
- [#1703](https://github.com/nervosnetwork/fiber/pull/1703) feat: add an option to sync store writes to disk (merged 2026-10-26)

</details>

Open:

- [chenyukang/fiber#14](https://github.com/chenyukang/fiber/pull/14) fix(watchtower): claim a small tlc with the own share (open)
- [chenyukang/fiber#13](https://github.com/chenyukang/fiber/pull/13) fix(ckb): keep the lsp's own inputs when a funding tx is replaced (open)

<details><summary>5 reports (1 open)</summary>

- [#1724](https://github.com/nervosnetwork/fiber/issues/1724) Trampoline holds a second payment of a paid invoice until expiry (closed)
- [#1722](https://github.com/nervosnetwork/fiber/issues/1722) Payer TLC timeout is replayed at every CheckChannels and fails a reused attempt (open)
- [#1720](https://github.com/nervosnetwork/fiber/issues/1720) has_pending_tlc_for_payment_hash reads every channel state when the hash is not in the current channel (closed)
- [#1717](https://github.com/nervosnetwork/fiber/issues/1717) Store change subscribers stop for good after a burst of 17 changes (closed)
- [#1679](https://github.com/nervosnetwork/fiber/issues/1679) Hosted LSP (#1623): three findings from a testnet run (closed)
- Findings on the LSP support pull request, [#1623](https://github.com/nervosnetwork/fiber/pull/1623)

</details>

### CCC ([ckb-devrel/ccc](https://github.com/ckb-devrel/ccc))

Merged:

- [#641](https://github.com/ckb-devrel/ccc/pull/641) feat(core): rebuild pseudo input cells over signer json-rpc (merged 2026-11-18)
- [#575](https://github.com/ckb-devrel/ccc/pull/575) feat(core): add addressResolver to ClientConfig (merged 2026-09-26), from [#548](https://github.com/ckb-devrel/ccc/issues/548)
- [#540](https://github.com/ckb-devrel/ccc/pull/540) docs(core): say that a dep with a type id ignores its configured outpoint (merged 2026-09-18)

<details><summary>3 reports (1 open)</summary>

- [#613](https://github.com/ckb-devrel/ccc/issues/613) Verifying messages signed by a passkey smart-account wallet (closed)
- [#595](https://github.com/ckb-devrel/ccc/issues/595) Drop @joyid/ckb: core and joy-id use two small helpers from it (open)
- [#548](https://github.com/ckb-devrel/ccc/issues/548) Let Address.fromString resolve human-readable names through a registered resolver (closed)

</details>

### Other CKB projects

Merged:

- [ckb-explorer-frontend#2143](https://github.com/nervosnetwork/ckb-explorer-frontend/pull/2143) fix: point the cells scripts at their upgraded deployments (merged 2026-12-03)
- [docs.nervos.org#966](https://github.com/nervosnetwork/docs.nervos.org/pull/966) docs: add known pitfalls to the script testing guide (merged 2026-12-02)
- [twine#2](https://github.com/chukwuma619/twine/pull/2) feat(fiber): pay invoices with a trampoline route hint (merged 2026-11-13)
- [ckbdapps#7](https://github.com/CKBFansDAO/ckbdapps/pull/7) content: Cellula.id links, contracts and Dev Tools (merged 2026-10-29)
- [CrowdCell#10](https://github.com/alesfer001/CrowdCell/pull/10) feat: show .cell names for creators and backers (merged 2026-10-13)

Open:

- [Vowd#1](https://github.com/ArhamKhan117/Vowd/pull/1) feat(badges): add sorus badges on testnet (open)
- [rfcs#459](https://github.com/nervosnetwork/rfcs/pull/459) docs(rfc): add lock proof proposal (open)
- [triptych#117](https://github.com/tari-project/triptych/pull/117) fix: increase weight entropy for parallel proofs (open)

<details><summary>13 reports (7 open)</summary>

- [CKBolt#1](https://github.com/Tech-Expansion/CKBolt/issues/1) Pay: accept .cell names as CKB recipients (open)
- [ckb-vm-js#3](https://github.com/Hanssen0-Alter-Ego/ckb-vm-js/issues/3) Publish to npm? (closed)
- [ckb-proxy-locks#8](https://github.com/ckb-devrel/ckb-proxy-locks/issues/8) docs: document the integrator hazards of output-type-proxy-lock and the delegation semantics (open)
- [omnilock#12](https://github.com/nervosnetwork/omnilock/issues/12) ACP payment into two cells of one owner fails with -3 (open)
- [spore-contract#77](https://github.com/sporeprotocol/spore-contract/issues/77) Testnet Spore and Cluster code cells are under the dev chain's published key (closed)
- [ckb-light-client#303](https://github.com/nervosnetwork/ckb-light-client/issues/303) Publish a release with the June and August fixes (open)
- [fluxo#10](https://github.com/Freakah/fluxo/issues/10) CI: npm audit fails on zod 4.6.5 (open)
- [fluxo#9](https://github.com/Freakah/fluxo/issues/9) Deleting one bank's data resets recurring items of every bank (open)
- [fluxo#8](https://github.com/Freakah/fluxo/issues/8) Paid back accepts payments larger than the expense (open)
- [CrowdCell#9](https://github.com/alesfer001/CrowdCell/issues/9) Show `.cell` names for campaign creators and backers (closed)
- [html-jukebox#1](https://github.com/toastmanAu/html-jukebox/issues/1) PROTOCOL_REPAIR: step 14 accepts a spliced append history (each backlink declares a prefix checksum) (closed)
- [ckbfs#3](https://github.com/code-tsao/ckbfs/issues/3) Measured v3 publish limits, prefix-checksum verification, and whether ckbfs:// is normative (closed)
- [Spool-Queue#1](https://github.com/pferreira-builds/Spool-Queue/issues/1) Optional JSON file persistence via File System Access API (closed)

</details>

All of it, as GitHub lists it: [pull requests and issues by LusoCryptoLabs](https://github.com/search?q=author%3ALusoCryptoLabs+-user%3ALusoCryptoLabs&type=issues).
