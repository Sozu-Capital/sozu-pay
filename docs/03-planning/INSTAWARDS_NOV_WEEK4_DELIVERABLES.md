# Instawards November — Week 4 closeout deliverable list

**Program:** SCF Instawards November — mainnet pilot  
**Deliverable:** Everything shipped through the SOZU Liquid Society activation, plus the merchant-account withdrawal fixes that followed  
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

## 2. After the activation — merchant account withdrawals

Two Pollar co-signed Turnkey treasuries took USDC at the activation and then could not send it. Horizon shows a single signer on each account: the account itself. That Stellar secret never left Turnkey. Turnkey is 2-of-2 (the browser device key plus Pollar). Sozu cannot sign for them.

| Merchant | Account | USDC stuck on the account |
| --- | --- | --- |
| Unblck | `GDA4BWUMZU4IXBF6W5Q4DWPMINZQHR7CIROPKIKVC72RTLZUP3W2WOPF` | 56 |
| Gin Erva | `GDTHDHH3HAL63P3GEMSPRPHYCLPI6I2TABF2CDGJOSL2N5XGDXHB5KTD` | 219.50 |

**What broke.** Logout called `indexedDB.deleteDatabase("pollar-keys")`. That database is the device vote. The next Google login on the same phone wrote a new key into the same store. Pollar SDK 0.11 had not stored a recovery passkey or a confirmed email, so there was no second way in. Turnkey rejected both later keys with “This device isn't part of your wallet yet” (iPhone Arc and the MacBook). Neither is the key enrolled on 18 Nov. A different SDK version cannot skip the 2-of-2 check. Server-side signer rotation is invalid for these co-signed wallets. An unsigned Stellar payment is not a path either: the transaction still needs a signature from the master key.

### What shipped (21–22 Nov)

| When (ART) | PR | On | What |
| --- | --- | --- | --- |
| 21 Nov, 21:10 | [#50](https://github.com/Sozu-Capital/sozu-pay/pull/50) | `dev`, then `prod` via [#51](https://github.com/Sozu-Capital/sozu-pay/pull/51) | Logout and `/?fresh=1` no longer delete `pollar-keys`. Pollar’s own device key is namespaced to survive logout; the app was the one wiping it. |
| same | [#50](https://github.com/Sozu-Capital/sozu-pay/pull/50) | `prod` | `/device-keys` dumps this origin’s IndexedDB, reads `client.cosign.publicKeyHex()` and `client.cosign.devices()`, and shows whether this browser matches the enrolled Turnkey key. Linked from Settings → Recovery and Keys. |
| same | [#50](https://github.com/Sozu-Capital/sozu-pay/pull/50) | `prod` | Pollar 0.12 recovery on that page: add or recover a passkey, confirm or recover email, request device enrollment. When the local key matches Turnkey, Send USDC uses the existing Pollar client path. The Circle USDC issuer on that send is `…K4KZVN`. |
| 22 Nov, 03:23 | [#52](https://github.com/Sozu-Capital/sozu-pay/pull/52) | `prod` | `/device-keys` was calling Turnkey with a dead Pollar SDK session. Every button returned `SDK_AUTH_INVALID_TOKEN` / `SDK_COSIGN_UPSTREAM_ERROR`, and the page treated that failure as “no enrolled keys.” The dashboard cookie is not a Pollar session, and “Google login” bounced home when a Sozu Pay cookie already existed, so OAuth never ran. The page now requires a verified Pollar Google session before `devices()` or `recovery.status()`, does not classify an empty enrolled list when Turnkey was never reached, offers Continue with Google on the page itself (ignoring the Sozu Pay cookie, returning to `/device-keys`), and shows IndexedDB store record counts. |

### How a merchant moves the USDC, after this ships

On `https://pay.sozu.capital/device-keys`, signed in as the Google account that created the wallet:

1. Hard-refresh, then Continue with Google.
2. Compare “this device key” with “Enrolled keys missing from this browser.”
3. If a passkey or a confirmed email exists, use Recover.
4. If any browser still has the 18 Nov IndexedDB (another origin, Safari versus Arc, a backup), open `/device-keys` there. Send USDC unlocks when the local key matches Turnkey.

### What this does not do

The recovery console does not reconstruct a deleted private key. If that page shows no recovery method and no enrolled local key, the 275.50 USDC stays where it is. The remaining path is Pollar and Turnkey support, with those two `G` addresses and the two rejected device keys recorded on [#50](https://github.com/Sozu-Capital/sozu-pay/pull/50). Nothing merged after 22 Nov 2026 reports that either transfer completed.

---

## 3. Still open at this closeout

- Unblck (56 USDC) and Gin Erva (219.50 USDC) are not withdrawn unless a surviving device key or a Pollar recovery method is found. The code that would have kept deleting that key is gone.
- Live CLP payouts from the till were already out of the August Week 4 scope and were not added here. Chile and CLP cash-out remains a queued bank request. Argentina and ARS opens a desk order.
- The August reconciliation panel (today’s CLP, this week’s owed CLP, CSV) is unchanged and is documented in [INSTAWARDS_WEEK4_RECONCILIATION.md](./INSTAWARDS_WEEK4_RECONCILIATION.md).
