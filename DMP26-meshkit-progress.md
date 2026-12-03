# DMP'26 Work Log: IPFS Meshkit

Anurag Pandey (`anurag-p6`)

**Program:** C4GT Dedicated Mentoring Program 2026 (DMP'26)
**Project Ticket:** https://github.com/seetadev/ParkGHO-Family/issues/35
**Repo:** https://github.com/IPFS-Meshkit/meshkit0
**Fork:** https://github.com/anurag-p6/meshkit0
**npm:** https://www.npmjs.com/package/@ipfs-meshkit/meshkit
**MCP:** https://www.npmjs.com/package/@ipfs-meshkit/mcp
**Docs:** https://meshkit-docs.vercel.app/
**PPT (Arbitrum Sepolia):** https://sepolia.arbiscan.io/address/0x38c505ee3fdf02c0a041b08611adb2f1d92df410 (`0x38c505EE3FDf02C0A041B08611aDB2F1d92DF410`, chain id 421614)
**Period:** 10 June 2026 to 22 September 2026

---

## 1. Summary

From 10 June the work was the Meshkit SDK, then wiring it into invoice apps, SocialCalc, Sugarizer, and Toju.

- **Meshkit SDK** [`@ipfs-meshkit/meshkit`](https://www.npmjs.com/package/@ipfs-meshkit/meshkit) on [IPFS-Meshkit/meshkit0](https://github.com/IPFS-Meshkit/meshkit0). Kubo client and failover, local node, portable `./.ipfs`, IPNS, tests, CI, npm, fil.one and generic S3, AES-256-GCM, and an MCP server. Changelog 1.0.0 through 1.2.1. Published meshkit v1.0.2 and mcp v1.0.0 on 11 July.
- **MCP server** [`@ipfs-meshkit/mcp`](https://www.npmjs.com/package/@ipfs-meshkit/mcp). Upload, retrieve, pin, list pins, publish, resolve, keys, and local Kubo auto-start.
- **Docs** at [meshkit-docs.vercel.app](https://meshkit-docs.vercel.app/), plus [Proposal.md](https://github.com/IPFS-Meshkit/meshkit0/blob/main/Proposal.md), [SECURITY.md](https://github.com/IPFS-Meshkit/meshkit0/blob/main/SECURITY.md), and [CHANGELOG.md](https://github.com/IPFS-Meshkit/meshkit0/blob/main/CHANGELOG.md).
- **Invoice Pro Android** [invoice-mvp-android-101](https://github.com/anurag-p6/invoice-mvp-android-101). Four branches:
  - [`meshkit-vps`](https://github.com/anurag-p6/invoice-mvp-android-101/tree/meshkit-vps) (15 Jul): Kubo on Render
  - [`main`](https://github.com/anurag-p6/invoice-mvp-android-101/tree/main) (19 Jul): same VPS integration, merged
  - [`meshkit/fil.one`](https://github.com/anurag-p6/invoice-mvp-android-101/tree/meshkit/fil.one) (22 Jul): fil.one client
  - [`meshkit/aws`](https://github.com/anurag-p6/invoice-mvp-android-101/tree/meshkit/aws) (2 Aug): Kubo on AWS
- **SocialCalc** [Meshkit-Implementation](https://github.com/anurag-p6/Meshkit-Implementation). Local Kubo via `server/ipfs-server.js`; replaced Pinata. Write-up: [IPFS-Meshkit.md](https://github.com/anurag-p6/Meshkit-Implementation/blob/main/IPFS-Meshkit.md).
- **SocialCalc Sugarizer** [socialcalc-sugarizer](https://github.com/AspiringDevelopers/socialcalc-sugarizer):
  - [PR #1](https://github.com/AspiringDevelopers/socialcalc-sugarizer/pull/1) (27 Jun): EtherCalc-like UI
  - [PR #2](https://github.com/AspiringDevelopers/socialcalc-sugarizer/pull/2) (29 Jun): Meshkit upload, retrieve, pin
  - [PR #3](https://github.com/AspiringDevelopers/socialcalc-sugarizer/pull/3) (2 Jul): IPNS permanent links
  - [PR #4](https://github.com/AspiringDevelopers/socialcalc-sugarizer/pull/4) (2 Jul): lazy IPNS resolution
- **Toju** on [Storacha-Solana-SDK pulls](https://github.com/seetadev/Storacha-Solana-SDK/pulls):
  - [PR #216](https://github.com/seetadev/Storacha-Solana-SDK/pull/216) (21 Aug, open): Algorand x402 deployed
  - [PR #217](https://github.com/seetadev/Storacha-Solana-SDK/pull/217) (1 Sep, open): Meshkit Kubo server; Pinata replaced
  - [PR #219](https://github.com/seetadev/Storacha-Solana-SDK/pull/219) (23 Sep, open): PPT token gate
- **PPT** on Arbitrum Sepolia (link above) is the gate in [meshkit PR #16](https://github.com/IPFS-Meshkit/meshkit0/pull/16) (open) and [Toju PR #219](https://github.com/seetadev/Storacha-Solana-SDK/pull/219). PPT contract was also deployed on NEAR testnet in August. NEAR account: [7rBECmhopf7Czq6meYPx6gAemV1pExrCiphnHc8gBJ8B](https://explorer.testnet.near.org/transactions/7rBECmhopf7Czq6meYPx6gAemV1pExrCiphnHc8gBJ8B)

---

## 2. Timeline

| Dates | Phase | Main output | Tracked in |
| --- | --- | --- | --- |
| 11–29 Jun | SDK scaffold through portable repo; SocialCalc Meshkit; Sugarizer UI and Meshkit | Kubo client, local node, `./.ipfs`, SocialCalc local node, Sugarizer PRs #1 and #2 | [PRs #1–#3](https://github.com/IPFS-Meshkit/meshkit0/pull/1), [#5](https://github.com/IPFS-Meshkit/meshkit0/pull/5), [#6](https://github.com/IPFS-Meshkit/meshkit0/pull/6), [issue #4](https://github.com/IPFS-Meshkit/meshkit0/issues/4), [Sugarizer #1](https://github.com/AspiringDevelopers/socialcalc-sugarizer/pull/1), [#2](https://github.com/AspiringDevelopers/socialcalc-sugarizer/pull/2) |
| 1–11 Jul | IPNS, tests, CI, npm, MCP; Sugarizer IPNS | Publish/resolve/keys, npm publish, MCP server, Sugarizer PRs #3 and #4 | [PRs #7–#11](https://github.com/IPFS-Meshkit/meshkit0/pull/7), [Sugarizer #3](https://github.com/AspiringDevelopers/socialcalc-sugarizer/pull/3), [#4](https://github.com/AspiringDevelopers/socialcalc-sugarizer/pull/4) |
| 15–28 Jul | Invoice Pro, fil.one/S3, encryption | Render VPS, `main`, fil.one branch; S3 client and AES-256-GCM | [invoice-mvp-android-101](https://github.com/anurag-p6/invoice-mvp-android-101), [PR #13](https://github.com/IPFS-Meshkit/meshkit0/pull/13), [PR #14](https://github.com/IPFS-Meshkit/meshkit0/pull/14) |
| 2 Aug | Invoice Pro on AWS | Kubo client to the AWS node | [meshkit/aws](https://github.com/anurag-p6/invoice-mvp-android-101/tree/meshkit/aws) |
| 21 Aug | Toju Algorand x402 | Deployment done | [PR #216](https://github.com/seetadev/Storacha-Solana-SDK/pull/216) |
| 24 Aug | NEAR PPT deployment | Contract deployed on NEAR testnet | [7rBECmhopf7Czq6meYPx6gAemV1pExrCiphnHc8gBJ8B](https://explorer.testnet.near.org/transactions/7rBECmhopf7Czq6meYPx6gAemV1pExrCiphnHc8gBJ8B) |
| 28 Aug | Toju Kubo server | Pinata replaced by Meshkit and Kubo | [PR #217](https://github.com/seetadev/Storacha-Solana-SDK/pull/217) |
| 4–17 Sep | Pin list tools | `ipfs_pin_count` and `limit`/`offset`. Olivier Kaloudoff (karawitan) | [PR #15](https://github.com/IPFS-Meshkit/meshkit0/pull/15) |
| 17 Sep | PPT gate on Meshkit | Optional fee on Arbitrum Sepolia. Open | [PR #16](https://github.com/IPFS-Meshkit/meshkit0/pull/16) |
| 23 Sep | Toju PPT gate | MetaMask pays PPT, then encrypted upload and retrieve | [PR #219](https://github.com/seetadev/Storacha-Solana-SDK/pull/219) |

---

## 3. Meshkit SDK

SDK work on [IPFS-Meshkit/meshkit0](https://github.com/IPFS-Meshkit/meshkit0), 11 June–17 September 2026.

| When | Work | Code |
| --- | --- | --- |
| 11 Jun | npm package and TypeScript build | `d79ce7e` |
| 12 Jun | Kubo RPC client and failover across nodes | `5b37345`, [PR #1](https://github.com/IPFS-Meshkit/meshkit0/pull/1) merged 17 Jun |
| 16 Jun | Private `@ipfs-meshkit/react-native` and `@ipfs-meshkit/capacitor`. Public package `@ipfs-meshkit/meshkit` | Changelog 1.0.0 |
| 18 Jun | Local Kubo node, `localNode: true`, `127.0.0.1:5001`, repo `./.ipfs` | [PR #2](https://github.com/IPFS-Meshkit/meshkit0/pull/2) |
| 18 Jun | Bundle of core and node, example server | [PR #3](https://github.com/IPFS-Meshkit/meshkit0/pull/3) |
| 18–22 Jun | Portable `./.ipfs` so pins survive a machine copy | [Issue #4](https://github.com/IPFS-Meshkit/meshkit0/issues/4), [PR #5](https://github.com/IPFS-Meshkit/meshkit0/pull/5) merged 22 Jun |
| 22 Jun | Comparison with other storage setups | [PR #6](https://github.com/IPFS-Meshkit/meshkit0/pull/6) |
| 1–5 Jul | IPNS publish, resolve, keys | [PR #7](https://github.com/IPFS-Meshkit/meshkit0/pull/7) |
| 5 Jul | Unit and integration tests; CI workflow fix | [PR #8](https://github.com/IPFS-Meshkit/meshkit0/pull/8), [PR #9](https://github.com/IPFS-Meshkit/meshkit0/pull/9) |
| 6–11 Jul | npm publish metadata; `listPins` and MCP server. Published meshkit v1.0.2 and mcp v1.0.0 | [PR #10](https://github.com/IPFS-Meshkit/meshkit0/pull/10), [PR #11](https://github.com/IPFS-Meshkit/meshkit0/pull/11), `54a0c75` |
| 22–23 Jul | fil.one and generic S3. CIDv1 raw sha2-256 object keys. `pin()` is a no-op on object storage. Browser build. fil.one preset `https://eu-west-1.s3.fil.one` | [PR #13](https://github.com/IPFS-Meshkit/meshkit0/pull/13), changelog 1.1.0 and 1.2.0, `6f7c981` |
| 28 Jul | AES-256-GCM, PBKDF2-SHA256, 200,000 iterations, EMSH. Encrypt rejects under 1,000 iterations. Decrypt rejects a header above 10,000,000 | [PR #14](https://github.com/IPFS-Meshkit/meshkit0/pull/14), changelog 1.2.1, [SECURITY.md](https://github.com/IPFS-Meshkit/meshkit0/blob/main/SECURITY.md) |
| 4–17 Sep | `ipfs_pin_count` and `limit`/`offset` on list pins. Author Olivier Kaloudoff (karawitan) | [PR #15](https://github.com/IPFS-Meshkit/meshkit0/pull/15) merged 17 Sep |
| 17 Sep | Optional PPT fee when `gatedAccess` is set. Arbitrum Sepolia chain 421614. Open, not on main | [PR #16](https://github.com/IPFS-Meshkit/meshkit0/pull/16), token [0x38c505EE…](https://sepolia.arbiscan.io/address/0x38c505ee3fdf02c0a041b08611adb2f1d92df410) |

---

## 4. Meshkit integration

| Where | When | Link | Meshkit integration | APK | Demo |
| --- | --- | --- | --- | --- | --- |
| SocialCalc | 19–22 Jun 2026 | [Meshkit-Implementation](https://github.com/anurag-p6/Meshkit-Implementation), [IPFS-Meshkit.md](https://github.com/anurag-p6/Meshkit-Implementation/blob/main/IPFS-Meshkit.md) | Ionic app does not call Kubo from the browser. `server/ipfs-server.js` starts Kubo with `init({ localNode: true })` and serves `/health`, `/pin`, `/retrieve/:cid` on port 4100. Replaced Pinata. | | |
| Sugarizer UI | 27 Jun 2026 | [PR #1](https://github.com/AspiringDevelopers/socialcalc-sugarizer/pull/1) | EtherCalc-like UI. | | |
| Sugarizer Meshkit | 29 Jun 2026 | [PR #2](https://github.com/AspiringDevelopers/socialcalc-sugarizer/pull/2) | Meshkit upload, retrieve, and pin. | | |
| Sugarizer IPNS | 2 Jul 2026 | [PR #3](https://github.com/AspiringDevelopers/socialcalc-sugarizer/pull/3) | IPNS permanent links. | | |
| Sugarizer IPNS fix | 2 Jul 2026 | [PR #4](https://github.com/AspiringDevelopers/socialcalc-sugarizer/pull/4) | Lazy IPNS resolution. | | |
| Invoice Pro `meshkit-vps` | 15 Jul 2026 | [meshkit-vps](https://github.com/anurag-p6/invoice-mvp-android-101/tree/meshkit-vps) | `createMeshkitClient({ apiUrl })`. Backup to IPFS on a Render Kubo node. | | |
| Invoice Pro `main` | 19 Jul 2026 | [main](https://github.com/anurag-p6/invoice-mvp-android-101/tree/main) | VPS integration merged. | | |
| Invoice Pro `meshkit/fil.one` | 22 Jul 2026 | [meshkit/fil.one](https://github.com/anurag-p6/invoice-mvp-android-101/tree/meshkit/fil.one) | `createFilOneClient`, endpoint `https://us-east-1.s3.fil.one`. | | |
| Invoice Pro `meshkit/aws` | 2 Aug 2026 | [meshkit/aws](https://github.com/anurag-p6/invoice-mvp-android-101/tree/meshkit/aws) | Kubo client to the AWS node, retrieve, and an on-device backup list. | | |
| Toju Algorand | 21 Aug 2026 | [PR #216](https://github.com/seetadev/Storacha-Solana-SDK/pull/216) (open), [PR list](https://github.com/seetadev/Storacha-Solana-SDK/pulls) | Algorand x402 deployed: `packages/algo`, agent controller, x402 middleware, payment verify, pricing. | | |
| NEAR PPT contract | Aug 2026 | [7rBECmhopf7Czq6meYPx6gAemV1pExrCiphnHc8gBJ8B](https://explorer.testnet.near.org/transactions/7rBECmhopf7Czq6meYPx6gAemV1pExrCiphnHc8gBJ8B) | PPT contract deployed on NEAR testnet. | | |
| Toju Kubo server | 1 Sep 2026 | [PR #217](https://github.com/seetadev/Storacha-Solana-SDK/pull/217) (open) | Pinata replaced by `meshkit.service.ts` and Kubo. | | |
| Toju PPT gate | 23 Sep 2026 | [PR #219](https://github.com/seetadev/Storacha-Solana-SDK/pull/219) (open) | MetaMask pays PPT, then encrypted upload and retrieve. Same Arbitrum Sepolia token. | | |

---

## 5. Docs

| When | Doc | What it is |
| --- | --- | --- |
| 16 Jun | [Proposal.md](https://github.com/IPFS-Meshkit/meshkit0/blob/main/Proposal.md) | Project proposal. Versions 0.1–1.7 the same day. Section 2.6 uses an invoice app (upload a PDF, hold PPT, get a CID). |
| 17 Jun | [Meshkit-Proposal.tex](https://github.com/IPFS-Meshkit/meshkit0/blob/main/docs/export/Meshkit-Proposal.tex) | LaTeX export of the proposal (`238bc3e`), with HTML beside it. |
| 18 Jun | README | Two README updates by Manu. |
| 1 Jul | README IPNS section | Publish, resolve, keys (`ba5665a`). |
| 6–11 Jul | [packages/mcp/README.md](https://github.com/IPFS-Meshkit/meshkit0/blob/main/packages/mcp/README.md) | Install and run the MCP server in Cursor and Claude. |
| 11 Jul | `meshkit/docs` branch (`7926334`), not merged | `docs/Meshkit-Kubo-Integration.md`, `docs/Testing.md`, `docs/PUBLISHING.md`. |
| 22–28 Jul | [CHANGELOG.md](https://github.com/IPFS-Meshkit/meshkit0/blob/main/CHANGELOG.md), [SECURITY.md](https://github.com/IPFS-Meshkit/meshkit0/blob/main/SECURITY.md) | Changelog 1.1.0–1.2.1. Encryption notes. README diagrams (`e730c3e`). |
| 17 Sep | README on [PR #16](https://github.com/IPFS-Meshkit/meshkit0/pull/16) | Optional PPT section. Not on `main`. |
| | [meshkit-docs](https://github.com/anurag-p6/meshkit-docs) | Docs site source. Live: https://meshkit-docs.vercel.app/ |
| | [meshkit-docs-filecoin](https://github.com/anurag-p6/meshkit-docs-filecoin) | Filecoin/S3 docs repo. |
| | [kubo-deployment](https://github.com/anurag-p6/kubo-deployment) | Kubo deploy notes for Invoice Pro: Linode, DuckDNS, nginx, HTTPS. |
| | `docs/SDLC_SocialCalc_Integration.docx` | SDLC note in Meshkit-Implementation. Spreadsheet code: `src/components/InvoicePage/socialcalc`. |

---

## 6. Pull requests

On [IPFS-Meshkit/meshkit0](https://github.com/IPFS-Meshkit/meshkit0). There is no PR #4 or #12. #4 is the migration issue.

| # | Date | State | Title |
| --- | --- | --- | --- |
| [#1](https://github.com/IPFS-Meshkit/meshkit0/pull/1) | 17 Jun | Merged | Meshkit/core |
| [#2](https://github.com/IPFS-Meshkit/meshkit0/pull/2) | 18 Jun | Merged | feat: meshkit node added locally |
| [#3](https://github.com/IPFS-Meshkit/meshkit0/pull/3) | 18 Jun | Merged | Meshkit/core |
| [#4](https://github.com/IPFS-Meshkit/meshkit0/issues/4) | 18 Jun | Closed | No data migration over different infrastructure |
| [#5](https://github.com/IPFS-Meshkit/meshkit0/pull/5) | 22 Jun | Merged | Backup data migration over different infrastructure |
| [#6](https://github.com/IPFS-Meshkit/meshkit0/pull/6) | 22 Jun | Merged | IPFS-Meshkit comparison with other services |
| [#7](https://github.com/IPFS-Meshkit/meshkit0/pull/7) | 5 Jul | Merged | Meshkit/ipns |
| [#8](https://github.com/IPFS-Meshkit/meshkit0/pull/8) | 5 Jul | Merged | Meshkit/testing |
| [#9](https://github.com/IPFS-Meshkit/meshkit0/pull/9) | 5 Jul | Merged | ci: fix the workflow failure |
| [#10](https://github.com/IPFS-Meshkit/meshkit0/pull/10) | 6 Jul | Merged | Npm/publish |
| [#11](https://github.com/IPFS-Meshkit/meshkit0/pull/11) | 11 Jul | Merged | Npm/publish |
| [#13](https://github.com/IPFS-Meshkit/meshkit0/pull/13) | 22 Jul | Merged | Meshkit/fil.one |
| [#14](https://github.com/IPFS-Meshkit/meshkit0/pull/14) | 28 Jul | Merged | Pass encryption |
| [#15](https://github.com/IPFS-Meshkit/meshkit0/pull/15) | 17 Sep | Merged | feat(pins): ipfs_pin_count and limit/offset on ipfs_list_pins |
| [#16](https://github.com/IPFS-Meshkit/meshkit0/pull/16) | 17 Sep | Open | feat: token gated access on arbitrum sepolia with PPT token |
