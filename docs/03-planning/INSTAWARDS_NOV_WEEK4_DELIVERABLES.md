# Instawards November — Week 4 closeout deliverable list

**Program:** SCF Instawards November — mainnet pilot  
**Deliverable:** Everything shipped through the SOZU Liquid Society activation, the mainnet transaction hashes from that night, and the merchant-account withdrawal outcome  
**Products:** Sozu Pay (`pay.sozu.capital`, [Sozu-Capital/sozu-pay](https://github.com/Sozu-Capital/sozu-pay)) and Sozu Wallet (`app.sozu.capital`, [Sozu-Capital/sozu-wallet](https://github.com/Sozu-Capital/sozu-wallet))  
**Report date:** 30 Nov 2026 (America/Buenos_Aires)

The August store-reconciliation note is a different sprint: [INSTAWARDS_WEEK4_RECONCILIATION.md](./INSTAWARDS_WEEK4_RECONCILIATION.md). This list is the November closeout.

**Activation:** Wednesday 18 Nov 2026, SOZU Liquid Society, Garden Destilería, Los Obispos, Chile Tech Week.  
**Code tips this list is written against:** sozu-pay `prod` at `ccc90e0` (22 Nov 2026, 03:23 ART) and sozu-wallet through [#95](https://github.com/Sozu-Capital/sozu-wallet/pull/95) (18 Nov 2026). No later merge exists on either default line.

Promote-only pull requests are deploys of the items below. They are not listed again as features.

---

## 1. Shipped up to the activation

### Week 1 — Pilot gate (3–9 Nov)

Sozu Wallet, merged to `dev` (staging at `dev.sozu.capital`). Waitlist hotfix [#56](https://github.com/Sozu-Capital/sozu-wallet/pull/56) also merged to production on 6 Nov.

| PR | Shipped |
| --- | --- |
| [#49](https://github.com/Sozu-Capital/sozu-wallet/pull/49) | Signed server sessions from a verified passkey login. Forged `x-user-id` is ignored. CI covers a forged header. |
| [#50](https://github.com/Sozu-Capital/sozu-wallet/pull/50) | `PILOT_MAINNET` lockdown: no PIN, no update-address, no test or debug routes, no credit / vouching / PIZZA / DeFindex-Blend. Exact CORS. |
| [#51](https://github.com/Sozu-Capital/sozu-wallet/pull/51) | Hidden-tab polling pauses. Faucet vault balance is cached for status. |
| [#52](https://github.com/Sozu-Capital/sozu-wallet/pull/52) | Greptile rules that guard the pilot invariants. |
| [#53](https://github.com/Sozu-Capital/sozu-wallet/pull/53) | November 2026 logo in the PWA and the app. |
| [#54](https://github.com/Sozu-Capital/sozu-wallet/pull/54) / [#56](https://github.com/Sozu-Capital/sozu-wallet/pull/56) | Waitlist at `app.sozu.capital` behind `WAITLIST_MODE`. |
| [#57](https://github.com/Sozu-Capital/sozu-wallet/pull/57) | A stale wallet session goes back through passkey login. |
| [#58](https://github.com/Sozu-Capital/sozu-wallet/pull/58) | Peso label from BCRA: rate, source, and time. No “earnings”. No APY. |
| [#59](https://github.com/Sozu-Capital/sozu-wallet/pull/59) | Withdraw to any address, with an idempotency key, the full address on confirm, and a Spanish runbook. |
| [#60](https://github.com/Sozu-Capital/sozu-wallet/pull/60) | Last known USDC balance stays on screen while the chain read catches up. |
| [#61](https://github.com/Sozu-Capital/sozu-wallet/pull/61) | Home actions in a Kast-style row. |
| [#62](https://github.com/Sozu-Capital/sozu-wallet/pull/62) | Passkey-native signer: secp256r1 smart account only. No derivable key. |
| [#63](https://github.com/Sozu-Capital/sozu-wallet/pull/63) | Mainnet fee payer for both apps, with a balance alert. |
| [#64](https://github.com/Sozu-Capital/sozu-wallet/pull/64) | Home row takes a withdraw amount (the single Withdraw control) and faucet limits. |

Sozu Pay, same week:

| PR | Shipped |
| --- | --- |
| [#29](https://github.com/Sozu-Capital/sozu-pay/pull/29) | Org-secret reveal API and UI deleted. Mainnet keys live in env only. Secret writes refused on mainnet. |
| [#30](https://github.com/Sozu-Capital/sozu-pay/pull/30) | Disbursement contract: one-time admin-gated initialize, payout caps checked against the signed envelope, PIZZA rejected for bank payouts. |
| [#31](https://github.com/Sozu-Capital/sozu-pay/pull/31) | Static `robots.txt`. Dashboard bootstrap polls every 30s. |
| [#32](https://github.com/Sozu-Capital/sozu-pay/pull/32) | Greptile review config with the pilot security rules. |

Also on `dev` from 6 Nov, ahead of the desk build: the November roadmap, the cash-out desk decision (shared `desk_orders` table, classic escrow `G` on the dashboard, [ADR 0003](../adr/0003-p2p-cash-out-desk.md)), and `scripts/pilot-mainnet-keys.ts` to generate, trustline, and verify the four mainnet keys.

### Week 2 — Liquid Society item and wallet shell (10–16 Nov)

Sozu Wallet:

| PR | Shipped |
| --- | --- |
| [#65](https://github.com/Sozu-Capital/sozu-wallet/pull/65) | Public item page for one Liquid Society item. |
| [#66](https://github.com/Sozu-Capital/sozu-wallet/pull/66) | Passkey Buy returns to the same item. |
| [#67](https://github.com/Sozu-Capital/sozu-wallet/pull/67) | One USDC payment per order, safe to retry. |
| [#68](https://github.com/Sozu-Capital/sozu-wallet/pull/68) | A confirmed payment transfers exactly one collectible. |
| [#69](https://github.com/Sozu-Capital/sozu-wallet/pull/69) | History opens the collectible receipt. |
| [#70](https://github.com/Sozu-Capital/sozu-wallet/pull/70) | Collections lists what the chain says the wallet holds. |
| [#71](https://github.com/Sozu-Capital/sozu-wallet/pull/71) | Panel swipe tracks the finger and settles with a spring. |
| [#72](https://github.com/Sozu-Capital/sozu-wallet/pull/72) / [#73](https://github.com/Sozu-Capital/sozu-wallet/pull/73) | Swipeable collectible receipts, off the history list. |
| [#74](https://github.com/Sozu-Capital/sozu-wallet/pull/74) | Shirt and 5-panel prices recorded. |
| [#75](https://github.com/Sozu-Capital/sozu-wallet/pull/75) | Login with Sozu, v1. |
| [#76](https://github.com/Sozu-Capital/sozu-wallet/pull/76) | Pay, demo, and npm, v2. |
| [#77](https://github.com/Sozu-Capital/sozu-wallet/pull/77) | Night onboarding from Sozu tag to recovery email. |
| [#78](https://github.com/Sozu-Capital/sozu-wallet/pull/78) | Lock-screen shader and a faster passkey sign-in. |
| [#79](https://github.com/Sozu-Capital/sozu-wallet/pull/79) | One receive address per account. Home deposit, send, and P2P withdraw fit without scrolling. SDK 17 XDR reads. |

Sozu Pay, 13–16 Nov, on the way to the store home:

- A store can publish a reusable payment link from its title, separate from a one-time sale.
- Payment links stay on the pay host. Pizza counts are off those links.
- A payment-link QR opens the wallet checkout for that host, not the ramp stub.
- People can pay a link in USDC or pesos. The November mark on the link is smaller.

### Week 3 — Through the night of 18 Nov

Sozu Pay on production (`pay.sozu.capital`) before and during activation day. Merges [#33](https://github.com/Sozu-Capital/sozu-pay/pull/33) through [#49](https://github.com/Sozu-Capital/sozu-pay/pull/49), promoted the same days.

**Store till and links**

- Store home actions: Link, POS, Pagar proveedor, Enviar, and Retirar al banco.
- POS takes a desktop keyboard and opens the same Pagar con Sozu screen as a payment link.
- A scanned payment link opens the wallet for that host.
- A shared collectible payment link assigns a shirt number. An expired checkout releases the number. A printed `/pay/qr/{slug}` link keeps working for the first store that used that name.
- Merchants can add a product photo to a reusable payment link. The public checkout and the receipt show that photo.
- Merchants can share a payment-link card.
- Sidebar feedback mail, when `RESEND_API_KEY` is set. Empty history rows stay hidden. The sidebar footer stays pinned to the viewport.
- A case-variant `$tag` pays the earliest smart account. A saved recipient name is not treated as a tag by itself.

**Merchant cash-out desk (the bank path, before the night)**

- Retirar al banco creates a P2P desk order when the request is Argentina and ARS. Chile and CLP stay a pending bank request.
- An open desk order can be cancelled. An expired order cannot be locked later (`20261117160000_desk_no_late_lock.sql`).
- Desk tables: `supabase/migrations/20261106120000_desk_orders.sql`.

**Distributions, invites, souvenirs**

- Distribuir checks the paying wallet on its own instead of summing every contract.
- Distribuir invites are no longer blocked when the org has no Soroban treasury ([#19](https://github.com/Sozu-Capital/sozu-pay/pull/19)).
- A store can launch a souvenir every wallet can claim.

**Pollar login, so Google sign-in could finish on a phone**

- Mobile Pollar Google login stays in the tab until it can return, then can open in a new tab and finish the callback before that tab closes.
- Login stays alive until the wallet is ready.
- Desktop POS is smaller.

**Activation-day merchant accounts (18 Nov, afternoon ART, on `prod` before the night)**

| When (ART) | What |
| --- | --- |
| 13:13 | A store on mainnet gets a passkey-sealed USDC receive account the server cannot decrypt. The standing link keeps its product photo on checkout (`2dfc0bc`). |
| 13:15 | Passkey key bytes are copied into a fresh buffer before AES import, so the production typecheck can import the key. |
| 13:23 | The passkey prompt uses the site the merchant is actually on (`pay.sozu.capital`), not `NEXT_PUBLIC_RP_ID`. |
| 13:34 | A Pollar store can create that passkey. The device-lock page no longer closes immediately and drops it. |
| 14:07 | Production redeployed so the live Pollar keys are baked into the site. |
| 17:58 | Pollar login on mainnet can finish ([#46](https://github.com/Sozu-Capital/sozu-pay/pull/46), on `prod` via [#47](https://github.com/Sozu-Capital/sozu-pay/pull/47)). `@pollar/core` 0.12, network from the `pub_mainnet_` key, hosted OAuth on `/v3/auth/login`, `PollarProvider` mounted, token verify at `https://server.api.pollar.xyz/v3/tokens/verify`. |
| 18:58 | Turnkey co-sign hashes account creation with the mainnet passphrase ([#48](https://github.com/Sozu-Capital/sozu-pay/pull/48) / [#49](https://github.com/Sozu-Capital/sozu-pay/pull/49)). A copied env object had left the SDK on testnet, so the modal refused to verify. |

Sozu Wallet, 17–18 Nov, then synced onto production:

| PR | Shipped |
| --- | --- |
| [#80](https://github.com/Sozu-Capital/sozu-wallet/pull/80) | CAP-71 `ADDRESS_V2` auth is signed, so a USDC send can reach the passkey account. |
| [#81](https://github.com/Sozu-Capital/sozu-wallet/pull/81) | Liquid Society collectibles show, and the matching receipt opens. |
| [#82](https://github.com/Sozu-Capital/sozu-wallet/pull/82) | Home feedback goes to support@sozu.capital. |
| [#83](https://github.com/Sozu-Capital/sozu-wallet/pull/83) | Collectible receipts, invite codes, and saved payment history. |
| [#84](https://github.com/Sozu-Capital/sozu-wallet/pull/84) | A souvenir is claimed once per account. Merchants can launch new ones. |
| [#85](https://github.com/Sozu-Capital/sozu-wallet/pull/85) | The collectibles page shows only the current event. |
| [#86](https://github.com/Sozu-Capital/sozu-wallet/pull/86) | Checkout shows the Sozu Pay product photo instead of the 3D shirt placeholder. |
| [#87](https://github.com/Sozu-Capital/sozu-wallet/pull/87) | Staging wallet checkout points at staging Sozu Pay. |
| [#89](https://github.com/Sozu-Capital/sozu-wallet/pull/89) | A confirmed collectible checkout celebrates and opens on the profile. |
| [#90](https://github.com/Sozu-Capital/sozu-wallet/pull/90) | README matches the live wallet. |
| [#91](https://github.com/Sozu-Capital/sozu-wallet/pull/91) | Testnet and mainnet fee-payer keys are separate. |
| [#92](https://github.com/Sozu-Capital/sozu-wallet/pull/92) | The fee payer sponsors smart-account creates. |
| [#93](https://github.com/Sozu-Capital/sozu-wallet/pull/93) | The dev wallet is synced onto production. |
| [#94](https://github.com/Sozu-Capital/sozu-wallet/pull/94) | Production stays closed unless the event cookie is present. |
| [#95](https://github.com/Sozu-Capital/sozu-wallet/pull/95) | The production app is named Sozu. |

That is the product that was live for the activation: a passkey wallet on mainnet, a fee-sponsored smart account, Liquid Society collectibles and souvenirs, a CLP/USDC till, payment links with a product photo, and a merchant desk request for ARS.

---

## Mainnet evidence — Liquid Society, 18 Nov 2026

Horizon on Stellar mainnet, read 30 Nov 2026. Every row below succeeded. Times are America/Buenos_Aires (UTC−3). USDC is Circle USDC, issuer `GA5ZSEJYB37JRC5AVCIA5MOP4RHTM335X2KGX3IHOJAPP5RE34K4KZVN`.

The window is 19:12:33–21:42:28. Two merchant accounts were created and given a USDC trustline, sponsored by `GBWQAR27GCZKYFEUPSNFHI2YHXMLUHPO2QHJ5EMCNZKEQYV2MHMOW3XK`. Then 16 smart-account contracts paid those merchants. Fee payer `GCFTTJ6PMFSNYJDX3HSCTBJCIYF4BUMWQL6IRTZGLENGK2VVPRXCEN3C` submitted each contract payment. Some contracts paid both merchants, and some paid the same merchant more than once.

| Merchant | Account | Payments | USDC received |
| --- | --- | ---: | ---: |
| Erva | `GDTHDHH3HAL63P3GEMSPRPHYCLPI6I2TABF2CDGJOSL2N5XGDXHB5KTD` | 30 | 219.50 |
| Unblck | `GDA4BWUMZU4IXBF6W5Q4DWPMINZQHR7CIROPKIKVC72RTLZUP3W2WOPF` | 6 | 56.00 |
| **Total** | | **36** | **275.50** |

| Time (ART) | Merchant | What | USDC | Payer contract | Hash |
| --- | --- | --- | ---: | --- | --- |
| 19:12:33 | Erva | Account created (sponsored) | — | — | [1a2469b3…](https://stellar.expert/explorer/public/tx/1a2469b3a7c842dc229e8c80ff670ed96c944acc13853d8d403c633bbd971989) |
| 19:12:48 | Erva | USDC trustline (sponsored) | — | — | [bd88bc3d…](https://stellar.expert/explorer/public/tx/bd88bc3de0df312a56efff7e289d5e86eab626b7ec87dc86db9a145667d0da7c) |
| 19:14:23 | Erva | USDC received | 7.50 | `CBPBAY4RXN2DEYJL6KSUYM5BXVCR7ZO4Q27MOMATUBNWPKHEMLWMIBYN` | [06beb5e0…](https://stellar.expert/explorer/public/tx/06beb5e01084355c0e99124458b5b927673721e8d9a0437441efd8edb8b9f569) |
| 19:36:33 | Unblck | Account created (sponsored) | — | — | [2f180ffc…](https://stellar.expert/explorer/public/tx/2f180ffc63dbda2d0560e29e765f472a5c63d147d33664e672a26bba7231f96b) |
| 19:36:53 | Unblck | USDC trustline (sponsored) | — | — | [625ec5a3…](https://stellar.expert/explorer/public/tx/625ec5a3b1723244306e26a6519c9c3647863a2d61c6bdb36c867e5ec4b2c066) |
| 19:41:43 | Unblck | USDC received | 8.00 | `CBPBAY4RXN2DEYJL6KSUYM5BXVCR7ZO4Q27MOMATUBNWPKHEMLWMIBYN` | [a6dd75a8…](https://stellar.expert/explorer/public/tx/a6dd75a8e07b1a8ef1174ec3f63a74074e69ca8a2c9d409f460dc379ce1e70df) |
| 19:58:18 | Erva | USDC received | 7.50 | `CDDZBPH2Q5UAPP2J4NT2YFI3IMMULMHQRELPUXV5B5GIRJKE3AWKY5FQ` | [cfcd0e47…](https://stellar.expert/explorer/public/tx/cfcd0e47d95a326eb4a3c756974ed7549793b8b7373178d28e22265cddcf4eb8) |
| 20:01:08 | Unblck | USDC received | 10.00 | `CBDJCHK4KGONUKM276NWCKNJ7ZLJ5ZWKXGBYO5ZWQ5SVMKZJDGIJ72RM` | [045ca339…](https://stellar.expert/explorer/public/tx/045ca339123e6df921795d299f1fb20e0ce8b398d6d2979bd9aba1c76d11101d) |
| 20:04:58 | Erva | USDC received | 7.50 | `CCTWKJVQ72655OHGUUBNXYZM2X7PTA3HAJAF2HJOMBQQ6IOHY3XXOTUM` | [f0fe6484…](https://stellar.expert/explorer/public/tx/f0fe6484e7b66d392322fab7e954d5bb46941265262c8be3dc5fa73c7d4a59dd) |
| 20:10:28 | Erva | USDC received | 7.50 | `CCTU5P2WLCPGF5BMPLIQ64UQ7HATBFHQUY4NY6GGKBQECKNZDBT73PUS` | [7e2106b1…](https://stellar.expert/explorer/public/tx/7e2106b1ba7700a73a4826023a9424dbb005e8702b08f020a6c40a2225890697) |
| 20:13:28 | Unblck | USDC received | 10.00 | `CBKWDTUZVLQ7BHXYAFIEGZ3EW2X5EY6JBNROWYBQAYI7I5OVZKRBYR73` | [77cede9c…](https://stellar.expert/explorer/public/tx/77cede9cf2016452fdc81d7155c71e7de00ed872f84866a0ee6c50253ecaf09f) |
| 20:15:53 | Unblck | USDC received | 10.00 | `CCPEUYPDK64I7DTT7W2ZFAOSMJPCFPOPFBWCZ36RVWUTP2XKZPIULZTX` | [c67e72e2…](https://stellar.expert/explorer/public/tx/c67e72e26bea7866a068c37c4305abb63e7a360f893efd64f2b66067ef712b38) |
| 20:16:18 | Erva | USDC received | 7.50 | `CDJNEMCKRT55DFMGKR576BSYZZ3ZECU52BLBF3346B5JABPMMPYVRFYF` | [a5b12056…](https://stellar.expert/explorer/public/tx/a5b1205653a035f81910970a01f2079a26eafa95037ad6d026952f5800625db8) |
| 20:16:23 | Erva | USDC received | 7.50 | `CCJT4YR7WOX6DRODPDMBM4VRPQXQSK2VDDZEBUY5EWZUXJFXIRRI46KU` | [86a75012…](https://stellar.expert/explorer/public/tx/86a750125ee1a7c9f5f3fd7409c363626e89663c9e671e34333f3a8795531fb1) |
| 20:19:48 | Erva | USDC received | 7.50 | `CASQ6YCIT6TUCXPOBD4IQZ3GGQZX7LYJV3VRIRHYRT5LOG6EOKDNRQCC` | [7dd1496a…](https://stellar.expert/explorer/public/tx/7dd1496adb9724980d981968f0a75a43ffdad2c30f0a12a1d3264214954d5af0) |
| 20:23:28 | Erva | USDC received | 7.50 | `CBDJCHK4KGONUKM276NWCKNJ7ZLJ5ZWKXGBYO5ZWQ5SVMKZJDGIJ72RM` | [da8d7feb…](https://stellar.expert/explorer/public/tx/da8d7febb3b9a392db8a7cf614f73932e2c6bd6a5b3f0d59328534fcc88c3ad4) |
| 20:29:23 | Erva | USDC received | 5.00 | `CC65YFQHYC6YETPK43IKSMVEFKPBT7B3PH6QRQP2Z6IOXUMT2JTUD7O4` | [093c0d82…](https://stellar.expert/explorer/public/tx/093c0d82447515d8d77b9629faef7e73cb189a85e7598ae38c69e8444f946e14) |
| 20:29:53 | Erva | USDC received | 7.50 | `CDYRYR77LDC3RGWZ3JJ26DRTCGVTNSGJABTUWCJ3OZDQ4UBVCLH7PN4Z` | [098fd243…](https://stellar.expert/explorer/public/tx/098fd24340440611be8eefb6f850a8b82984b732a7a60666f3cf33628ee51131) |
| 20:33:53 | Erva | USDC received | 7.50 | `CDHNLXCT6M6HQHKW6LSZHIM7FRO2YHCYRLJCD6LP3QNBELLAXNKZZ52F` | [791f0629…](https://stellar.expert/explorer/public/tx/791f062929dd9dcfec737562c4da68affe5bdccded1b9cc0e7baf42ef0ef4351) |
| 20:42:33 | Erva | USDC received | 12.00 | `CDJNEMCKRT55DFMGKR576BSYZZ3ZECU52BLBF3346B5JABPMMPYVRFYF` | [b2e2ab0f…](https://stellar.expert/explorer/public/tx/b2e2ab0f9462ba61e20db818e13e002888f8cfb3363414b74c78f85910652270) |
| 20:44:28 | Erva | USDC received | 5.00 | `CAGRR7W545PWVX6UPZYNJMKHH3ZMIZTS6G5VPEJAMTYYVNMU5TCEWHNI` | [d9fc3454…](https://stellar.expert/explorer/public/tx/d9fc345409ef9bd6b8bad4a3095556791f285905b6c5407b42cad37c048d31e6) |
| 20:51:18 | Erva | USDC received | 7.50 | `CDDZBPH2Q5UAPP2J4NT2YFI3IMMULMHQRELPUXV5B5GIRJKE3AWKY5FQ` | [bb38a94e…](https://stellar.expert/explorer/public/tx/bb38a94eac57cc2414c2a00d1c17018d330c62750b4eac63e349cc5ae61594e5) |
| 20:51:38 | Unblck | USDC received | 10.00 | `CCTWKJVQ72655OHGUUBNXYZM2X7PTA3HAJAF2HJOMBQQ6IOHY3XXOTUM` | [df13dde0…](https://stellar.expert/explorer/public/tx/df13dde0c620c0b3740558bd193c0b8c85aa52669a1068d7f76538bbc16f44ac) |
| 20:55:38 | Erva | USDC received | 7.50 | `CBPBAY4RXN2DEYJL6KSUYM5BXVCR7ZO4Q27MOMATUBNWPKHEMLWMIBYN` | [aa8d6e06…](https://stellar.expert/explorer/public/tx/aa8d6e06c5f0f26a83345870934fa4394dea9d99e19ef2ff71cada38a798d6e1) |
| 20:57:18 | Erva | USDC received | 7.50 | `CBDJCHK4KGONUKM276NWCKNJ7ZLJ5ZWKXGBYO5ZWQ5SVMKZJDGIJ72RM` | [b99a53bd…](https://stellar.expert/explorer/public/tx/b99a53bdcf27d6b0f600997c0eb8bab9968b05615bdaf59975234440a9d24a95) |
| 21:01:28 | Erva | USDC received | 7.50 | `CASQ6YCIT6TUCXPOBD4IQZ3GGQZX7LYJV3VRIRHYRT5LOG6EOKDNRQCC` | [3f702a6d…](https://stellar.expert/explorer/public/tx/3f702a6d961acef18854cec6507e5b91d9fd96e15c57f26a105baab76b2fa111) |
| 21:12:18 | Erva | USDC received | 5.00 | `CAGRR7W545PWVX6UPZYNJMKHH3ZMIZTS6G5VPEJAMTYYVNMU5TCEWHNI` | [eff02ca1…](https://stellar.expert/explorer/public/tx/eff02ca117638cc892c591e49a22c57fc621f95e17b0c9de2e04dcf8ea62f7c8) |
| 21:13:03 | Erva | USDC received | 7.50 | `CDCLPCPIWXBPMARNV4MRMJBDIFBNSDHS7CPTWLBJ62RV7ZLD5W5TYWXZ` | [6eb1e78f…](https://stellar.expert/explorer/public/tx/6eb1e78f49fb6f097695077ea1facb013d26d15b1458deb77b3e2ef40d76e084) |
| 21:17:58 | Erva | USDC received | 7.50 | `CCTU5P2WLCPGF5BMPLIQ64UQ7HATBFHQUY4NY6GGKBQECKNZDBT73PUS` | [c54ba8c3…](https://stellar.expert/explorer/public/tx/c54ba8c38e803e50258e69d88de7b0aa350e534947f24c700c4f855b8e91d73a) |
| 21:19:38 | Erva | USDC received | 7.50 | `CC65YFQHYC6YETPK43IKSMVEFKPBT7B3PH6QRQP2Z6IOXUMT2JTUD7O4` | [fbcad223…](https://stellar.expert/explorer/public/tx/fbcad223a61a0814dd65a7329f0c472f8823104c14155b8dbc5bbb168b9cf294) |
| 21:20:43 | Erva | USDC received | 7.50 | `CDHNLXCT6M6HQHKW6LSZHIM7FRO2YHCYRLJCD6LP3QNBELLAXNKZZ52F` | [62546734…](https://stellar.expert/explorer/public/tx/62546734ce82be5ad4c5b525bac2f315d3642684c4ee3b70124434b8540852c7) |
| 21:20:48 | Erva | USDC received | 7.50 | `CCLE6SW76QJUTFISIKC67VB5OQ6M74E6RWUKLPKB5RTMWUFFETC7WBF3` | [b6b6587c…](https://stellar.expert/explorer/public/tx/b6b6587c9d91561ca59c7c5c954b97bcc19d67bfc4ebc1ca87454cd4b344e298) |
| 21:21:03 | Erva | USDC received | 7.50 | `CBDJCHK4KGONUKM276NWCKNJ7ZLJ5ZWKXGBYO5ZWQ5SVMKZJDGIJ72RM` | [ebb5ede7…](https://stellar.expert/explorer/public/tx/ebb5ede7ce18583e5e294e145021446ba2eee29c3f8464f9f3026d8304ae8b8e) |
| 21:23:33 | Erva | USDC received | 7.50 | `CDYRYR77LDC3RGWZ3JJ26DRTCGVTNSGJABTUWCJ3OZDQ4UBVCLH7PN4Z` | [565ca9a2…](https://stellar.expert/explorer/public/tx/565ca9a246350732f33c1d9a5e6f3a2a25c1679bd8386f83e814fd743b66688b) |
| 21:31:13 | Erva | USDC received | 7.50 | `CDCLPCPIWXBPMARNV4MRMJBDIFBNSDHS7CPTWLBJ62RV7ZLD5W5TYWXZ` | [8c5167a1…](https://stellar.expert/explorer/public/tx/8c5167a1c7718e0a11493f56e65039cc383b56bbd4fe5a5bfa555acff187c6d6) |
| 21:32:13 | Erva | USDC received | 7.50 | `CBPBAY4RXN2DEYJL6KSUYM5BXVCR7ZO4Q27MOMATUBNWPKHEMLWMIBYN` | [790d7970…](https://stellar.expert/explorer/public/tx/790d7970c6e837d6da7ac2998bb9fa8584fde1053991fd3a19c0225028605b71) |
| 21:32:58 | Unblck | USDC received | 8.00 | `CBKWDTUZVLQ7BHXYAFIEGZ3EW2X5EY6JBNROWYBQAYI7I5OVZKRBYR73` | [4e0d79df…](https://stellar.expert/explorer/public/tx/4e0d79dfc63da06f70e5feea4456bcc4decfbaff0b52a51bd8a92c5380058f1b) |
| 21:34:33 | Erva | USDC received | 7.50 | `CBKWDTUZVLQ7BHXYAFIEGZ3EW2X5EY6JBNROWYBQAYI7I5OVZKRBYR73` | [8a92be17…](https://stellar.expert/explorer/public/tx/8a92be17cb6086676e6f346e962920e507907f5e7553fa633770f5a9ccb638ab) |
| 21:36:53 | Erva | USDC received | 5.00 | `CAGRR7W545PWVX6UPZYNJMKHH3ZMIZTS6G5VPEJAMTYYVNMU5TCEWHNI` | [793033e0…](https://stellar.expert/explorer/public/tx/793033e0a25d94774b69085cd4043c06f99c120db11fe40a4d62863a64ba345a) |
| 21:42:28 | Erva | USDC received | 7.50 | `CCLE6SW76QJUTFISIKC67VB5OQ6M74E6RWUKLPKB5RTMWUFFETC7WBF3` | [49d2ae1b…](https://stellar.expert/explorer/public/tx/49d2ae1ba3bc438d647e4a2ff12babbdd0d38c420e970c58675ca946c1f9458d) |

---

## 2. After the activation — merchant account withdrawals

Both treasuries are Pollar co-signed Turnkey accounts. Horizon shows a single signer on each: the account itself. That Stellar secret never left Turnkey. Turnkey is 2-of-2 (the browser device key plus Pollar). Logout during the activation deleted `pollar-keys`, which was the device vote, so a later login on the same phone could not co-sign a send.

| Merchant | Account | USDC from the night | Status on 30 Nov 2026 |
| --- | --- | ---: | --- |
| Unblck | `GDA4BWUMZU4IXBF6W5Q4DWPMINZQHR7CIROPKIKVC72RTLZUP3W2WOPF` | 56.00 | Unrecoverable. Balance is still 56.0000000 USDC. No outgoing USDC transaction exists. |
| Erva | `GDTHDHH3HAL63P3GEMSPRPHYCLPI6I2TABF2CDGJOSL2N5XGDXHB5KTD` | 219.50 | Offramped. Balance is 0.0000000 USDC. |

**What broke.** Logout called `indexedDB.deleteDatabase("pollar-keys")`. That database is the device vote. The next Google login on the same phone wrote a new key into the same store. Pollar SDK 0.11 had not stored a recovery passkey or a confirmed email. Turnkey rejected the later iPhone Arc and MacBook keys with “This device isn't part of your wallet yet.” Neither is the key enrolled on 18 Nov. A different SDK version cannot skip the 2-of-2 check, and server-side signer rotation is invalid for these co-signed wallets. Unblck never sent the 56 USDC. Erva’s account did sign the 22 Nov offramp.

### What shipped (21–22 Nov)

| When (ART) | PR | On | What |
| --- | --- | --- | --- |
| 21 Nov, 21:10 | [#50](https://github.com/Sozu-Capital/sozu-pay/pull/50) | `dev`, then `prod` via [#51](https://github.com/Sozu-Capital/sozu-pay/pull/51) | Logout and `/?fresh=1` no longer delete `pollar-keys`. Pollar’s own device key is namespaced to survive logout; the app was the one wiping it. |
| same | [#50](https://github.com/Sozu-Capital/sozu-pay/pull/50) | `prod` | `/device-keys` dumps this origin’s IndexedDB, reads `client.cosign.publicKeyHex()` and `client.cosign.devices()`, and shows whether this browser matches the enrolled Turnkey key. Linked from Settings → Recovery and Keys. |
| same | [#50](https://github.com/Sozu-Capital/sozu-pay/pull/50) | `prod` | Pollar 0.12 recovery on that page: add or recover a passkey, confirm or recover email, request device enrollment. When the local key matches Turnkey, Send USDC uses the existing Pollar client path. The Circle USDC issuer on that send is `…K4KZVN`. |
| 22 Nov, 03:23 | [#52](https://github.com/Sozu-Capital/sozu-pay/pull/52) | `prod` | `/device-keys` was calling Turnkey with a dead Pollar SDK session. Every button returned `SDK_AUTH_INVALID_TOKEN` / `SDK_COSIGN_UPSTREAM_ERROR`, and the page treated that failure as “no enrolled keys.” The dashboard cookie is not a Pollar session, and “Google login” bounced home when a Sozu Pay cookie already existed, so OAuth never ran. The page now requires a verified Pollar Google session before `devices()` or `recovery.status()`, does not classify an empty enrolled list when Turnkey was never reached, offers Continue with Google on the page itself (ignoring the Sozu Pay cookie, returning to `/device-keys`), and shows IndexedDB store record counts. |

### Where the 219.50 went

On 22 Nov 2026 at 14:07:51 ART, Erva signed [1e7a3749…](https://stellar.expert/explorer/public/tx/1e7a3749856e231db3b57640fe17f164a9075605be902336301a5be54f6f2f3f): 219.50 USDC from `GDTHDHH3…` to `GA77JC54YEZ2CLPCD6IHTMOMOFJHSB5UP5ZTQYFWYE4ZON3CLIBPVNQ2`. That is the offramp of the activation takings. Erva’s USDC balance is now 0.

The same receiving account’s next USDC exit, at 15:06:11 ART, is [eb09492e…](https://stellar.expert/explorer/public/tx/eb09492e9a0fd6a54e5c2fb531f325c36c3a4a83167dba0c90ccac5b8b09f74a): 492.214584 USDC to BitGo (`GCQRIRNBBXZ6PCX7EGX5NDZBHS6X22TSHR5ANU77LBLQHAPPQS4X7GIG`, home domain `bitgo.com`). That sweep is larger than Erva’s 219.50, so it is the operating account moving more than this one line.

### What the recovery console does not do

`/device-keys` does not reconstruct a deleted private key. Unblck’s 56 USDC has no outgoing transaction, the enrolled 18 Nov device key is gone, and there is no recovery passkey or confirmed email for that wallet. Those 56 USDC are unrecoverable. The console is what stops the next logout from deleting a device key that is still needed.

---

## 3. Still open at this closeout

- Live CLP payouts from the till were already out of the August Week 4 scope and were not added here. Chile and CLP cash-out remains a queued bank request. Argentina and ARS opens a desk order.
- The August reconciliation panel (today’s CLP, this week’s owed CLP, CSV) is unchanged and is documented in [INSTAWARDS_WEEK4_RECONCILIATION.md](./INSTAWARDS_WEEK4_RECONCILIATION.md).
